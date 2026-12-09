# 03 — Arsitektur: SMS & SMTP Gateway MVP 1.0

| Field | Isi |
|---|---|
| Versi | 1.0 |
| Fase | SA — arsitektur |
| Input | `02-prd.md` (16 user story), constraint 2026-12-08 |
| Target deploy | **1 VM**, Docker Compose, di belakang nginx |
| DB | PostgreSQL **instance existing tim** (schema terpisah `gw`) |

## 0. Constraint yang mengikat desain

| # | Constraint | Konsekuensi arsitektur |
|---|---|---|
| K1 | Air-gapped: VM tanpa internet **dan belum ada registry internal** | Image dibangun di mesin build (berinternet), dipaket `docker save` → `.tar.gz`, di-`docker load` di VM. Tidak ada `docker pull` di VM, tidak ada CDN, panggilan keluar hanya 2 kanal |
| K2 | **Hanya 1 VM** | Tidak ada HA. Semua komponen satu host → SPOF diterima + mitigasi murah (lihat §11) |
| K3 | PostgreSQL milik tim lain | Tidak install Postgres. Gateway konek keluar ke host DB existing, satu schema `gw`, migration dijalankan dengan user yang diberi grant schema itu saja |
| K4 | Stack tim: NestJS/FastAPI/Node/SvelteKit/Next/Redis | Pilih yang sudah dikuasai → NestJS + TypeScript |
| K5 | Deploy: Compose + nginx, rilis berupa file image tar | Artefak = 1 file `gw-images-<tag>.tar.gz` + `compose.yaml` + `config/`; tidak butuh registry, tidak butuh orchestrator |
| K6 | Volume ~50 SMS/hari, desain 10 req/detik | Antrean ringan. Redis list cukup; broker pesan berat = over-engineering |
| K7 | Retensi audit 90 hari | Butuh job purge, bukan partisi (lihat `04-ddl.md`) |
| K8 | Identity gap (vendor tanpa akun corp) | Auth = API key per app, bukan SSO/LDAP di jalur request |

## 1. Komponen & tanggung jawab

| Komponen | Teknologi | Tanggung jawab | TIDAK melakukan |
|---|---|---|---|
| `nginx` | nginx 1.24 | TLS terminasi internal, reverse proxy → `api:3000`, limit body 2 MB, access log | Auth, retry, routing antrean |
| `api` | NestJS 10 + TypeScript, Fastify adapter | Validasi body, auth API key, rate limit, idempotency, tulis `messages` (status `queued`), push ke Redis, tulis `audit_events` | Kirim ke provider, retry |
| `worker` | Node 20 + TypeScript (proses terpisah, image sama) | Ambil dari 2 lane, panggil adapter provider, catat `message_attempts`, update status, jadwalkan retry, pindah ke DLQ | Terima HTTP |
| `scheduler` | Modul di dalam proses `worker` (interval 1 dtk) | Pindahkan item jatuh tempo dari ZSET delay → list lane; jalankan reaper worker mati; jalankan purge harian | — |
| `redis` | Redis 7 (AOF `everysec`) | Antrean 2 lane, processing list, ZSET delay, counter rate limit, cache idempotency | Sumber kebenaran status (itu PostgreSQL) |
| `admin-cli` | Node CLI, image sama, `profiles: [tools]` | Buat/revoke/list API key, lihat & replay DLQ | HTTP endpoint admin |
| PostgreSQL existing | instance tim | Sumber kebenaran: `messages`, `message_attempts`, `audit_events`, `api_keys` | Antrean, counter rate limit |
| Provider SMS | 1 vendor, HTTP API | Kirim SMS | — |
| SMTP relay | `relay.telkomsel.co.id` / `10.38.37.73:25`, tanpa auth (IP allowlist) | Kirim email | — |

## 2. Diagram

```
 CLIENT APPS (internal)                    ┌──────── PostgreSQL existing (tim DB) ────────┐
 ┌──────────────┐  ┌──────────────┐        │  schema gw                                    │
 │ App OTP      │  │ App lain     │        │  api_keys · messages · message_attempts       │
 │ (akun corp)  │  │ (vendor/     │        │  audit_events                                 │
 └──────┬───────┘  │  outsourced) │        └───────────────▲───────────────────────────────┘
        │          └──────┬───────┘                        │ TCP 5432 (keluar dari VM)
        │  HTTPS + header X-Api-Key                        │
        └──────────┬──────┘                                │
                   ▼                                       │
        ┌──────────────────────────┐                       │
        │  nginx  :443 (TLS int.)  │                       │
        └────────────┬─────────────┘                       │
                     ▼                                     │
        ┌──────────────────────────────────┐   baca/tulis  │
        │  api  (NestJS, :3000)            │───────────────┤
        │  auth → ratelimit → idempotency  │               │
        │  validasi → INSERT queued        │               │
        └────────────┬─────────────────────┘               │
                     │ LPUSH gw:q:{otp|bulk}               │
                     ▼                                     │
        ┌──────────────────────────────────┐               │
        │  redis :6379 (tanpa publish)     │               │
        │  gw:q:otp        (list)  ◄── prioritas           │
        │  gw:q:bulk       (list)                          │
        │  gw:proc:{wid}   (list in-flight)                │
        │  gw:delay:{lane} (zset jadwal retry)             │
        │  gw:idem:*       (TTL 24 jam)                    │
        │  gw:rl:*         (counter 1 dtk & 10 dtk)        │
        └────────────┬─────────────────────┘               │
              BLMPOP │ (otp dulu, lalu bulk)               │
                     ▼                                     │
        ┌──────────────────────────────────┐   status     │
        │  worker (+ scheduler internal)   │───────────────┤
        │  adapter SMS │ adapter SMTP      │               │
        └──────┬───────────────┬───────────┘               │
               │ HTTP          │ SMTP :25 (tanpa auth/TLS) │
               ▼               ▼                           │
        ┌────────────┐  ┌──────────────────────────────┐   │
        │ Provider   │  │ relay.telkomsel.co.id        │   │
        │ SMS (HTTP) │  │ 10.38.37.73:25               │   │
        └────────────┘  └──────────────────────────────┘   │
                                                           │
        ┌──────────────────────────────────┐               │
        │ admin-cli (docker compose run)   │───────────────┘
        │ key create/revoke/list · DLQ     │
        └──────────────────────────────────┘
```

## 3. Data flow

### 3.1 Kirim SMS — `POST /v1/sms`

1. nginx terima TLS, teruskan ke `api:3000`, set `X-Forwarded-For`.
2. Auth: ambil `X-Api-Key` → `SHA-256(pepper‖key)` → cari `api_keys.key_hash` (unique index). Tidak ketemu / `is_active=false` → 401. Dapat `app_id`. Update `last_used_at` (async, maks 1×/menit per key).
3. Rate limit: Redis `INCR gw:rl:{key_id}:s:{epoch_dtk}` (limit 10) dan `gw:rl:{key_id}:b:{epoch_dtk/10}` (limit 50). Lewat → 429 + `Retry-After`; **tidak** INSERT, **tidak** audit sebagai terkirim.
4. Validasi: `request_id` UUID v4 valid, `to` E.164 (`^\+[1-9]\d{7,14}$`), `message` ≤ 1600 char, `priority ∈ {otp,bulk}`. Gagal → 400, tidak ada baris DB.
5. Idempotency: hitung `body_hash = SHA-256(to‖message‖priority)`. `SET gw:idem:{app_id}:{request_id} <hash> NX EX 86400`.
   - NX gagal → baca nilai lama: hash sama → 200 (body + status terkini dari DB); beda → 409.
   - Catatan: baris DB `UNIQUE(app_id, request_id)` adalah pengaman kedua bila Redis hilang.
6. `INSERT messages` (`status='queued'`, `attempts=0`, `body_redacted`, `body_len`, `body_hash`, `provider_name` dari config) → dapat `id`.
7. `INSERT audit_events` (`event='accepted'`, `actor=app_id`).
8. `LPUSH gw:q:{priority}` payload `{message_id, channel, priority, enqueued_at}`.
9. Balas **202** `{request_id, status:"queued", id}`. Setelah ini pesan dijamin diproses (lihat §5.4).

### 3.2 Kirim email — `POST /v1/email`

Langkah 1–3 identik (rate limit sama, per API key).
4. Validasi: `request_id` UUID v4, `to` sintaks RFC 5322 sederhana (1 alamat, tanpa koma/spasi), `subject` ≤ 255 char tanpa CR/LF (cegah header injection), `body` atau `body_html` wajib ada satu, total payload ≤ 1 MB.
5. Idempotency sama, `body_hash = SHA-256(to‖subject‖body‖body_html)`.
6. `INSERT messages` (`channel='email'`) + `audit_events`.
7. `LPUSH gw:q:{priority}`.
8. **202**.

Worker: `nodemailer` → transport SMTP `10.38.37.73:25`, `secure=false`, `ignoreTLS=true` (STARTTLS belum dikonfirmasi, C1), `tls.servername` dari config. `multipart/alternative` bila `body_html` ada. Balasan 2xx → `sent`; 4xx transient → retry; 5xx/550 → `failed` permanen.

### 3.3 Status transisi (kanonik, satu arah)

```
queued ──attempt ok──► sent ──delivered──► delivered
  │                     └──── failed ────► failed
  ├──error permanen──────────────────────► failed
  └──3× gagal────► queued(retry) ──habis──► dead_letter ──replay(CLI)──► queued
```

## 4. Keputusan teknologi

| Keputusan | Dipilih | Alternatif ditolak | Alasan |
|---|---|---|---|
| Bahasa/framework API | **NestJS + TypeScript (Fastify)** | FastAPI (Python), Express | Satu bahasa dengan worker & CLI → adapter provider dipakai ulang tanpa port ganda. NestJS punya DI untuk swap adapter (US-10) dan guard untuk auth/rate limit. Fastify: overhead ~3× lebih kecil dari Express, cukup untuk p95 < 300 ms |
| Antrean | **Redis list + BLMPOP** | Kafka, RabbitMQ, Redis Streams, BullMQ | 50 pesan/hari. List = 3 perintah (`LPUSH`/`BLMPOP`/`LREM`), tanpa komponen baru, tanpa konsumen grup. Stream butuh `XACK`+`XAUTOCLAIM` (lebih banyak state, bug potensial), Kafka/Rabbit butuh ≥ 1 broker (RAM 512 MB–1 GB) untuk beban yang tidak ada |
| Prioritas | **2 list terpisah per lane, BLMPOP dengan urutan key** | 1 list + sorting, priority queue di ZSET | `BLMPOP 2 0 LEFT gw:q:otp gw:q:bulk` = prioritas keras, atomik, tanpa busy-loop. Satu list berprioritas butuh Lua/scan |
| Retry terjadwal | **ZSET `gw:delay:{lane}` skor epoch-ms** | `sleep` di worker, cron per pesan | Worker tidak boleh tidur per pesan (blokir lane). ZSET + scheduler 1 dtk = tepat waktu ±1 dtk, murah |
| Reliable queue | **BRPOPLPUSH-style: `BLMPOP` + processing list + heartbeat** | `BRPOP` polos (pesan hilang saat crash) | Lihat §5 |
| DB | **PostgreSQL existing, schema `gw`** | SQLite, Postgres baru di VM | Constraint K3. SQLite tidak boleh untuk data audit multi-pembaca |
| Counter rate limit | **Redis INCR** | Tabel Postgres | 10 req/dtk = 864k baris/hari kalau di DB. Redis O(1)+TTL otomatis |
| Email | **nodemailer** | library SMTP tulis sendiri, SES/API | Satu-satunya yang matang di Node; dukung `ignoreTLS` & `multipart/alternative` |
| Log | **pino JSON + redaksi path** | Winston, log plaintext | Paling cepat, redaksi terstruktur (`redact: ['body','body_html','recipient'])` → US-13 |
| Metrik | **`/health` berisi counter + `/metrics` teks Prometheus (opsional)** | Stack Prometheus+Grafana di VM | 1 VM tidak kuat menampung stack observability; teks Prometheus cukup bila nanti ada scraper |

## 5. Desain antrean 2 lane

### 5.1 Struktur key Redis

| Key | Tipe | Isi | TTL |
|---|---|---|---|
| `gw:q:otp` | list | `message_id` (payload JSON kecil), LPUSH head | — |
| `gw:q:bulk` | list | idem | — |
| `gw:proc:{worker_id}` | list | in-flight, ditulis oleh `BLMPOP` (sumber→tujuan) | — (dibersihkan reaper) |
| `gw:delayed:otp` / `gw:delayed:bulk` | zset | member `message_id`, score `epoch_ms_jatuh_tempo` | — |
| `gw:worker:{worker_id}` | string | heartbeat, `SET EX 30` tiap 10 dtk | 30 dtk |
| `gw:idem:{app_id}:{request_id}` | string | `body_hash` (64 hex) | 86400 dtk |
| `gw:rl:{key_id}:s:{epoch_dtk}` | string (counter) | jumlah request | 2 dtk |
| `gw:rl:{key_id}:b:{epoch_dtk/10}` | string (counter) | jumlah request | 12 dtk |
| `gw:inflight:{message_id}` | string | `1`, penanda anti-dobel antar worker | 900 dtk |

Key ID untuk rate limit = `api_keys.id` (bukan `app_id`) → revoke + buat key baru = counter baru, tidak mewarisi pemakaian.

### 5.2 Worker mengambil kerja (prioritas keras)

```
loop:
  hasil = BLMPOP 2 0 LEFT gw:q:otp gw:q:bulk     # blokir maks 2 dtk
  jika kosong: lanjut (cek heartbeat, jalan)
  # BLMPOP memindahkan atomik sumber → tujuan → tidak ada jendela "sudah diambil, belum tercatat"
  proses(hasil)
  LREM gw:proc:{worker_id} 0 payload            # hanya setelah status final/retry tercatat di DB
```

- Key `otp` disebut lebih dulu → selama `otp` tidak kosong, `bulk` tidak pernah disentuh. US-16 terpenuhi tanpa bobot/skor.
- Redis < 6.2 (tanpa `BLMPOP`) → fallback: `BRPOPLPUSH gw:q:otp gw:proc:{wid}` timeout 1 dtk; bila `nil` → `BRPOPLPUSH gw:q:bulk gw:proc:{wid}` timeout 5 dtk. Biaya: saat lane `otp` sepi ada jeda ≤ 1 dtk sebelum ambil `bulk` (masih < SLA).
- 2 worker proses = 2 processing list; keduanya boleh ambil dari lane mana pun.

### 5.3 Jaminan tidak ada pesan hilang

| Kegagalan | Perilaku | Bukti |
|---|---|---|
| Worker mati saat pesan di `proc` | Heartbeat `gw:worker:{id}` kedaluwarsa dalam ≤ 30 dtk. Reaper (di scheduler) menemukan worker tanpa heartbeat + `proc` tidak kosong → `RPOPLPUSH` tiap item kembali ke `gw:q:{priority}` | Pesan tidak hilang; `attempts` tidak bertambah karena attempt baru dicatat setelah `UPDATE ... status='sending'` |
| Worker mati setelah provider menerima, sebelum `LREM` | Pesan dikirim ulang → duplikat. Dicatat di `message_attempts` (dua baris sukses) dan `audit_events.event='duplicate_suspected'` | Semantik **at-least-once**, sesuai US-06. Mitigasi duplikat: `gw:inflight:{message_id}` + `provider_message_id` disimpan agar terlihat |
| Redis restart | AOF `appendfsync everysec` → maks 1 dtk hilang. Baris `messages.status='queued'` di Postgres yang tidak punya key antrean dipulihkan job rekonsiliasi (tiap 5 mnt: `queued` & `updated_at < now()-10mnt` → LPUSH ulang, idempoten via `gw:inflight`) | Redis bukan sumber kebenaran |
| Redis mati total | `/ready` 503 → client retry; setelah Redis hidup, rekonsiliasi memulihkan dari Postgres | Kehilangan 0 untuk request yang sudah dijawab 202 dan sudah COMMIT |
| Proses mati di antara INSERT dan LPUSH | Baris `queued` tanpa key → ditangkap rekonsiliasi 10 mnt | Celah maks 10 mnt, tidak hilang |
| Provider timeout 10 dtk | Dianggap error retryable → masuk `gw:delayed:*` | Tidak menggantung worker |

### 5.4 Retry & dead-letter

- Attempt dicatat **sebelum** panggilan provider: `attempts = attempts + 1`, `INSERT message_attempts(attempt_no=n, status='sending')`, `UPDATE messages SET status='sending'` (internal, tidak diekspos API; API memetakan `sending` → `queued`).
- Error retryable: timeout, 5xx, 429, connection refused → `delay[n]` = 30 dtk, 120 dtk, 600 dtk; `ZADD gw:delayed:{lane} now+n`. `messages.status` tetap `queued`.
- Error permanen: 4xx selain 429, 550/551/553, nomor invalid → `failed`, `error_code` dari provider, tanpa retry.
- `attempts = 3` dan gagal lagi → `status='dead_letter'`, `audit_events(event='dead_letter', detail={priority, error_code})`, **tidak** masuk list mana pun. DLQ = query DB, bukan key Redis.
- Replay (CLI): `UPDATE status='queued', attempts=0` + `LPUSH gw:q:{priority}` + audit `event='replayed'`, `actor=<operator>`.

## 6. Deployment 1 VM

```
/home/gw/                      # root deploy, dimiliki user deploy, di-grant ke grup docker
├── compose.yaml
├── config/gateway.yaml        # non-sensitif
├── config/gateway.env         # sensitif, chmod 600, tidak di git
├── nginx/                      # hanya bila nginx host belum ada; kalau sudah ada, pakai blok server
└── logs/                       # volume log pino + nginx
```

| Service | Image | Port | Volume | Healthcheck | Restart |
|---|---|---|---|---|---|
| `nginx` | `nginx:1.24` (di-load dari tar rilis) | `443:443`, `80:80` | `./nginx/conf.d:/etc/nginx/conf.d:ro`, `./logs/nginx:/var/log/nginx` | `wget -qO- http://localhost/healthz` | `unless-stopped` |
| `api` | `gw/app:${TAG}` (di-load dari tar rilis) | `3000` (internal saja) | `./config:/app/config:ro`, `./logs:/app/logs` | `node dist/cli.js healthcheck` (GET /health, exit 1) | `unless-stopped` |
| `worker` | sama (`command: node dist/worker.js`) | — | idem | `node dist/cli.js worker-healthcheck` (cek heartbeat sendiri di Redis) | `unless-stopped` |
| `redis` | `redis:7-alpine` (di-load dari tar rilis) | `6379` (internal saja) | `redis-data:/data` | `redis-cli ping` | `unless-stopped` |

- Network: satu bridge `gw-net`. `api` & `worker` di `gw-net` + butuh egress ke `10.38.37.73:25` dan API provider SMS (host outbound, bukan port publish).
- **Tidak ada port yang di-publish** kecuali 443/80 di nginx. Redis & api hanya reachable antar-container.
- Redis: **container sendiri, bukan reuse instance existing.** `--appendonly yes --appendfsync everysec --maxmemory 256mb --maxmemory-policy noeviction`. **`noeviction` wajib** — `allkeys-lru` bisa membuang item antrean.

### 6.1 Redis terpisah — keputusan (2026-12-08)

VM target sudah punya `fbb-redis`, milik aplikasi FBB. **Tidak dipakai.** Gateway menjalankan
container `redis` sendiri di network `gw-net`.

| Alasan | Detail |
|---|---|
| `maxmemory-policy` level instance | Tidak bisa diatur per-pemakai. FBB butuh `allkeys-lru`, gateway butuh `noeviction`. Satu instance tidak bisa dua-duanya |
| Kepemilikan | `fbb-redis` milik aplikasi lain. Perubahan setelan di sana jadi risiko gateway yang tidak bisa dikendalikan |
| Isolasi restart | Restart/upgrade Redis FBB tidak boleh menghentikan antrean OTP |
| Biaya | ~10 MB RAM idle, limit 256 MB. Pada VM 4 GB, dapat diabaikan |

Port tidak di-publish. `api` dan `worker` mencapai Redis lewat `gw-net` (hostname `redis:6379`).
- Resource limit: `api` 0.5 CPU/512 MB, `worker` 0.5 CPU/512 MB, `redis` 0.5 CPU/256 MB, `nginx` 0.25 CPU/128 MB. Total ≈ 1.75 CPU / 1.4 GB → VM 2 vCPU/4 GB cukup.
- Egress keluar: hanya `10.38.37.73:25` + endpoint provider SMS + `PGHOST:5432`. Semua lewat proxy korporat bila diwajibkan (`HTTP_PROXY` untuk adapter SMS).
- Migrasi DB: job sekali jalan `docker compose run --rm api node dist/cli.js migrate` (SQL file berurutan, tabel `gw.schema_migrations`), dijalankan CI sebelum `up -d`. Tidak ada auto-migrate saat start (hindari 2 replika balapan).
- Deploy (tanpa registry, lihat §6.2): mesin build `docker build` → `docker save | gzip` → `scp` ke
  `/home/gw/images/` → VM `docker load` + `TAG=<tag> docker compose up -d --remove-orphans`, lalu
  tunggu `/ready` 200 maks 60 dtk; gagal → `docker load` tar rilis sebelumnya + `TAG=<tag-lama>
  docker compose up -d` (rollback image, bukan DB).

### 6.2 Distribusi image tanpa registry (keputusan 2026-12-09)

Registry internal **belum tersedia dari perusahaan**. Image dipaket sebagai file, bukan di-push.
Build di mesin yang punya internet; VM produksi tidak pernah menarik image dari mana pun.

| # | Langkah | Dijalankan di | Perintah |
|---|---|---|---|
| 1 | Build | mesin build | `docker build -t gw/app:$TAG .` |
| 2 | Paket | mesin build | `docker save gw/app:$TAG redis:7-alpine nginx:1.24 \| gzip -1 > gw-images-$TAG.tar.gz` |
| 3 | Kirim | mesin build | `scp gw-images-$TAG.tar.gz deploy@<vm>:/home/gw/images/` |
| 4 | Muat | VM | `docker load -i /home/gw/images/gw-images-$TAG.tar.gz` |
| 5 | Jalankan | VM | `TAG=$TAG docker compose up -d --remove-orphans` |

- Tag rilis = `<YYYYMMDD>-<git-sha-12>`, **bukan** `latest`/`dev`. Rollback = `docker load` tar rilis
  sebelumnya + `TAG=<tag-lama> docker compose up -d`; simpan 2 tar terakhir di VM.
- `compose.yaml` memakai `pull_policy: never` di tiap service → compose tidak pernah mencoba pull.
  Kalau image belum di-load, gagal cepat dengan pesan jelas, bukan menggantung menunggu timeout.
- Base image build (`node:20-bookworm-slim`) tidak perlu masuk tar; hanya dipakai saat build.
  Isi tar: `gw/app:$TAG`, `redis:7-alpine`, `nginx:1.24`. Ukuran ≈ 150 MB gzip.
- Konsekuensi diterima: rilis butuh langkah transfer semi-otomatis, tidak ada `compose pull`, build
  hanya bisa di mesin berinternet. Kalau registry internal tersedia nanti: ubah prefix `image:` +
  tambah stage push di pipeline; tidak ada perubahan kode aplikasi.

## 7. Konfigurasi

Dua lapis: `config/gateway.yaml` (boleh masuk git, non-sensitif) + `config/gateway.env` (sensitif, chmod 600). Env menang atas file. Validasi saat start dengan skema (zod): field hilang/tipe salah → proses exit 1 dengan pesan field (US-12 fail-fast).

| Field | Sumber | Contoh | Wajib |
|---|---|---|---|
| `server.port` | yaml | `3000` | ya |
| `server.trustProxy` | yaml | `true` | ya |
| `db.host` / `db.port` / `db.name` / `db.schema` | yaml | `10.10.5.20` / `5432` / `gwdb` / `gw` | ya |
| `db.dsn` | env `PG_DSN` | `postgres://gw_app@10.10.5.20:5432/gwdb` (kredensial via `~/.pgpass` container atau `PGPASSFILE`) | ya |
| `db.poolMax` | yaml | `10` | ya |
| `redis.host` / `redis.port` / `redis.db` | yaml | `redis` / `6379` / `0` | ya |
| `apiKey.pepper` | env `GW_KEY_PEPPER` | 32 byte acak base64 | ya |
| `apiKey.headerName` | yaml | `X-Api-Key` | tidak (default) |
| `rateLimit.rps` / `rateLimit.burst` | yaml | `10` / `50` | ya |
| `retry.attempts` | yaml | `3` | ya |
| `retry.delaysSec` | yaml | `[30, 120, 600]` | ya |
| `provider.timeoutMs` | yaml | `10000` | ya |
| `providers.sms.active` | yaml | `vendor-a` | ya |
| `providers.sms.vendor-a.endpoint` | yaml | `http://10.20.30.40/sendsms` | ya |
| `providers.sms.vendor-a.apiKey` | env `SMS_API_KEY` | — | ya |
| `providers.email.active` | yaml | `relay` | ya |
| `providers.email.relay.host` / `.port` | yaml | `relay.telkomsel.co.id` / `25` | ya |
| `providers.email.relay.auth` | yaml | `none` | ya |
| `providers.email.relay.starttls` | yaml | `false` | ya |
| `providers.email.relay.from` | yaml | `no-reply@telkomsel.co.id` | ya (C2) |
| `limits.smsMaxChars` / `limits.emailMaxBytes` | yaml | `1600` / `1048576` | ya |
| `retention.auditDays` | yaml | `90` | ya |
| `retention.purgeBatch` / `retention.purgeHour` | yaml | `5000` / `2` | ya |
| `log.level` / `log.redact` | yaml | `info` / `["body","bodyHtml","recipient"]` | ya |

Aturan: nilai sensitif **tidak pernah** dicetak. Saat start, config di-log dalam bentuk tersensor (`apiKey: "***"`), dan daftar key yang tersensor dibangkitkan dari skema (bukan daftar manual) supaya field baru tidak lupa.

## 8. Auth & Identity Gap

| Aspek | Desain |
|---|---|
| Bentuk API key | `gw_<8 char acak base62>_<32 char acak base62>` — 192 bit entropi. Prefix `gw_` untuk deteksi saat log/scan |
| Penyimpanan | `api_keys.key_hash = SHA-256(pepper ‖ key)` hex. Pepper dari env, tidak di DB. **Tanpa** bcrypt/argon2: key adalah 192-bit acak (bukan pilihan manusia), jadi hash cepat aman dan lookup bisa langsung pakai unique index → 1 query, tanpa scan tabel |
| Lookup | `SELECT id, app_id, is_active FROM gw.api_keys WHERE key_hash = $1` (unique index) |
| Otorisasi | `app_id` **selalu** dari baris key, tidak pernah dari body. Body dengan `app_id` diabaikan (ditolak 400 `UNKNOWN_FIELD` bila `strict`) |
| Rotasi | CLI `key create --app X` → tampil sekali; `key revoke --app X` → `is_active=false, revoked_at=now()`. Rotasi = buat baru lalu revoke lama setelah app pindah (key lama tetap valid sampai di-revoke → tidak ada downtime). Efek ≤ 1 detik karena lookup per request (tanpa cache) |
| `last_used_at` | Update async, dibatasi 1×/menit per key (hindari 1 UPDATE/request) |
| Vendor tanpa akun corp | Tidak lewat LDAP/SIAD. Tim platform membuatkan key atas nama PIC (`pic_name`, `pic_unit` = vendor + nama vendor), menyerahkan lewat kanal resmi (bukan chat pribadi), dan me-revoke saat kontrak/PIC berakhir. Audit mencatat `app_id` + `pic_unit` → jejak tetap ada walau tanpa identitas corp |
| Kenapa bukan LDAP | (a) Vendor tidak punya akun; (b) auth service-ke-service dengan kredensial user corp = anti-pattern (tak bisa dicabut per app); (c) 1 VM tidak boleh bergantung ke DC saat relay down |
| Transport | TLS internal wajib di nginx. Tanpa TLS, API key setara plaintext → larang akses non-443 di firewall host |

## 9. Observability

| Jalur | Isi | Catatan |
|---|---|---|
| Log aplikasi | JSON pino, 1 baris/event: `ts, level, request_id, app_id, channel, status, attempts, duration_ms, error_code` | **Tidak** memuat `recipient` penuh, `body`, `body_html`, atau header `X-Api-Key`. Redaksi di level logger (`redact`), bukan disiplin penulis kode |
| Log akses nginx | `$request_id $status $request_time`, tanpa query string | 90 hari rotasi |
| Audit DB | `audit_events` (lihat DDL) — sumber kebenaran forensik | 90 hari |
| `/health` | `{status, version, uptime_s, components:{db, redis, sms_provider, smtp_relay}, dlq_count, queue:{otp, bulk, delayed}}` | Selalu 200 bila proses hidup. `dlq_count` = query `count(*) WHERE status='dead_letter'` (index parsial, < 5 ms) |
| `/ready` | 200 hanya bila DB `SELECT 1` dan Redis `PING` < 200 ms | 503 bila salah satu mati. Target < 500 ms (US-09) |
| `/metrics` | teks Prometheus: `gw_requests_total{channel,status}`, `gw_send_duration_seconds`, `gw_queue_depth{lane}`, `gw_dlq_size` | Opsional, tanpa dependency; siap bila scraper ditambahkan |
| Alarm (di luar gateway) | `dlq_count > 10`, `/ready` != 200 selama 2 mnt, `gw_queue_depth{otp} > 100` | Gateway hanya menyediakan angka |

## 10. Non-functional

| Aspek | Target | Cara |
|---|---|---|
| Latensi enqueue | p95 < 300 ms | 1 INSERT message + 1 INSERT audit + 1 LPUSH + 3 Redis round-trip (pipeline). Tidak ada panggilan provider di jalur request |
| Throughput | 10 req/dtk desain, 50 SMS/hari nyata | 1 proses api (0.5 CPU) sanggup > 300 req/dtk enqueue. Angka 10 hanya batas rate limit |
| Kehilangan pesan | 0 setelah 202 | §5.3 |
| Duplikasi | mungkin (at-least-once), tercatat | `gw:inflight` + `provider_message_id` |
| Retensi 90 hari | `audit_events`, `messages`, `message_attempts` | Job purge harian 02:00, batch 5.000 baris, `DELETE ... WHERE created_at < now()-90d` berulang sampai 0 lalu `VACUUM (ANALYZE)`. Lihat `04-ddl.md` §6 |
| Backup | tanggung jawab **tim DB existing** | Gateway tidak punya akses `pg_dump` penuh. SLA: butuh PITR untuk schema `gw`; minta jadwal dump harian + WAL archiving dari tim DB. Kalau tidak bisa: `pg_dump -n gw` harian oleh user `gw_app` ke share internal (RPO 24 jam) |
| Redis durability | AOF everysec | Kehilangan ≤ 1 dtk, dipulihkan rekonsiliasi |
| Keamanan | TLS internal, key hash+pepper, body diredaksi, isi OTP = panjang+hash saja | §8, §9 |

## 11. SPOF yang diterima (1 VM) & mitigasi murah

| SPOF | Dampak | Mitigasi murah (sudah termasuk desain) |
|---|---|---|
| VM mati / host reboot | Pengiriman berhenti | `restart: unless-stopped` + `systemctl enable docker`. RTO target 30 mnt (manual start). Postgres tetap hidup karena beda host → data aman |
| Redis mati | Enqueue 503 | `/ready` 503 → client retry (aman, idempoten). Rekonsiliasi mengembalikan pesan `queued` yang yatim |
| Worker mati | Pesan menumpuk | Reaper mengembalikan in-flight; compose restart; `dlq_count`/queue depth untuk alarm |
| Disk penuh (log) | Semua mati | `logrotate` 7 hari × 100 MB, `--maxmemory 256mb`, alert disk 80% |
| nginx mati | API tak terjangkau | `restart: unless-stopped`; healthcheck container |
| PG existing mati | Tidak bisa terima request | Bukan kendali gateway. `/ready` 503, pesan tidak diterima (lebih baik daripada diterima lalu hilang) |
| Provider SMS mati | Pesan ke DLQ | Retry 3×; DLQ + alarm; replay setelah pulih |
| Relay menolak IP | Email `failed` | Cek allowlist; `error_code` dari relay tersimpan |

Ditolak karena 1 VM: replika Redis/Sentinel, replika api di host kedua, load balancer aktif-aktif, K8s. Semua menambah komponen tanpa menambah ketersediaan nyata (tetap 1 host).

## 12. Risiko & keputusan yang butuh persetujuan

| # | Risiko / keputusan | Dampak | Rekomendasi | Butuh siapa |
|---|---|---|---|---|
| R1 | Relay port 25 **tanpa TLS** → isi email (bisa berisi OTP) plaintext di segmen internal | Penyadapan dalam jaringan | Terima untuk MVP (PRD sudah menyetujui), mitigasi: isi OTP tidak di-log, dan batasi kirim OTP via email hanya bila mendesak | Security |
| R2 | STARTTLS belum dikonfirmasi (C1) | Perubahan transport | Uji `openssl s_client -starttls smtp` saat sprint 1; bila didukung → `starttls:true` (1 baris config) | Infra |
| R3 | Alamat pengirim (C2) belum pasti | Email bisa ditolak 550 | Uji kirim pertama sprint 1; simpan `from` di config | Infra |
| R4 | Endpoint + kredensial provider SMS (C3) belum ada | Sprint 1 terblokir di adapter | Minta sebelum sprint 1 hari 3; adapter punya mode `mock` untuk dev | Vendor mgmt |
| R5 | Backup/PITR schema `gw` belum jadi SLA tim DB | Kehilangan audit bila host DB rusak | Minta komitmen tertulis: dump harian + retensi 30 hari | Tim DB |
| R6 | Grant DB: gateway butuh CREATE/ALTER di schema `gw` untuk migration | Tim DB mungkin menolak | Alternatif: tim DB menjalankan file DDL kami; gateway hanya DML. Pilih ini bila grant DDL ditolak | Tim DB |
| R7 | Retensi 90 hari = **hapus** atau **arsip**? PRD menyebut "dipindah/dihapus" + agregat 1 tahun | Kepatuhan audit | Rekomendasi: hapus detail > 90 hari, simpan agregat harian (`audit_daily`) 1 tahun. Perlu keputusan karena menambah 1 tabel + job | Compliance |
| R8 | Vendor tanpa akun corp memegang API key di mesin mereka | Key bocor | Terima (PRD), wajib: key per app + revoke saat kontrak habis + larangan key di repo vendor | Security/PM |
| R9 | Duplikat pesan saat worker mati setelah provider menerima | OTP dobel, biaya dobel | Terima (at-least-once dinyatakan di PRD); bila tak bisa diterima → butuh idempotency key dari provider (di luar kendali kami) | PM |
| R10 | 1 VM di maintenance = downtime total | SLA 99,5% jam kerja sulit bila patching di jam kerja | Jadwalkan maintenance di luar jam kerja; dokumentasikan RTO 30 mnt | Infra |

## 13. Yang TIDAK dipakai (dan kenapa)

Volume nyata **~50 SMS/hari** (± 2 pesan/jam). Setiap komponen di bawah menambah RAM, attack surface, dan beban operasional tanpa membeli apa pun pada beban ini.

| Tidak dipakai | Kenapa tidak |
|---|---|
| **Kafka** | Butuh ≥ 1 broker (RAM 1 GB+), Zookeeper/KRaft, partisi, consumer group. Untuk 50 pesan/hari = 0,0006 pesan/dtk. Redis list 3 perintah sudah cukup |
| **RabbitMQ** | Broker kedua (RAM 200–500 MB) + Erlang + manajemen antrean. Fitur yang kita butuhkan (prioritas, delay, ack) sudah ada di Redis list+ZSET tanpa proses baru |
| **Kubernetes / K8s** | 1 VM, 4 container. K8s butuh control plane ≥ 2 GB RAM. Compose + systemd memberi hal yang sama (restart, healthcheck, log) dengan 0 cluster |
| **Redis Streams + consumer group** | `XACK`/`XAUTOCLAIM`/PEL menambah state yang harus di-debug, untuk keuntungan (replay histori) yang tidak dipakai — DLQ kita di Postgres |
| **BullMQ / Bull** | Bungkus Redis list dengan API lebih besar, penjadwal sendiri, dashboard (butuh UI). Kita butuh 2 list + 1 ZSET = ± 80 baris kode |
| **Redis Cluster / Sentinel** | 1 VM. Sentinel di host yang sama tidak menambah ketersediaan |
| **Service mesh (Istio/Linkerd)** | 4 container, 1 host. Tidak ada traffic antar-service yang butuh mTLS/routing |
| **ELK / Loki / Grafana stack** | RAM 1–2 GB untuk 50 pesan/hari. Log JSON + `grep`/`jq` + rotasi 7 hari cukup; Prometheus scraper bisa ditambah tanpa mengubah gateway |
| **pgcrypto** | Tidak dijamin ada di instance tim. `gen_random_uuid()` sudah built-in sejak PG 13; hash dihitung di aplikasi (Node `crypto`). Tidak ada dependency extension sama sekali |
| **Partisi tabel PostgreSQL** | 90 hari × 50 = ~4.500 baris `messages`. Partisi baru berguna > 1 juta baris/bulan |
| **UI web / portal self-service** | Non-goal MVP (PRD). CLI untuk ≤ 10 app |
| **Webhook callback** | Non-goal MVP. Polling `GET /v1/messages/{id}` cukup; webhook butuh retry, penandatanganan, dan endpoint penerima yang harus hidup |
| **Mail server sendiri** | Non-goal. Relay internal sudah ada |
| **Multi-provider failover** | Non-goal MVP. Abstraksi adapter disiapkan (US-10) supaya penambahan provider = config, bukan refactor |
| **LDAP di jalur request** | Menambah dependency ke DC pada setiap kirim; vendor tak punya akun. API key per app lebih tepat |
| **ORM auto-migrate saat start** | 2 container bisa balapan; migration eksplisit via CLI job di CI |
| **Sidecar/agent monitoring (Datadog dll)** | Tidak ada internet, tidak ada agen yang bisa dipasang |

**Ambang untuk berubah** (tulis di sini supaya keputusan bisa ditinjau ulang dengan angka):

| Kalau | Pindah ke |
|---|---|
| > 50 pesan/dtk berkelanjutan ATAU butuh replay histori > 24 jam | Redis Streams, lalu Kafka bila > 500/dtk |
| Butuh > 1 VM / SLA 99,9% | Redis Sentinel + 2 replika api + LB, Postgres replika |
| Butuh dashboard untuk > 20 app | UI baca-saja + `audit_daily` (B6/B9) |
| Audit > 5 juta baris dan purge mulai mengganggu | Partisi bulanan `messages`/`audit_events` + `pg_partman` atau BRIN |
