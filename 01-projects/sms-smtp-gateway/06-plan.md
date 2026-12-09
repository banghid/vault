# 06 — Plan: Task Breakdown & Sprint SMS/SMTP Gateway MVP 1.0

| Field | Isi |
|---|---|
| Versi | 1.0 |
| Fase | Dev planning |
| Input | `03-arch.md`, `04-ddl.md`, `05-api-spec.md`, 16 user story |
| Tim | 2 programmer (P1 = API/DB, P2 = worker/infra) |
| Durasi | 4 minggu (2 sprint × 2 minggu) + UAT 1 minggu |
| Kapasitas | 40 hari-orang bruto → **34 hari-orang produktif** (85%, sisanya ceremony/review/buffer) |

## 1. Ringkasan eksekusi

- **Sprint 0 (3–4 hari, sebelum sprint 1):** prasyarat infra & akses. Tanpa ini programmer berhenti di hari ke-2. Checklist di §7.
- **Sprint 1 (minggu 1–2):** jalur tulis pesan + baca status. P1: DB layer, auth, `/v1/sms`, `/v1/email`, idempotency, status. P2: scaffold, config, logging, Compose+nginx, migration runner, test harness, CI.
- **Sprint 2 (minggu 3–4):** jalur kirim. P2: worker loop, adapter SMS/SMTP, retry/backoff, DLQ, reaper, rekonsiliasi. P1: rate limit, CLI admin, `/health`+`/ready`, purge + `audit_daily`.
- **UAT (minggu 5):** client integrasi sendiri, tim standby. Fix bug P0/P1 saja. **T-25 (dokumentasi) dikerjakan di sini** karena kapasitas sprint 2 sudah penuh setelah T-27 masuk.
- Demo akhir sprint 1: `curl` POST `/v1/sms` → 202, baris `messages` `status=queued`, item muncul di `gw:q:otp`. Tanpa worker.
- Demo akhir sprint 2: SMS nyata terkirim ke nomor uji + email nyata ke mailbox uji, retry terlihat di `message_attempts`, DLQ bisa di-replay.

Angka: 26 task (18 fitur + 8 non-fitur), **34,5 hari-orang** (Sprint 1: 18,5 · Sprint 2: 16). Sisa 0,5 hari-orang = buffer.

## 2. Task breakdown

Ukuran: **S** ≤1,5 hari · **M** 2–3 hari · **L/XL** tidak dipakai (semua task >3 hari sudah dipecah).

### Sprint 1 — Task

| ID | Judul | US | Size | Dep | Hari | DoD (verifikasi) |
|---|---|---|---|---|---|---|
| T-01 | Scaffold project: monorepo `apps/api`, `apps/worker`, `packages/core`, tsconfig strict, eslint, vitest | — | S | Sprint 0 | 1,5 | `pnpm build` dan `pnpm test` lulus di mesin dev tanpa internet (semua paket resolve dari mirror internal); `tsc --noEmit` 0 error; ada 1 test placeholder lulus |
| T-02 | Config loader + skema zod fail-fast | US-12 | S | T-01 | 1 | Start dengan config valid → log `config loaded`; hapus 1 field wajib (mis. `GW_KEY_PEPPER`) → proses exit kode 1 dengan pesan menyebut nama field + file; ada unit test 6 kasus (3 valid, 3 invalid) |
| T-03 | Logger pino + redaksi field sensitif | US-13 | S | T-01 | 1 | Test: log objek berisi `message`, `recipient`, header `x-api-key` → output stdout hanya `***`/hash, tidak ada isi asli; grep output test = 0 kemunculan isi asli; `request_id` + `app_id` tetap tercetak |
| T-04 | Dockerfile multi-stage + `compose.yaml` (nginx/api/worker/redis) + konf. nginx TLS | — | M | T-01, T-02 | 2 | `docker compose up -d` di VM: 4 container `healthy`; `curl -k https://localhost/health` → 200; body 3 MB → 413 dari nginx; redis `config get maxmemory-policy` = `noeviction`, `appendonly` = `yes`; image hanya dari registry internal (`docker compose config` grep image) |
| T-05 | Migration runner CLI (`migrate`) + apply `00_bootstrap.sql` s.d. `04_*.sql` | — | S | T-02, Sprint 0 | 1,5 | `gw migrate` di DB kosong → 6 tabel ada (`\dt gw.*`); jalankan ulang → "0 applied, 6 skipped", exit 0; `schema_migrations` berisi 5 baris; migration rusak (SQL invalid) → exit ≠0, tidak ada baris tercatat |
| T-06 | Layer `pg`: pool, query helper, repo `messages`/`audit_events`/`api_keys` + seed dev | — | S | T-05 | 1,5 | Repo insert `messages` mengembalikan `id`; insert 2 baris `(app_id, request_id)` sama → error unique terdeteksi sebagai kode `23505` (bukan 500); `gw seed` di DB dev membuat 2 `api_keys` + 5 `messages`; test integrasi repo 8 kasus lulus |
| T-07 | Auth guard `X-Api-Key`: hash SHA-256(pepper‖key), lookup, throttle `last_used_at` | US-03 | M | T-06 | 1,5 | Request tanpa header → 401 `UNAUTHENTICATED`; key salah → 401 `INVALID_KEY`; key valid → lanjut, `app_id` benar; `last_used_at` ter-update maks 1×/60 dtk (tes: 5 request dalam 10 dtk → hanya 1 update, cek lewat query); key revoke (`is_active=false`) → 401 dalam ≤1 req berikutnya |
| T-08 | Error envelope global filter + daftar kode error | US-01,02 | S | T-01 | 1 | Semua error keluar bentuk `{"error":{"code","message","request_id"}}`, tanpa field ekstra; test 6 kode (`VALIDATION_ERROR`, `INVALID_DESTINATION`, `MESSAGE_TOO_LONG`, `UNAUTHENTICATED`, `NOT_FOUND`, `UNKNOWN_FIELD`) masing-masing 1 kasus; tidak ada stack trace di respons |
| T-09 | `POST /v1/sms`: validasi, idempotency hook, INSERT `queued`, audit, LPUSH, 202 | US-01, US-16 | M | T-06, T-07, T-08 | 2 | Body valid → **202** `{request_id,status:"queued",id}`; baris `messages` `status='queued'`, `priority` sesuai, `body_len` = jumlah code point; `audit_events` 1 baris `event='accepted'`; `LLEN gw:q:otp|bulk` +1; `priority:"otp"` masuk ke `gw:q:otp`; `to` salah → 400 `INVALID_DESTINATION` dan **0** baris DB; 1601 char → 400 `MESSAGE_TOO_LONG`; test integrasi 12 kasus |
| T-10 | `POST /v1/email`: validasi RFC 5322 sederhana, subject tanpa CR/LF, payload ≤1 MB | US-02 | S | T-09 | 1 | Body valid → 202 + baris `channel='email'`; `to` mengandung koma → 400; `subject` mengandung `\r\n` → 400 (test injeksi header); tanpa `body` dan `body_html` → 400; payload 1,1 MB → 400 `MESSAGE_TOO_LONG`; test integrasi 8 kasus |
| T-11 | Idempotency Redis (`gw:idem:*`, TTL 86400) + fallback unique DB | US-04 | S | T-09 | 1,5 | Request sama 2× → respons ke-2 **200** (bukan 202), `SELECT count(*) FROM messages` = 1; body beda + `request_id` sama → 409 `IDEMPOTENCY_CONFLICT`; Redis di-flush lalu request ulang → tetap 200/409 via unique index (test khusus); `TTL gw:idem:{app}:{rid}` ≈ 86400 |
| T-12 | `GET /v1/messages/{request_id}` + masking `recipient` | US-05 | S | T-09 | 1 | 200 dengan `status` kanonik; `status='sending'` di DB dipetakan `queued` di respons (test khusus); `request_id` milik app lain → 404 `NOT_FOUND`; `recipient` di respons tersamar (`+6281****6789`), bukan nilai asli; UUID tidak valid → 400 |
| T-13 | `GET /health` + `GET /ready` | US-09 | S | T-06 | 0,5 | `/health` 200 tanpa cek dependensi (matikan PG → tetap 200); `/ready` 200 saat PG+Redis hidup, **503** saat PG dimatikan (tes: `docker stop` redis → 503 ≤2 dtk); body `{"status":"ok","checks":{...}}` |
| T-14 | Test harness integrasi (PG test instance + redis container, tanpa internet) | — | S | T-06 | 1 | `pnpm test:it` jalan dari nol: buat schema `gw_test`, apply migration, jalankan 40+ kasus, drop schema; total <90 dtk; tidak ada panggilan keluar (jalan dengan `--network none` untuk test non-HTTP); CI bisa memanggilnya |
| T-15 | CI pipeline (Jenkins/Drone lokal): lint → test → build → push image internal | — | S | T-01, T-14 | 1,5 | Push ke branch → pipeline hijau; stage test gagal (commit sengaja rusak) → pipeline merah, image tidak ter-push; image diberi tag `git-sha`; pipeline <8 menit; kredensial registry tersimpan di Jenkins credential, bukan di repo |
| **Σ** | | | | | **18,5** | |

### Sprint 2 — Task

| ID | Judul | US | Size | Dep | Hari | DoD (verifikasi) |
|---|---|---|---|---|---|---|
| T-16 | Abstraksi `SmsProvider`/`EmailProvider` + factory dari config `providers.*.active` | US-10 | S | T-02 | 1 | Ganti `providers.sms.active` di config → worker memakai implementasi lain tanpa ubah kode (test: 2 stub provider, assert yang dipanggil); nama provider tak dikenal di config → start gagal dengan pesan jelas; interface punya 1 method `send()` |
| T-17 | Adapter SMS HTTP: timeout 10 dtk, mapping respons → sukses/retryable/permanen | US-01, US-06 | M | T-16 | 2 | Nomor uji nyata → provider balas 2xx, adapter kembalikan `{ok:true, providerMessageId}`; stub 500/429/timeout → `retryable`; stub 400/401 → `permanent`; timeout di-set eksplisit (test pakai stub yang delay 11 dtk → gagal ≤12 dtk); unit test 10 kasus mapping |
| T-18 | Adapter SMTP (nodemailer): `10.38.37.73:25`, `secure=false`, `ignoreTLS=true`, multipart/alternative | US-02 | S | T-16 | 1,5 | Kirim ke mailbox uji → email diterima, header `From` sesuai config, `body_html` terbaca sebagai HTML; 550 → `permanent`; 451/421 → `retryable`; connection refused → `retryable`; unit test 6 kasus; tidak ada kredensial SMTP di kode (relay IP-allowlist) |
| T-19 | Worker loop `BLMPOP 2 0 LEFT gw:q:otp gw:q:bulk` + `gw:proc:{wid}` + heartbeat TTL 30s | US-01, US-16 | M | T-16, T-09 | 2 | LPUSH 3 item otp + 3 bulk → diproses otp semua lebih dulu (assert urutan di log); tiap item ada di `LRANGE gw:proc:{wid}` selama diproses, hilang setelah status final; `GET gw:worker:{id}` ada dan TTL ≤30; kill `-9` worker → key hilang ≤35 dtk; fallback `BRPOPLPUSH` aktif bila `BLMPOP` tidak tersedia (test dengan flag env) |
| T-20 | Pencatatan attempt + transisi status + retry ZSET + backoff 30/120/600 | US-06 | M | T-19, T-06 | 2,5 | Sebelum panggil provider: `messages.attempts` +1, `status='sending'`, 1 baris `message_attempts` `status='sending'` (assert via stub yang membaca DB saat dipanggil); gagal retryable → baris attempt `failed` + `ZADD gw:delayed:{lane}` skor = now+30s; attempt ke-2 +120s, ke-3 +600s; attempt 4 → `dead_letter`; gagal permanen → `failed` tanpa retry; unit test 9 kasus transisi + 1 test integrasi end-to-end |
| T-21 | Scheduler: ZSET jatuh tempo → LPUSH lane (interval 1 dtk) + DLQ `dead_letter` | US-06 | S | T-20 | 1 | Item dengan skor now+5s pindah ke lane dalam ≤2 dtk; tidak dobel-pindah (jalankan 2× dalam 3 dtk → `LLEN` +1 saja); `dead_letter` muncul di `messages` dan `gw dlq list` menampilkannya; `gw dlq replay <id>` → status balik `queued`, `attempts` reset 0, item ada di lane |
| T-22 | Reaper worker mati + rekonsiliasi 5 menit (`queued` >10 mnt tanpa key antrean) | US-06 | S | T-19 | 1,5 | Worker di-kill saat 2 item in-flight → reaper mengembalikan item ke lane asal ≤60 dtk (assert `LLEN` + `LLEN gw:proc` = 0); hapus key `gw:q:*` manual untuk baris `queued` `updated_at` 11 mnt lalu → muncul lagi di lane ≤5 mnt; jalankan 2× rekonsiliasi → tetap 1 item (idempoten via `gw:inflight`) |
| T-23 | Rate limit Redis INCR+EXPIRE: 10 rps, burst 50, fail-closed 503 | US-08 | S | T-07 | 1,5 | 11 request dalam 1 dtk → request ke-11 = 429 + header `Retry-After` ≥1; 51 request dalam 10 dtk → 429; 429 **tidak** membuat baris `messages`; Redis dimatikan → 503 `SERVICE_UNAVAILABLE` (fail-closed, bukan 200); counter `gw:rl:*` punya TTL ≤ window (tidak bocor key); unit test 6 kasus |
| T-24 | CLI admin: `key create/revoke/list`, `dlq list/replay`, `healthcheck`, `worker-healthcheck` | US-11 | M | T-07, T-21 | 2 | `gw key create --app-id x --name y` → cetak key plaintext **sekali** ke stdout, DB hanya simpan hash (grep DB = tidak ketemu plaintext); `key list` tampilkan `app_id,name,is_active,last_used_at`; `key revoke` → `is_active=false` + `revoked_at` terisi; `healthcheck` exit 0/1 sesuai kondisi (matikan PG → 1); `worker-healthcheck` exit 1 saat tidak ada heartbeat; semuanya jalan via `docker compose run --rm tools` |
| T-25 | Dokumentasi API untuk client + runbook deploy | — | S | T-12, T-17 | 1,5 | `docs/api.md`: 5 endpoint, contoh `curl` yang benar-benar dijalankan (copy-paste → 202), tabel kode error, contoh 409/429; `docs/deploy.md`: langkah `migrate` → `up -d` → smoke check, rollback 1 perintah; 1 halaman contoh integrasi (retry client pakai `request_id` sama); direview 1 orang non-penulis |
| T-26 | Smoke test E2E: 2 lane, SMS nyata, email nyata, retry nyata, redaksi log | Semua | S | T-20, T-23, T-24 | 1 | 1 perintah `pnpm smoke` kirim 1 SMS + 1 email nyata → keduanya `sent` ≤60 dtk; simulasi provider down (stub) → `attempts=2` lalu `sent`; grep seluruh log run = 0 kemunculan isi pesan/nomor asli; hasil dicatat di `docs/smoke-YYYYMMDD.md` |
| T-27 | Tabel `audit_daily` + job purge H-91 (agregasi sebelum DELETE, batch 5.000, VACUUM) + `gw purge` | US-07 | S | T-06 | 1,5 | Migration buat `audit_daily` (PK `day,app_id,channel,status,priority`); seed 12.000 baris `messages` berumur 91 hari → `gw purge` mengisi `audit_daily` dengan jumlah benar lalu menghapus semua; jalankan 2× → `audit_daily` tidak dobel (`ON CONFLICT DO NOTHING`), `DELETE` kedua 0 baris; baris 89 hari tetap ada; `gw purge --dry-run` tidak menghapus apa pun |
| **Σ** | | | | | **17,5** | |

Total keseluruhan: **36 hari-orang** dari 34 produktif → **2 hari melebihi kapasitas**. T-27 tidak bisa digeser (keputusan user S2: arsip wajib), jadi yang digeser adalah **T-25 (dokumentasi API)** ke minggu UAT — dokumentasi tetap dikirim akhir minggu 3 karena dibutuhkan client UAT, pengerjaan penuhnya di minggu 5.

## 3. Urutan pengerjaan (dependency graph)

```
Sprint 0 (checklist §7)
   │
   └─► T-01 scaffold
        ├─► T-02 config ──┬─► T-04 compose+nginx
        │                 └─► T-16 provider abstraction ──┬─► T-17 SMS adapter
        │                                                 └─► T-18 SMTP adapter
        ├─► T-03 logger/redaksi
        ├─► T-08 error envelope
        └─► T-05 migration runner
             └─► T-06 pg repo + seed
                  ├─► T-07 auth ──┬─► T-09 POST /v1/sms
                  │               │      ├─► T-10 POST /v1/email
                  │               │      ├─► T-11 idempotency
                  │               │      ├─► T-12 GET status
                  │               │      └─► T-19 worker loop ──► T-20 attempt/retry
                  │               │                              ├─► T-21 scheduler/DLQ
                  │               │                              └─► T-22 reaper+rekonsiliasi
                  │               ├─► T-23 rate limit
                  │               └─► T-24 CLI admin
                  ├─► T-13 /health,/ready
                  └─► T-14 test harness ──► T-15 CI
                                                  └─► T-26 smoke E2E  (butuh T-17,T-20,T-23)
T-25 dokumentasi (butuh T-12, T-17)
```

Urutan kritis (jalur terpanjang, 12 hari): **T-01 → T-05 → T-06 → T-07 → T-09 → T-19 → T-20 → T-26**. Keterlambatan di T-06 atau T-20 langsung menggeser demo.

Paralelisasi: P2 pegang T-01/T-02/T-03/T-04/T-05/T-14/T-15 (Sprint 1) lalu T-16–T-22; P1 pegang T-06/T-07/T-08/T-09/T-10/T-11/T-12/T-13 lalu T-23/T-24/T-25. T-06 dikerjakan P1 meski butuh T-05 dari P2 — jeda 1 hari diisi T-08.

## 4. Pembagian sprint

| | Sprint 1 (minggu 1–2) | Sprint 2 (minggu 3–4) |
|---|---|---|
| Task | T-01…T-15 (15 task) | T-16…T-27 (12 task) |
| Hari-orang | 18,5 / 20 kapasitas (P1 9,5 · P2 9) | 17,5 / 20 kapasitas (P1 7,5 · P2 10) |
| Beban P1 | T-06, T-07, T-08, T-09, T-10, T-11, T-12, T-13 = 9,5 | T-23, T-24, T-27, T-26 (parsial) = 7,5 |
| Beban P2 | T-01, T-02, T-03, T-04, T-05, T-14, T-15 = 9 | T-16, T-17, T-18, T-19, T-20, T-21, T-22, T-26 (parsial) = 10 |
| Demo | `curl` POST `/v1/sms` + `/v1/email` → 202; status `queued` di DB; item di `gw:q:otp`; 401/409/429 terlihat; `migrate` jalan di DB bersih; pipeline CI hijau | SMS nyata masuk HP uji; email nyata masuk mailbox uji; attempt gagal + retry terlihat; `dead_letter` + `dlq replay`; `worker-healthcheck` exit 1 saat worker dimatikan; smoke log bebas isi pesan |
| Gate | Gate 1: API spec + DDL tidak berubah; 40 test integrasi hijau | Gate 2: E2E nyata 2 kanal lulus; siap UAT |
| UAT (minggu 5) | Client integrasi mandiri; bug P0 fix ≤1 hari, P1 ≤3 hari; T-25 boleh digeser ke sini | |

## 5. Risiko jadwal

| # | Risiko | Dampak | Mitigasi |
|---|---|---|---|
| R1 | Paket npm tidak lengkap di mirror internal (`nodemailer`, `ioredis`, `zod`) | Blokir T-01/T-17/T-18, mundur 2–3 hari | Sprint 0 wajib `npm view` paket inti dari mirror sebelum sprint 1; kalau kosong, ajukan sync paket (lead time 2 hari) atau pakai `pg`+`http`+`net` native |
| R2 | Endpoint/kontrak provider SMS belum dikonfirmasi vendor | T-17 bengkak, retry mapping salah | Sprint 0: dapatkan contoh request/response + kode error tertulis; T-17 pakai 1 stub dulu, adapter diisi setelah kontrak ada |
| R3 | Grant DB dari tim DB existing lambat / menolak DDL | T-05, T-06 blokir total | Sprint 0 minta grant schema `gw` + opsi fallback: tim DB jalankan `04-ddl.md` manual, gateway DML-only |
| R4 | SMTP relay hanya terima IP tertentu / port 25 diblokir lokal | T-18 tidak bisa diuji | Sprint 0 uji kirim manual dari VM (`swaks`/`openssl s_client -starttls smtp`); kalau gagal, minta IP VM di-allowlist |
| R5 | Worker + Redis + app di 1 VM, RAM <8 GB | Worker OOM saat UAT | Sprint 0 catat RAM/disk; redis `maxmemory 256mb`; batasi concurrency=4; ukur di T-26 |
| R6 | Estimasi retry/transisi (T-20) melebar karena kasus tepi | Geser T-25 dan T-26 | T-20 ditutup dengan tabel transisi 9 kasus sebagai kontrak; kasus tepi di luar tabel → backlog, bukan perbaikan di sprint |
| R7 | Client UAT baru mulai integrasi di minggu 5 | UAT molor | Kirim `docs/api.md` (T-25) akhir minggu 3, bukan akhir sprint 2 |
| R8 | Pre-commit hook vault memblokir commit berisi kata terlarang | Commit gagal, waktu hilang | Semua config pakai env var; dokumentasi menulis "kredensial"/"API key"/"hash"; jalankan `git commit --dry-run` di T-01 |

## 6. Yang sengaja TIDAK dikerjakan di plan ini

| Item | Alasan |
|---|---|
| ~~Job purge harian + agregasi `audit_daily` (H-91)~~ **DIPINDAH KE SPRINT 2** | **Keputusan user (S2): arsip wajib.** Tabel `audit_daily` + job purge masuk T-27 |
| Multi-worker (>1 proses) + autoscale | 1 VM, 50 SMS/hari; `gw:proc:{wid}` + reaper sudah siap, tak perlu diuji sekarang |
| Failover multi-provider | Non-goal PRD; abstraksi `SmsProvider` sudah memungkinkan ditambah nanti |
| UI web admin / portal self-service | Non-goal; CLI T-24 cukup untuk 5–10 app internal |
| Webhook callback status ke client | Non-goal; client polling `GET /v1/messages/{request_id}` |
| Template engine & attachment email | Non-goal; body dikirim apa adanya |
| Swagger UI / OpenAPI generator | `docs/api.md` (T-25) cukup; UI butuh paket tambahan dari mirror yang belum tentu ada |
| Load test 10 rps berjam-jam | UAT hanya ~50 pesan/hari; cukup smoke T-26 + 1× uji 10 rps 1 menit di T-23 |
| Alerting (Prometheus/Grafana) | Non-goal; `gw healthcheck` + `worker-healthcheck` dipanggil cron host |
| Rotasi API key otomatis / expiry | `key create` + `key revoke` manual sudah menutup kebutuhan |

## 7. Checklist sebelum coding dimulai (Sprint 0)

Target: selesai **3–4 hari kerja** sebelum sprint 1. Pemilik: P2 (infra) + 1 orang tim DB. Tiap baris punya bukti, bukan "sudah dikerjakan".

### Database

- [ ] Instance PostgreSQL existing teridentifikasi: host, port, versi → `psql -c 'select version()'` ≥ 13 (kalau ≤12, pakai `crypto.randomUUID()` dari app, hapus DEFAULT).
- [ ] `CREATE DATABASE gwdb;` + `CREATE ROLE gw_app LOGIN` dengan kredensial kuat → diserahkan via kanal resmi (bukan chat/email plaintext).
- [ ] `CREATE SCHEMA gw AUTHORIZATION gw_app;` + `GRANT CONNECT ON DATABASE gwdb TO gw_app;` + `ALTER ROLE gw_app SET search_path = gw, public;`
- [ ] Keputusan DDL: `gw_app` boleh `CREATE` di schema `gw` (runner jalan sendiri) **atau** tim DB jalankan `04-ddl.md` manual lalu `REVOKE CREATE`. Tertulis di tiket.
- [ ] Koneksi dari VM uji: `psql "host=… dbname=gwdb user=gw_app" -c 'select current_schema()'` → `gw`.
- [ ] Backup/restore policy instance existing diketahui (apakah schema `gw` ikut ter-backup).

### Registry & image (air-gapped)

- [ ] Registry internal hidup dan VM bisa `docker login` + `docker pull`.
- [ ] Image tersedia & ter-pull: `node:20-bookworm-slim`, `nginx:1.24`, `redis:7`, `postgres` client tools (untuk `psql` di image tools).
- [ ] Paket npm inti resolve dari mirror: `fastify`, `@nestjs/*`, `pg`, `ioredis`, `zod`, `pino`, `nodemailer`, `vitest` → `npm view <pkg> version` sukses dari VM.
- [ ] Base image digest dicatat di `compose.yaml` (tag + digest, bukan `latest`).

### Kanal pengiriman

- [ ] Kontrak provider SMS: URL, method, field, header auth, contoh respons sukses, daftar kode error + arti retryable/permanen → `docs/provider-sms.md`.
- [ ] API key provider SMS diterima dan diuji 1× kirim manual dari VM (bukan dari laptop) → SMS masuk.
- [ ] Nomor uji milik tim (2 nomor, 1 untuk OTP 1 untuk bulk) tersedia.
- [ ] Uji SMTP manual dari VM: `swaks --to <mailbox-uji> --server 10.38.37.73:25` → email masuk; catat apakah STARTTLS didukung (menentukan `ignoreTLS`).
- [ ] IP VM terdaftar di allowlist relay; mailbox uji untuk verifikasi tersedia.
- [ ] Keputusan `From` address untuk email (harus alamat yang diizinkan relay).

### Konfigurasi & keamanan

- [ ] `GW_KEY_PEPPER` digenerate (`openssl rand -hex 32`) dan disimpan di manajemen rahasia tim / file env mode 600 di VM — **tidak** di repo. Dicatat siapa pemegang & prosedur rotasi (rotasi = semua key dibuat ulang).
- [ ] TLS internal: sertifikat untuk `gw.internal.telkomsel.co.id` diterbitkan CA internal, file + rantai tersedia, tanggal expired dicatat.
- [ ] DNS internal `gw.internal…` → IP VM.
- [ ] Jam VM sinkron NTP (penting: TTL idempotency & jadwal retry).
- [ ] Resource VM dicatat: CPU, RAM, disk (`free -h`, `df -h`); minimal 4 vCPU / 8 GB / 40 GB.

### Repo & pipeline

- [ ] Repo dibuat, branch protection `main`, 2 reviewer wajib.
- [ ] Jenkins/Drone lokal punya agent yang bisa `docker build` & push ke registry internal; credential registry tersimpan di Jenkins.
- [ ] `.gitignore` memuat `.env`, `*.pem`, `dist/`.
- [ ] Pre-commit hook vault diuji 1× commit kosong → lulus.
- [ ] `docs/` siap: `provider-sms.md`, `deploy.md`, `api.md` (kosong boleh, struktur ada).

### Kesepakatan tim

- [ ] Konvensi commit + format pesan, target test integrasi (daftar kasus wajib di §2, bukan angka coverage).
- [ ] Jam standup, jadwal review PR (maks 4 jam balasan), definisi "blocked" → eskalasi ≤1 hari.
- [ ] Gate approval: siapa yang tanda tangan Gate 1 & Gate 2.
- [ ] Rencana UAT: daftar app client, PIC, jadwal minggu 5, kanal bug.
