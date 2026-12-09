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
| T-01 | Scaffold project: monorepo `apps/api`, `apps/worker`, `packages/core`, tsconfig strict, eslint, vitest | — | S | Sprint 0 | 1,5 | `pnpm build` dan `pnpm test` lulus di mesin build (registry npm default, tanpa mirror internal); `tsc --noEmit` 0 error; ada 1 test placeholder lulus |
| T-02 | Config loader + skema zod fail-fast | US-12 | S | T-01 | 1 | Start dengan config valid → log `config loaded`; hapus 1 field wajib (mis. `GW_KEY_PEPPER`) → proses exit kode 1 dengan pesan menyebut nama field + file; ada unit test 6 kasus (3 valid, 3 invalid) |
| T-03 | Logger pino + redaksi field sensitif | US-13 | S | T-01 | 1 | Test: log objek berisi `message`, `recipient`, header `x-api-key` → output stdout hanya `***`/hash, tidak ada isi asli; grep output test = 0 kemunculan isi asli; `request_id` + `app_id` tetap tercetak |
| T-04 | Dockerfile multi-stage + `compose.yaml` (nginx/api/worker/redis) + konf. nginx TLS | — | M | T-01, T-02 | 2 | `docker compose up -d` di VM: 4 container `healthy`; `curl -k https://localhost/health` → 200; body 3 MB → 413 dari nginx; redis `config get maxmemory-policy` = `noeviction`, `appendonly` = `yes`; semua `image:` menunjuk image lokal hasil `docker load` + `pull_policy: never` (`docker compose config` grep) |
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
| T-15 | CI pipeline: lint → test → build image → `docker save` artefak `.tar.gz` (tanpa registry) | — | S | T-01, T-14 | 1,5 | Push ke branch → pipeline hijau; stage test gagal (commit sengaja rusak) → pipeline merah, tar tidak dibuat; image diberi tag `<YYYYMMDD>-<git-sha>`; pipeline <8 menit; artefak tar tersimpan sebagai Jenkins artifact + checksum SHA-256 |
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

## 2b. Detail implementasi per task

Bagian ini menjawab "harus ngapain" untuk tiap task: file yang disentuh, langkah bernomor,
signature, contoh kode, dan jebakan. Baca bersama tabel di §2 — §2 menjawab *apa*, §2b menjawab *bagaimana*.

Ringkasan: 27 task, 151 KB detail, 2.794 baris. Berguna dibaca per task saat mengerjakan, bukan sekaligus.

### T-01 — Scaffold project: monorepo `apps/api`, `apps/worker`, `packages/core`, tsconfig strict, eslint, vitest

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `pnpm-workspace.yaml` | daftar workspace `apps/*`, `packages/*` |
| `package.json` | root: scripts `build`/`test`/`typecheck`/`lint`, devDeps bersama |
| `.npmrc` | default registry (npmjs), `strict-peer-dependencies=false` |
| `.gitignore` | `node_modules`, `dist`, `.env`, `*.pem`, `logs/`, `config/gateway.env` |
| `tsconfig.base.json` | strict, target ES2022, module commonjs, path alias `@gw/core` |
| `packages/core/package.json` + `packages/core/tsconfig.json` | lib bersama (`main: dist/index.js`) |
| `packages/core/src/index.ts` | re-export modul core (kosong dulu: `export const VERSION = '1.0.0'`) |
| `packages/core/src/smoke.test.ts` | 1 test placeholder (DoD) |
| `apps/api/package.json` + `tsconfig.json` | NestJS 10 + `@nestjs/platform-fastify` |
| `apps/api/src/main.ts` | bootstrap `NestFactory.create(AppModule, new FastifyAdapter())` |
| `apps/api/src/app.module.ts` | `@Module({ controllers: [], providers: [] })` |
| `apps/worker/package.json` + `tsconfig.json` | proses worker (tanpa Nest) |
| `apps/worker/src/worker.ts` | loop placeholder + handler sinyal |
| `vitest.config.ts` | alias `@gw/core` → `packages/core/src`, `environment: 'node'` |
| `eslint.config.mjs` | flat config typescript-eslint, `no-floating-promises` on |

**Langkah**

1. `mkdir -p gw && cd gw && git init -b main` lalu buat struktur: `mkdir -p apps/api/src apps/worker/src packages/core/src`.
2. Tulis `pnpm-workspace.yaml`:
   ```yaml
   packages:
     - 'apps/*'
     - 'packages/*'
   ```
3. Tulis `.npmrc`:
   ```
   strict-peer-dependencies=false
   engine-strict=true
   ```
   Registry **tidak** diset → pakai default npmjs. Tidak ada mirror internal yang bisa dipakai;
   `node_modules` di-cache ke build context saat `docker build` hanya lewat `pnpm-lock.yaml`.
   Verifikasi: `npm view fastify version` keluar nomor versi (dari mesin build yang berinternet/proxy).
4. Tulis root `package.json` (lihat blok Signature) dan jalankan `npm i -g pnpm@8.15.4` (jangan `corepack enable` — di mesin build bisa, tapi versi tidak terkunci ke `packageManager`).
5. Tulis `tsconfig.base.json`, lalu `packages/core/tsconfig.json` extends base dengan `outDir: "dist"`, `rootDir: "src"`, `composite: true`.
6. Tulis `packages/core/package.json`: `"name": "@gw/core"`, `"main": "dist/index.js"`, `"types": "dist/index.d.ts"`, script `build: tsc -p .`.
7. Tulis `apps/api` + `apps/worker` `package.json` dengan dependency `"@gw/core": "workspace:*"`; `apps/api` butuh `@nestjs/common @nestjs/core @nestjs/platform-fastify fastify reflect-metadata rxjs`.
8. Tulis `apps/api/tsconfig.json` (extends base, `experimentalDecorators`, `emitDecoratorMetadata`, `outDir: dist`, `rootDir: src`) dan `apps/worker/tsconfig.json` (tanpa decorator).
9. Tulis `vitest.config.ts`:
   ```ts
   import { defineConfig } from 'vitest/config';
   export default defineConfig({
     resolve: { alias: { '@gw/core': new URL('./packages/core/src/index.ts', import.meta.url).pathname } },
     test: { environment: 'node', include: ['packages/**/*.test.ts', 'apps/**/*.test.ts'] },
   });
   ```
10. `pnpm install --frozen-lockfile` (pertama kali tanpa `--frozen-lockfile`, lalu commit `pnpm-lock.yaml`).
11. Jalankan gate: `pnpm typecheck && pnpm test && pnpm build`.
12. Commit: `git commit --dry-run` dulu (hook vault menolak kata terlarang), lalu `git add -A && git commit -m "chore: scaffold monorepo"`.

**Signature / kontrak**

`tsconfig.base.json` — nilai yang wajib ada (jangan dilemahkan):
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "moduleResolution": "node",
    "lib": ["ES2022"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "exactOptionalPropertyTypes": false,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "declaration": true,
    "sourceMap": true,
    "baseUrl": ".",
    "paths": { "@gw/core": ["packages/core/src/index.ts"], "@gw/core/*": ["packages/core/src/*"] }
  }
}
```

Root `package.json` scripts:
```json
{
  "name": "gw",
  "private": true,
  "packageManager": "pnpm@8.15.4",
  "engines": { "node": ">=20 <21" },
  "scripts": {
    "build": "pnpm --filter @gw/core build && pnpm --filter @gw/api build && pnpm --filter @gw/worker build",
    "typecheck": "pnpm -r exec tsc -p . --noEmit",
    "test": "vitest run",
    "lint": "eslint .",
    "dev:api": "pnpm --filter @gw/api start:dev"
  },
  "devDependencies": {
    "typescript": "5.4.5", "vitest": "1.6.0", "eslint": "8.57.0",
    "@typescript-eslint/parser": "7.10.0", "@typescript-eslint/eslint-plugin": "7.10.0",
    "@types/node": "20.12.12"
  }
}
```

`apps/api/src/main.ts`:
```ts
import 'reflect-metadata';
import { NestFactory } from '@nestjs/core';
import { FastifyAdapter, NestFastifyApplication } from '@nestjs/platform-fastify';
import { AppModule } from './app.module';

async function bootstrap(): Promise<void> {
  const app = await NestFactory.create<NestFastifyApplication>(
    AppModule, new FastifyAdapter({ bodyLimit: 2 * 1024 * 1024, logger: false }), { bufferLogs: true },
  );
  app.enableShutdownHooks();
  await app.listen(3000, '0.0.0.0');
}
void bootstrap();
```

**Contoh**

```bash
$ pnpm typecheck
Scope: all 3 workspace projects
apps/api typecheck$ tsc -p . --noEmit
apps/worker typecheck$ tsc -p . --noEmit
packages/core typecheck$ tsc -p . --noEmit
# 0 error

$ pnpm test
 ✓ packages/core/src/smoke.test.ts (1 test) 3ms
 Test Files  1 passed (1)
      Tests  1 passed (1)

$ pnpm build && ls packages/core/dist/index.js apps/api/dist/main.js
packages/core/dist/index.js
apps/api/dist/main.js
```

**Jebakan**

- `module: "commonjs"` + `moduleResolution: "node"` dipilih sengaja. Kalau diganti `NodeNext`, semua import relatif wajib berekstensi `.js` dan build gagal berantai — jangan diubah tanpa alasan kuat.
- Tanpa `@nestjs/platform-fastify` terpasang, `NestFactory.create` jatuh ke Express diam-diam (log tetap normal, `express` di dependency tree = tanda salah).
- Urutan build penting: `@gw/core` **harus** build lebih dulu. Path alias hanya untuk typecheck/dev; runtime me-resolve `@gw/core` ke `packages/core/dist/index.js` lewat symlink workspace → kalau core belum build, error `Cannot find module '@gw/core'` saat start.

---

### T-02 — Config loader + skema zod fail-fast

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/src/config/schema.ts` | skema zod + tipe `AppConfig` |
| `packages/core/src/config/loader.ts` | baca YAML, overlay env, validasi, `ConfigError` |
| `packages/core/src/config/index.ts` | re-export |
| `packages/core/src/config/loader.test.ts` | 6 kasus (3 valid, 3 invalid) |
| `apps/api/src/main.ts` | panggil `loadConfig` sebelum `NestFactory.create` |
| `config/gateway.yaml` | config non-sensitif contoh (semua field §7 arch) |
| `config/gateway.env.example` | daftar env sensitif (tanpa nilai) |

**Langkah**

1. Tambah dependency `yaml` di `packages/core` (`pnpm --filter @gw/core add yaml@2.4.2`). Kalau paket ini bermasalah (lock/peer): ganti pembacaan ke `JSON.parse(readFileSync('config/gateway.json'))` — struktur objek identik, tidak ada perubahan skema.
2. Tulis `schema.ts` — satu skema zod untuk seluruh config, semua angka lewat `z.coerce.number().int()`, string `z.string().min(1)`, enum untuk `priority`-lane dan `providers.email.relay.auth`.
3. Tulis `loader.ts`: `loadConfig({ env, yamlPath })` → baca file, `YAML.parse`, lalu overlay env eksplisit (tabel `ENV_MAP` di bawah), lalu `schema.safeParse`.
4. Gagal → lempar `ConfigError` berisi daftar `"<field>: <pesan> (sumber: <file|env NAME>)"`; pemanggil (`main.ts`) menangkap, cetak ke stderr, `process.exit(1)`. Jangan cetak nilai field.
5. Log sukses `config loaded` (satu baris) berisi **hanya** daftar nama field + versi config, tanpa nilai.
6. Tulis `config/gateway.yaml` lengkap sesuai tabel §7 `03-arch.md`.
7. Tulis `config/gateway.env.example`:
   ```
   PG_DSN=postgres://gw_app@10.10.5.20:5432/gwdb
   GW_KEY_PEPPER=<32 byte hex>
   SMS_API_KEY=<dari vendor>
   PGPASSFILE=/app/config/pgpass
   ```
8. Tulis 6 test: valid (yaml lengkap; yaml + env menimpa; `redis.db` string `"0"` ter-coerce jadi number), invalid (`GW_KEY_PEPPER` hilang; `server.port` = `"abc"`; `retry.delaysSec` = `[30]` panjang salah).
9. Jalankan `pnpm --filter @gw/core test`; lalu uji manual fail-fast (lihat Contoh).

**Signature / kontrak**

```ts
// packages/core/src/config/schema.ts
export const configSchema = z.object({
  server: z.object({ port: z.coerce.number().int().min(1).max(65535), trustProxy: z.coerce.boolean() }),
  db: z.object({
    host: z.string().min(1), port: z.coerce.number().int(), name: z.string().min(1),
    schema: z.string().min(1).default('gw'), dsn: z.string().min(1), poolMax: z.coerce.number().int().min(1).max(50),
  }),
  redis: z.object({ host: z.string().min(1), port: z.coerce.number().int(), db: z.coerce.number().int().min(0) }),
  apiKey: z.object({ pepper: z.string().min(32), headerName: z.string().default('X-Api-Key') }),
  rateLimit: z.object({ rps: z.coerce.number().int(), burst: z.coerce.number().int() }),
  retry: z.object({ attempts: z.literal(3), delaysSec: z.array(z.coerce.number().int()).length(3) }),
  provider: z.object({ timeoutMs: z.coerce.number().int().min(1000) }),
  providers: z.object({
    sms: z.object({ active: z.string().min(1) }).catchall(z.object({
      endpoint: z.string().url(), apiKey: z.string().min(1),
    })),
    email: z.object({ active: z.string().min(1) }).catchall(z.object({
      host: z.string().min(1), port: z.coerce.number().int(),
      auth: z.enum(['none']), starttls: z.coerce.boolean(), from: z.string().email(),
    })),
  }),
  limits: z.object({ smsMaxChars: z.coerce.number().int(), emailMaxBytes: z.coerce.number().int() }),
  retention: z.object({ auditDays: z.coerce.number().int(), purgeBatch: z.coerce.number().int(), purgeHour: z.coerce.number().int().min(0).max(23) }),
  log: z.object({ level: z.enum(['debug','info','warn','error']), redact: z.array(z.string()) }),
});
export type AppConfig = z.infer<typeof configSchema>;

// packages/core/src/config/loader.ts
export class ConfigError extends Error {
  constructor(readonly problems: string[]) { super('config invalid'); this.name = 'ConfigError'; }
}
export function loadConfig(opts: { env?: NodeJS.ProcessEnv; yamlPath: string }): AppConfig;
```

Tabel env (eksplisit, bukan konvensi otomatis):

| env | target field | sumber pesan error |
|---|---|---|
| `PG_DSN` | `db.dsn` | env `PG_DSN` |
| `GW_KEY_PEPPER` | `apiKey.pepper` | env `GW_KEY_PEPPER` |
| `SMS_API_KEY` | `providers.sms[active].apiKey` | env `SMS_API_KEY` |
| `LOG_LEVEL` | `log.level` | env `LOG_LEVEL` |

Implementasi: env di-overlay sebagai objek **sebelum** parse; untuk membedakan sumber error, loader mencatat `Set<string>` path yang berasal dari env dan memakainya saat memformat pesan.

**Contoh**

```bash
$ node apps/api/dist/main.js            # config/gateway.yaml lengkap + GW_KEY_PEPPER diset
{"level":30,"msg":"config loaded","fields":["server","db","redis","apiKey"],"version":"1.0.0"}

$ env -u GW_KEY_PEPPER node apps/api/dist/main.js
config invalid:
  - apiKey.pepper: Required (sumber: env GW_KEY_PEPPER)
exit=1

$ server.port: "abc" di gateway.yaml
config invalid:
  - server.port: Expected number, received nan (sumber: config/gateway.yaml)
exit=1
```

**Jebakan**

- `z.coerce.boolean()` memakai `Boolean("false") === true`. Untuk switch seperti `starttls`, `trustProxy`, dan `email.relay.starttls`, pakai `z.enum(['true','false']).transform(v => v === 'true')` — kalau tidak, `starttls: false` di YAML bisa jadi `true` saat lewat env.
- `providers.sms` memakai `active` sebagai nama key provider; validasi silang wajib setelah parse: `providers.sms[active]` harus ada, kalau tidak lempar `ConfigError(['providers.sms.active: no such provider "x" (sumber: config/gateway.yaml)'])`. zod sendiri tidak bisa mengecek ini.
- Jangan pernah `console.log(config)`. `ConfigError` harus membawa **nama field**, bukan nilai — DoD minta nama field + file, dan log berisi nilai pepper = insiden.

---

### T-03 — Logger pino + redaksi field sensitif

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/src/logger.ts` | `createLogger(cfg)`, `redactPaths`, `hashRecipient` |
| `packages/core/src/logger.test.ts` | test redaksi (DoD) |
| `apps/api/src/common/nest-pino.logger.ts` | adapter `LoggerService` Nest → pino |
| `apps/api/src/main.ts` | `bufferLogs: true` + `app.useLogger(...)` |
| `apps/worker/src/worker.ts` | pakai logger yang sama |

**Langkah**

1. `pnpm --filter @gw/core add pino@9.1.0` dan `pnpm --filter @gw/api add nestjs-pino@4.1.0`. Kalau `nestjs-pino` bentrok versi: pakai adapter manual `nest-pino.logger.ts` (sudah ditulis di langkah 4) — tidak ada dependency tambahan.
2. Tulis `redactPaths` sebagai konstanta di `logger.ts` (dipakai test dan config):
   ```ts
   export const REDACT_PATHS = [
     'body', 'body_html', 'bodyHtml', 'message', 'subject', 'recipient', 'to',
     'req.headers["x-api-key"]', 'req.headers["X-Api-Key"]',
     'headers["x-api-key"]', 'headers["X-Api-Key"]', 'apiKey', 'api_key',
     '*.body', '*.body_html', '*.recipient', '*.to', 'payload.message',
   ] as const;
   ```
3. `createLogger(cfg)` = `pino({ level: cfg.log.level, redact: { paths: [...REDACT_PATHS, ...cfg.log.redact], censor: '***', remove: false }, formatters: { level: (label) => ({ level: label }) }, timestamp: pino.stdTimeFunctions.isoTime }, pino.destination({ dest: 1, sync: false }))`.
4. Tulis adapter Nest (`LoggerService`): `log/error/warn/debug/verbose` → pino dengan objek konteks (`{ ctx }`), `error` meneruskan `trace` ke field `stack` (bukan `err.stack` mentah yang bisa memuat body).
5. Di `main.ts`: `NestFactory.create(AppModule, new FastifyAdapter({ logger: false, bodyLimit: 2 * 1024 * 1024 }), { bufferLogs: true })`, lalu `app.useLogger(new NestPinoLogger(logger))`, `app.flushLogs()`. **Wajib** `logger: false` di FastifyAdapter.
6. Tambah helper `hashRecipient(value: string): string` = `sha256(value).slice(0, 12)` untuk kasus butuh korelasi tanpa menyimpan nilai asli (dipakai `message_attempts` log).
7. Tulis test: tangkap stdout dengan `pino.destination({ dest: <file tmp> })`, log `{ message: 'OTP 482913', recipient: '+6281234567890', body: 'rahasia-isi', req: { headers: { 'x-api-key': 'gw_abc_def' } }, request_id: 'r1', app_id: 'app-otp' }`, lalu assert isi file: tidak memuat `482913`, `+6281234567890`, `gw_abc_def`; memuat `app-otp`, `r1`, dan `***`.
8. `grep -c` di test = 0 untuk tiap nilai asli (DoD).
9. Jalankan `pnpm test` dan cek output api: `docker compose logs api | head -5` tetap JSON satu baris per event.

**Signature / kontrak**

```ts
// packages/core/src/logger.ts
import type { Logger as PinoLogger } from 'pino';
export type Logger = PinoLogger;
export const REDACT_PATHS: readonly string[];
export function createLogger(cfg: Pick<AppConfig, 'log'>): Logger;
export function hashRecipient(value: string): string;   // sha256 hex, 12 char pertama
```

```ts
// apps/api/src/common/nest-pino.logger.ts
import type { LoggerService } from '@nestjs/common';
export class NestPinoLogger implements LoggerService {
  constructor(private readonly log: Logger) {}
  log(message: unknown, ctx?: string): void;      // this.log.info({ ctx }, message)
  error(message: unknown, trace?: string, ctx?: string): void;
  warn(message: unknown, ctx?: string): void;
  debug(message: unknown, ctx?: string): void;
  verbose(message: unknown, ctx?: string): void;
}
```

Field log kanonik (satu baris per event, sesuai §9 arch):
```ts
logger.info({ request_id, app_id, channel, status, attempts, duration_ms, error_code }, 'sms accepted');
```

**Contoh**

```ts
// packages/core/src/logger.test.ts (potongan inti)
const dest = pino.destination({ dest: tmpFile, sync: true });
const log = pino({ redact: { paths: [...REDACT_PATHS], censor: '***' } }, dest);
log.info(
  { message: 'OTP 482913', recipient: '+6281234567890', body: 'isi-asli',
    req: { headers: { 'x-api-key': 'gw_abc_def' } }, request_id: 'r1', app_id: 'app-otp' },
  'sms accepted',
);
const out = readFileSync(tmpFile, 'utf8');
expect(out).not.toContain('482913');
expect(out).toContain('"app_id":"app-otp"');
expect(out).toContain('"request_id":"r1"');
```

```bash
$ node -e "require('./packages/core/dist/logger.js')" && tail -1 logs/api.log | jq -c .
{"level":"info","time":"2026-12-09T03:11:20.114Z","request_id":"r1","app_id":"app-otp","recipient":"***","body":"***","msg":"sms accepted"}
```

**Jebakan**

- Redaksi pino hanya menyentuh objek yang di-log. Kalau Nest/Fastify punya logger sendiri (`new FastifyAdapter({ logger: true })` atau `NestFactory.create` tanpa `logger:false`), request log Fastify mencetak header `x-api-key` **tanpa** redaksi. Dua logger hidup = kebocoran. Matikan yang lain.
- Path `req.headers["x-api-key"]` butuh tanda kutip bracket; `req.headers.x-api-key` salah dan pino akan mengabaikannya tanpa error.
- Redaksi hanya jalan untuk path persis. String hasil `JSON.stringify(body)` di dalam `msg` tidak tersentuh — jangan pernah meng-`stringify` body ke dalam message log; log objek, bukan string.

---

### T-04 — Dockerfile multi-stage + `compose.yaml` (nginx/api/worker/redis) + konf. nginx TLS

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `Dockerfile` | 3 stage: deps → build → runtime, user non-root |
| `.dockerignore` | `node_modules`, `dist`, `.git`, `logs`, `config/gateway.env` |
| `compose.yaml` | 4 service, healthcheck, limit resource, network `gw-net` |
| `nginx/conf.d/gw.conf` | TLS 443, `client_max_body_size 2m`, proxy ke `api:3000` |
| `nginx/certs/README.md` | tempat menaruh sertifikat CA internal + rantai |
| `config/gateway.yaml` | dipakai `api` & `worker` (mount read-only) |

**Langkah**

1. Tulis `Dockerfile` (lihat Signature). Base image `node:20-bookworm-slim` (build di mesin berinternet); tag rilis dipasang saat `docker build`, bukan di file.
2. `docker build -f Dockerfile -t gw/app:dev .` di mesin build; ukur `docker images` (target < 350 MB).
3. Salin `nginx/conf.d/gw.conf` (Signature). Sertifikat: `cp gw.crt gw.key nginx/certs/` (dari CA internal; `gw.key` mode 600).
4. Tulis `compose.yaml` (Signature). Pastikan: `redis` **tanpa** `ports:`, `api` **tanpa** `ports:` (hanya `expose`), nginx satu-satunya yang publish 443/80.
5. Salin env file di VM: `install -m 600 config/gateway.env /home/gw/config/gateway.env` (di luar repo).
6. Di VM: `cd /home/gw && docker load -i images/gw-images-<tag>.tar.gz && docker compose config >/dev/null && TAG=<tag> docker compose up -d`. **Tanpa `docker compose pull`** — image datang dari tar, `pull_policy: never`.
7. Tunggu sehat: `docker compose ps` → 4 container `(healthy)`.
8. Verifikasi: `curl -k https://localhost/health` → 200; body 3 MB → 413 (Contoh); `docker compose exec redis redis-cli config get maxmemory-policy` → `noeviction`; `config get appendonly` → `yes`.
9. Verifikasi tanpa registry: `docker compose config | grep -c 'pull_policy: never'` → 4, dan `docker images --format '{{.Repository}}:{{.Tag}}' | grep -E '^(gw/app|redis|nginx):'` menampilkan ketiga image hasil load.
10. Uji restart: `docker compose restart api` lalu `curl -k https://localhost/ready`.
11. Simulasi VM bersih: `docker rmi gw/app:$TAG` lalu `TAG=$TAG docker compose up -d` → gagal cepat dengan `image not found` (bukan hang menunggu pull). Ini yang membuktikan `pull_policy: never` bekerja.

**Signature / kontrak**

`Dockerfile`:
```dockerfile
# syntax=docker/dockerfile:1
FROM node:20-bookworm-slim AS deps
WORKDIR /app
RUN npm i -g pnpm@8.15.4
COPY pnpm-workspace.yaml package.json pnpm-lock.yaml .npmrc ./
COPY packages/core/package.json packages/core/
COPY apps/api/package.json apps/api/
COPY apps/worker/package.json apps/worker/
RUN pnpm install --frozen-lockfile

FROM deps AS build
COPY tsconfig.base.json vitest.config.ts ./
COPY packages ./packages
COPY apps ./apps
RUN pnpm build && pnpm prune --prod

FROM node:20-bookworm-slim AS runtime
ENV NODE_ENV=production NODE_OPTIONS=--enable-source-maps
WORKDIR /app
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/packages/core/dist ./packages/core/dist
COPY --from=build --chown=node:node /app/packages/core/package.json ./packages/core/
COPY --from=build --chown=node:node /app/apps/api/dist ./apps/api/dist
COPY --from=build --chown=node:node /app/apps/api/package.json ./apps/api/
COPY --from=build --chown=node:node /app/apps/worker/dist ./apps/worker/dist
COPY --from=build --chown=node:node /app/apps/worker/package.json ./apps/worker/
USER node
CMD ["node", "apps/api/dist/main.js"]
```

`compose.yaml` (struktur lengkap; image tag dari `${TAG}`):
```yaml
name: gw
services:
  redis:
    image: redis:7-alpine
    pull_policy: never
    command: ["redis-server","--appendonly","yes","--appendfsync","everysec",
              "--maxmemory","256mb","--maxmemory-policy","noeviction","--save",""]
    volumes: ["redis-data:/data"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    restart: unless-stopped
    networks: [gw-net]
    deploy: { resources: { limits: { cpus: "0.5", memory: 256M } } }

  api:
    image: gw/app:${TAG:-dev}
    pull_policy: never
    command: ["node","apps/api/dist/main.js"]
    expose: ["3000"]
    volumes:
      - ./config:/app/config:ro
      - ./logs:/app/logs
    env_file: [./config/gateway.env]
    depends_on:
      redis: { condition: service_healthy }
    healthcheck:
      test: ["CMD", "node", "apps/api/dist/cli.js", "healthcheck"]
      interval: 15s
      timeout: 5s
      retries: 4
      start_period: 20s
    restart: unless-stopped
    networks: [gw-net]
    deploy: { resources: { limits: { cpus: "0.5", memory: 512M } } }

  worker:
    image: gw/app:${TAG:-dev}
    pull_policy: never
    command: ["node","apps/worker/dist/worker.js"]
    volumes:
      - ./config:/app/config:ro
      - ./logs:/app/logs
    env_file: [./config/gateway.env]
    depends_on:
      redis: { condition: service_healthy }
    healthcheck:
      test: ["CMD", "node", "apps/api/dist/cli.js", "worker-healthcheck"]
      interval: 30s
      timeout: 5s
      retries: 3
    restart: unless-stopped
    networks: [gw-net]
    deploy: { resources: { limits: { cpus: "0.5", memory: 512M } } }

  nginx:
    image: nginx:1.24
    pull_policy: never
    ports: ["80:80", "443:443"]
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/certs:/etc/nginx/certs:ro
      - ./logs/nginx:/var/log/nginx
    depends_on: [api]
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost/healthz || exit 1"]
      interval: 15s
      timeout: 3s
      retries: 3
    restart: unless-stopped
    networks: [gw-net]

networks:
  gw-net: { driver: bridge }
volumes:
  redis-data: {}
```

`nginx/conf.d/gw.conf`:
```nginx
upstream gw_api { server api:3000; keepalive 16; }

server {
  listen 80;
  server_name gw.internal.telkomsel.co.id;
  location /healthz { return 200 "ok\n"; add_header Content-Type text/plain; }
  location / { return 301 https://$host$request_uri; }
}

server {
  listen 443 ssl;
  http2 on;
  server_name gw.internal.telkomsel.co.id;

  ssl_certificate     /etc/nginx/certs/gw.crt;
  ssl_certificate_key /etc/nginx/certs/gw.key;
  ssl_protocols       TLSv1.2 TLSv1.3;

  client_max_body_size 2m;
  client_body_timeout  15s;

  location /healthz { return 200 "ok\n"; add_header Content-Type text/plain; }

  location / {
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_connect_timeout 3s;
    proxy_read_timeout    15s;
    proxy_pass http://gw_api;
  }
}
```

**Contoh**

```bash
$ docker compose ps --format 'table {{.Service}}\t{{.Status}}'
SERVICE   STATUS
api       Up 40 seconds (healthy)
nginx     Up 39 seconds (healthy)
redis     Up 41 seconds (healthy)
worker    Up 38 seconds (healthy)

$ curl -sk -o /dev/null -w '%{http_code}\n' https://localhost/health
200

$ head -c 3145728 /dev/zero | tr '\0' 'a' > /tmp/big.json
$ curl -sk -o /dev/null -w '%{http_code}\n' -X POST https://localhost/v1/sms \
    -H 'Content-Type: application/json' -H 'X-Api-Key: dummy' --data-binary @/tmp/big.json
413

$ docker compose exec redis redis-cli config get maxmemory-policy
maxmemory-policy
noeviction

$ docker images --format '{{.Repository}}:{{.Tag}} {{.Size}}' | grep -E '^(gw/app|redis|nginx):'
gw/app:20261209-7c1f9ab3d20e                                          212MB
redis:7-alpine                                                        41.4MB
nginx:1.24                                                            192MB

$ docker compose config | grep -c 'pull_policy: never'
4
```

**Alur rilis (mesin build → VM, tanpa registry)**

```bash
# mesin build (ada internet / proxy)
TAG=$(date +%Y%m%d)-$(git rev-parse --short=12 HEAD)
docker build -t gw/app:$TAG .
docker save gw/app:$TAG redis:7-alpine nginx:1.24 | gzip -1 > gw-images-$TAG.tar.gz
sha256sum gw-images-$TAG.tar.gz > gw-images-$TAG.tar.gz.sha256
scp gw-images-$TAG.tar.gz gw-images-$TAG.tar.gz.sha256 deploy@<vm>:/home/gw/images/

# VM produksi
cd /home/gw
sha256sum -c images/gw-images-$TAG.tar.gz.sha256
docker load -i images/gw-images-$TAG.tar.gz
TAG=$TAG docker compose up -d --remove-orphans
```

**Jebakan**

- `node:20-bookworm-slim` tidak punya `curl`/`wget`. Healthcheck `api`/`worker` **wajib** lewat `node .../cli.js` (yang sudah ada di image), kalau tidak container selamanya `unhealthy` dan `depends_on: service_healthy` menggantung `nginx`.
- `corepack enable` mengunduh pnpm dari internet saat build; boleh di mesin build berinternet, tapi versinya jadi tidak deterministik. Pakai `npm i -g pnpm@<versi>` (sudah di Dockerfile).
- Build **hanya** bisa di mesin yang punya internet/proxy. VM produksi tidak bisa `docker build` (tidak ada registry, tidak ada akses paket). Kalau mendesak di VM: butuh mirror npm atau build context lengkap dengan `node_modules` — jangan andalkan itu.
- `docker save` **tidak** menyimpan nama image bila tag berbeda saat load: `docker load` memulihkan repo:tag persis seperti saat save. Simpan tar dengan tag yang sama seperti yang dipakai `compose.yaml`, kalau tidak compose gagal `image not found`.
- `pull_policy: never` wajib eksplisit. Default compose adalah `missing` (= pull bila tidak ada) → di VM tanpa internet `up -d` menggantung sampai timeout jaringan, bukan gagal cepat.
- Tar ikut membengkak kalau `docker save` dipanggil dengan semua image lokal. Sebutkan image satu per satu, jangan `docker save -o all.tar $(docker images -q)`.
- nginx akan crash-loop bila `nginx/certs/gw.crt|gw.key` belum ada; taruh placeholder dulu (`openssl req -x509 -newkey rsa:2048 -nodes -days 1 ...`) supaya `up -d` bisa diverifikasi, lalu ganti sertifikat CA internal. Jangan set `client_max_body_size` > 2m — email 1 MB + JSON escaping bisa melewati batas aplikasi tanpa ditolak nginx.

---

### T-05 — Migration runner CLI (`migrate`) + apply `00_bootstrap.sql` s.d. `04_*.sql`

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/migrations/00_bootstrap.sql` | `schema_migrations` (dari `04-ddl.md` §2) |
| `packages/core/migrations/01_api_keys.sql` | tabel `api_keys` + 2 unique index |
| `packages/core/migrations/02_messages.sql` | tabel `messages` + 5 index |
| `packages/core/migrations/03_message_attempts.sql` | tabel + index |
| `packages/core/migrations/04_audit_events.sql` | tabel + 3 index |
| `packages/core/src/db/migrate.ts` | `runMigrations()` |
| `packages/core/src/db/migrate.test.ts` | test idempoten + SQL rusak |
| `apps/api/src/cli.ts` | dispatcher `migrate` (dan `healthcheck` untuk T-04) |
| `Dockerfile` | COPY `packages/core/migrations` ke runtime |

**Langkah**

1. Salin DDL dari `04-ddl.md` §2 apa adanya ke 5 file di `packages/core/migrations/`, nama file **bernomor 2 digit** (`00_`, `01_`, …). Jangan ubah isi SQL.
2. Hapus `BEGIN`/`COMMIT` dari file migration (runner yang membungkus transaksi).
3. Tulis `migrate.ts`: ambil `pg.Client` (bukan pool, migration = koneksi tunggal), `pg_advisory_lock(hashtext('gw_migrate'))` supaya 2 runner tidak balapan.
4. `CREATE TABLE IF NOT EXISTS schema_migrations (version text PRIMARY KEY, applied_at timestamptz NOT NULL DEFAULT now())` dijalankan runner sebelum loop (idempoten, isi sama dengan `00_bootstrap.sql`).
5. Baca direktori, filter `.sql`, `sort()` (bertambah), `SELECT version FROM schema_migrations` → set.
6. Untuk tiap file belum tercatat: `BEGIN` → `client.query(sql)` → `INSERT INTO schema_migrations(version) VALUES ($1)` → `COMMIT`; error → `ROLLBACK`, lempar `MigrationError` berisi nama file, exit ≠ 0, tidak ada baris tercatat.
7. `SET search_path = gw, public` di awal sesi (DDL memakai nama tanpa schema).
8. Tulis `apps/api/src/cli.ts`: `switch (process.argv[2])` → `migrate` panggil `runMigrations({ dsn: cfg.db.dsn, dir: <...>/migrations })`, cetak `migrate: N applied, M skipped`, `process.exitCode` 0/1.
9. Path migrations di runtime image: `path.join(process.cwd(), 'packages/core/migrations')` → tambahkan COPY di Dockerfile stage runtime (`COPY --from=build /app/packages/core/migrations ./packages/core/migrations`).
10. Jalankan `docker compose run --rm api node apps/api/dist/cli.js migrate`; ulangi; lalu uji SQL rusak (Contoh).

**Signature / kontrak**

```ts
// packages/core/src/db/migrate.ts
export interface MigrationResult { applied: string[]; skipped: string[]; }
export class MigrationError extends Error {
  constructor(readonly file: string, readonly cause: unknown) { super(`migration failed: ${file}`); this.name = 'MigrationError'; }
}
export async function runMigrations(opts: {
  dsn: string; dir: string; log?: { info(o: object, m?: string): void };
}): Promise<MigrationResult>;
```

Isi file migration = DDL `04-ddl.md` §2 persis. Contoh `01_api_keys.sql` (potongan wajib, sisanya sama):
```sql
CREATE TABLE api_keys (
  id            bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  app_id        text        NOT NULL,
  name          text        NOT NULL,
  key_hash      char(64)    NOT NULL,
  pic_name      text        NOT NULL,
  pic_unit      text        NOT NULL,
  is_active     boolean     NOT NULL DEFAULT true,
  created_at    timestamptz NOT NULL DEFAULT now(),
  revoked_at    timestamptz NULL,
  last_used_at  timestamptz NULL,
  CONSTRAINT api_keys_app_id_fmt   CHECK (app_id ~ '^[a-z0-9][a-z0-9._-]{1,62}$'),
  CONSTRAINT api_keys_key_hash_fmt CHECK (key_hash ~ '^[0-9a-f]{64}$'),
  CONSTRAINT api_keys_name_len     CHECK (char_length(name) BETWEEN 1 AND 120),
  CONSTRAINT api_keys_revoked_ck   CHECK ((is_active AND revoked_at IS NULL) OR (NOT is_active))
);
CREATE UNIQUE INDEX api_keys_app_id_active_uq ON api_keys (app_id) WHERE is_active;
CREATE UNIQUE INDEX api_keys_key_hash_uq      ON api_keys (key_hash);
```

**Contoh**

```bash
$ docker compose run --rm -e PG_DSN="$PG_DSN" api node apps/api/dist/cli.js migrate
migrate: 5 applied, 0 skipped

$ docker compose run --rm -e PG_DSN="$PG_DSN" api node apps/api/dist/cli.js migrate
migrate: 0 applied, 5 skipped

$ psql "$PG_DSN" -c '\dt gw.*'
            List of relations
 Schema |       Name        | Type  | Owner
--------+-------------------+-------+--------
 gw     | api_keys          | table | gw_app
 gw     | audit_events      | table | gw_app
 gw     | message_attempts  | table | gw_app
 gw     | messages          | table | gw_app
 gw     | schema_migrations | table | gw_app
(5 rows)

$ psql "$PG_DSN" -c 'select version from gw.schema_migrations order by 1'
        version
------------------------
 00_bootstrap
 01_api_keys
 02_messages
 03_message_attempts
 04_audit_events
(5 rows)
```

**Jebakan**

- DoD menyebut "6 tabel"; DDL `04-ddl.md` §2 hanya membuat **5** tabel di schema `gw` (api_keys, messages, message_attempts, audit_events, schema_migrations). Verifikasi dengan query di Contoh, jangan kejar angka 6 — `audit_daily` baru dibuat di T-27.
- `05_touch_updated_at.sql` **tidak** masuk task ini (trigger `updated_at` ditambahkan di T-06 sebagai migration ke-6). Kalau dimasukkan sekarang, jumlah baris `schema_migrations` jadi 6 dan DoD T-05 gagal.
- Nama file harus zero-padded (`02_`, bukan `2_`) karena urutan dieksekusi dari `sort()` leksikografis; `10_` akan jalan sebelum `2_` kalau tidak.
- DDL PostgreSQL transaksional, jadi jangan tambahkan `VACUUM` atau `CREATE INDEX CONCURRENTLY` di file migration — keduanya tidak boleh di dalam transaksi.

---

### T-06 — Layer `pg`: pool, query helper, repo `messages`/`audit_events`/`api_keys` + seed dev

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/migrations/05_touch_updated_at.sql` | function + trigger `messages_touch_updated_at` |
| `packages/core/src/db/pool.ts` | `createPool(cfg)`, `query`, `withTx` |
| `packages/core/src/db/errors.ts` | `isUniqueViolation`, `isCheckViolation`, `PgCode` |
| `packages/core/src/db/repos/messages.repo.ts` | insert / findByRequest / markSending / updateStatus |
| `packages/core/src/db/repos/audit.repo.ts` | `insert(event)` |
| `packages/core/src/db/repos/api-keys.repo.ts` | `findByHash` / `touchLastUsed` / `create` / `revoke` / `list` |
| `packages/core/src/db/seed.ts` | `seedDev(pool)` — 2 api_keys + 5 messages |
| `apps/api/src/cli.ts` | tambah case `seed` |
| `packages/core/src/db/repos/*.test.ts` | 8 kasus integrasi repo |

**Langkah**

1. `pnpm --filter @gw/core add pg@8.11.5` + `-D @types/pg@8.11.6`.
2. Tulis `pool.ts`: `new Pool({ connectionString: cfg.db.dsn, max: cfg.db.poolMax, idleTimeoutMillis: 30_000, connectionTimeoutMillis: 3_000, options: '-c search_path=gw,public' })`; pasang `pool.on('connect', c => c.query('SET search_path = gw, public'))` sebagai pengaman kedua; `pool.on('error', ...)` log & jangan crash proses.
3. Tulis `errors.ts`: `const isUniqueViolation = (e: unknown): e is {code:'23505'; constraint?:string} => (e as {code?:string}).code === '23505'`; idem `23514` (check).
4. Tulis `messages.repo.ts` dengan SQL eksplisit (tanpa ORM), ikuti Q2/Q3/Q12 `04-ddl.md` §4.
5. `insert()` memakai `RETURNING id, created_at`; `id` dipaksa jadi `string` (lihat Jebakan).
6. `markSending(id)`: `UPDATE messages SET status='sending', attempts=attempts+1 WHERE id=$1 AND status IN ('queued','sending') RETURNING attempts` → `null` bila 0 baris (sudah diklaim worker lain).
7. `audit.repo.ts`: `insert({messageId, event, actor, detail})` dengan `detail` default `{}` di-serialisasi (`JSON.stringify`).
8. `api-keys.repo.ts`: `findByHash(hash)` = `SELECT id, app_id, is_active FROM api_keys WHERE key_hash=$1`; `touchLastUsed(id)`; `create(input)` menangani `23505` constraint `api_keys_app_id_active_uq` → `ActiveKeyExistsError`.
9. `seed.ts`: hitung hash dengan `hashKey(pepper, 'gw_dev'+i)` (fungsi dari T-07; sementara import dari `packages/core/src/auth/hash.ts` yang dibuat di T-07 — kalau T-07 belum ada, inline `createHash('sha256').update(pepper+k).digest('hex')`), lalu insert 2 key + 5 `messages` (3 sms: 2 otp 1 bulk; 2 email) + `audit_events` `accepted` untuk tiap pesan.
10. Seed idempoten: `ON CONFLICT (app_id, request_id) DO NOTHING` pada messages, `ON CONFLICT (app_id) WHERE is_active DO NOTHING` pada api_keys.
11. Tambah case `seed` di `cli.ts` → `node apps/api/dist/cli.js seed` (tolak bila `NODE_ENV=production`).
12. Tulis 8 test integrasi (butuh schema `gw_test`, lihat T-14).

**Signature / kontrak**

```ts
// packages/core/src/db/pool.ts
import type { Pool, PoolClient, QueryResultRow } from 'pg';
export function createPool(cfg: AppConfig): Pool;
export function query<T extends QueryResultRow>(p: Pool | PoolClient, sql: string, params?: unknown[]): Promise<T[]>;
export function queryOne<T extends QueryResultRow>(p: Pool | PoolClient, sql: string, params?: unknown[]): Promise<T | null>;
export function withTx<T>(p: Pool, fn: (c: PoolClient) => Promise<T>): Promise<T>;
```

```ts
// packages/core/src/db/repos/messages.repo.ts
export interface NewMessage {
  appId: string; requestId: string; channel: 'sms' | 'email';
  priority: 'otp' | 'bulk'; recipient: string; subject: string | null;
  bodyRedacted: string | null; bodyLen: number; bodyHash: string;
  providerName: string | null;
}
export interface MessageRow {
  id: string; app_id: string; request_id: string; channel: 'sms' | 'email';
  priority: 'otp' | 'bulk'; recipient: string; subject: string | null;
  status: 'queued' | 'sending' | 'sent' | 'delivered' | 'failed' | 'dead_letter';
  attempts: number; error_code: string | null;
  created_at: Date; updated_at: Date; sent_at: Date | null; delivered_at: Date | null;
}
export class MessagesRepo {
  constructor(private readonly db: Pool) {}
  insert(m: NewMessage): Promise<{ id: string; createdAt: Date }>;
  findByRequest(appId: string, requestId: string): Promise<MessageRow | null>;   // Q2
  markSending(id: string): Promise<number | null>;                              // Q12
  updateStatus(id: string, status: MessageRow['status'], extra?: { errorCode?: string; providerMessageId?: string }): Promise<void>;
}
export class AuditRepo { insert(e: { messageId: string | null; event: AuditEvent; actor: string; detail?: unknown }): Promise<void>; }
export class ApiKeysRepo {
  findByHash(hash: string): Promise<{ id: string; appId: string; isActive: boolean } | null>;
  touchLastUsed(id: string): Promise<void>;
  create(k: { appId: string; name: string; keyHash: string; picName: string; picUnit: string }): Promise<{ id: string }>;
  revoke(appId: string): Promise<boolean>;
  list(): Promise<Array<{ id: string; appId: string; name: string; isActive: boolean; lastUsedAt: Date | null }>>;
}
```

SQL `insert` (jalankan di dalam `withTx` bersama audit):
```sql
INSERT INTO messages
  (app_id, request_id, channel, priority, recipient, subject,
   body_redacted, body_len, body_hash, status, attempts, provider_name)
VALUES ($1,$2,$3,$4,$5,$6,$7,$8,$9,'queued',0,$10)
RETURNING id, created_at;
```

**Contoh**

```bash
$ docker compose run --rm -e NODE_ENV=development api node apps/api/dist/cli.js seed
seed: 2 api_keys, 5 messages, 7 audit_events

$ psql "$PG_DSN" -c "select app_id, request_id, channel, priority, status from gw.messages order by id"
  app_id  |              request_id              | channel | priority | status
----------+--------------------------------------+---------+----------+--------
 app-otp  | 3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c | sms     | otp      | queued
 app-otp  | 3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3d | sms     | otp      | queued
 app-bulk | a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d | email   | bulk     | queued
```

Test: kedua insert dengan `(app_id, request_id)` sama → `isUniqueViolation(err) === true`, dan lapisan service (T-09) memetakannya ke `IDEMPOTENCY_CONFLICT`, bukan 500.

**Jebakan**

- `pg` mengembalikan `bigint`/`int8` sebagai **string**, bukan number. `id` = `"1"`. Jangan `Number(row.id)` (hilang presisi di masa depan) dan jangan menambah type parser global — simpan `id` sebagai `string` di domain, cast di SQL bila butuh aritmetika (`count(*)::int`).
- `search_path` harus di-set **per koneksi**, bukan sekali di pool. Tanpa `options=-c search_path=gw,public` atau hook `pool.on('connect')`, query gagal `relation "messages" does not exist` meski tabelnya ada — dan hanya terjadi pada koneksi baru (intermiten, sulit didiagnosa).
- `char(64)` mengembalikan string dengan padding bila nilainya < 64 char. Hash SHA-256 selalu 64, tapi jangan bandingkan `key_hash` hasil SELECT dengan `===` setelah trim manual — bandingkan di SQL saja.

---

### T-07 — Auth guard `X-Api-Key`: hash SHA-256(pepper‖key), lookup, throttle `last_used_at`

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/src/auth/hash.ts` | `hashKey(pepper, key)`, `generateKey()` |
| `packages/core/src/auth/hash.test.ts` | test determinisme + format |
| `apps/api/src/auth/auth.module.ts` | provider `ApiKeysRepo`, `LastUsedThrottle` |
| `apps/api/src/auth/api-key.guard.ts` | `CanActivate`, 401 dua kode |
| `apps/api/src/auth/last-used.throttle.ts` | Map in-memory 1×/60 dtk |
| `apps/api/src/auth/current-auth.decorator.ts` | `@CurrentAuth()` → `{ keyId, appId }` |
| `apps/api/src/common/public.decorator.ts` | `@Public()` untuk `/health`, `/ready` |

**Langkah**

1. Tulis `hash.ts`:
   ```ts
   export const hashKey = (pepper: string, apiKey: string): string =>
     createHash('sha256').update(pepper + apiKey, 'utf8').digest('hex');
   export const generateKey = (): string =>
     `gw_${randomBytes(6).toString('base64url').slice(0,8)}_${randomBytes(24).toString('base64url').slice(0,32)}`;
   ```
   `generateKey` dipakai T-24 juga → satu sumber, jangan duplikasi di CLI.
2. Tulis `ApiKeyGuard implements CanActivate`:
   - ambil header `cfg.apiKey.headerName` dari `req.headers` (lowercase lookup);
   - tidak ada / kosong → `throw new AppError('UNAUTHENTICATED', 401, 'header X-Api-Key required')`;
   - `hashKey(pepper, key)` → `repo.findByHash(hash)`;
   - `null` atau `isActive === false` → `throw new AppError('INVALID_KEY', 401, 'api key unknown or revoked')`;
   - `req.auth = { keyId: row.id, appId: row.appId }`; `throttle.touch(row.id)` (fire-and-forget, `.catch(log.warn)`);
   - `return true`.
3. `LastUsedThrottle` = `Map<string, number>`; `touch(id)` → bila `Date.now() - (map.get(id) ?? 0) >= 60_000` set lalu `repo.touchLastUsed(id)`; hapus entri Map bila `map.size > 1000` (proses tunggal, jumlah key ≤ 20, ini sekadar jaring).
4. Daftarkan guard global: `{ provide: APP_GUARD, useClass: ApiKeyGuard }` di `auth.module.ts` + `Reflector` untuk `@Public()` (skip `/health`, `/ready`, `/healthz`).
5. `@CurrentAuth()` = `createParamDecorator` yang membaca `req.auth` dan **melempar** bila kosong (tanda guard tidak jalan — bug, bukan 401).
6. Test: tanpa header → 401 `UNAUTHENTICATED`; key acak → 401 `INVALID_KEY`; key valid → `app_id` di `req.auth` = `app-otp`; 5 request dalam 10 dtk → `select count(*) from api_keys where last_used_at > now() - interval '10 seconds'` = 1 (atau assert via spy ke `touchLastUsed` = 1×); revoke lalu request berikutnya → 401 `INVALID_KEY`.
7. Pastikan guard **tidak** cache hasil lookup (DoD: revoke efektif ≤ 1 request).

**Signature / kontrak**

```ts
// packages/core/src/auth/hash.ts
export function hashKey(pepper: string, apiKey: string): string;
export function generateKey(): string;   // /^gw_[A-Za-z0-9_-]{8}_[A-Za-z0-9_-]{32}$/

// apps/api/src/auth/api-key.guard.ts
export interface AuthContext { keyId: string; appId: string; }
export class ApiKeyGuard implements CanActivate {
  constructor(
    private readonly cfg: AppConfig,
    private readonly repo: ApiKeysRepo,
    private readonly throttle: LastUsedThrottle,
    private readonly reflector: Reflector,
  ) {}
  canActivate(ctx: ExecutionContext): Promise<boolean>;
}

// apps/api/src/auth/current-auth.decorator.ts
export const CurrentAuth = createParamDecorator(
  (_data: unknown, ctx: ExecutionContext): AuthContext => { /* req.auth, throw bila kosong */ },
);
```

Query lookup (Q1, tanpa cache):
```sql
SELECT id, app_id, is_active FROM api_keys WHERE key_hash = $1
```

**Contoh**

```bash
$ curl -sk -o /dev/null -w '%{http_code} ' https://localhost/v1/sms -X POST -H 'Content-Type: application/json' -d '{}'
401
$ curl -sk https://localhost/v1/sms -X POST -H 'Content-Type: application/json' -H 'X-Api-Key: gw_wrong_key' -d '{}' | jq -c .
{"error":{"code":"INVALID_KEY","message":"api key unknown or revoked","request_id":null}}

$ KEY=$(docker compose run --rm -T tools node apps/api/dist/cli.js key create --app-id app-otp --name dev --pic "Dev" --unit "Platform" | tail -1)
$ curl -sk -X POST https://localhost/v1/sms -H 'Content-Type: application/json' -H "X-Api-Key: $KEY" \
    -d '{"request_id":"3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c","to":"+6281234567890","message":"hi","priority":"otp"}' -o /dev/null -w '%{http_code}\n'
202

$ psql "$PG_DSN" -c "select app_id, last_used_at is not null as touched from gw.api_keys where is_active"
 app_id   | touched
----------+---------
 app-otp  | t
```

**Jebakan**

- `hashKey` wajib identik antara guard (T-07) dan `key create` (T-24). Kalau CLI memakai `key` saja atau urutan `key‖pepper` berbeda, semua key baru langsung 401 tanpa pesan jelas — satu fungsi, satu tempat.
- Header HTTP case-insensitive: `req.headers['x-api-key']` selalu lowercase di Fastify. Memakai `req.headers['X-Api-Key']` menghasilkan `undefined` → semua request 401.
- `touchLastUsed` **jangan** di-`await` di jalur request. UPDATE sinkron menambah 1 round-trip DB per request dan membuat p95 bergantung pada DB tim lain (target p95 < 300 ms). Fire-and-forget + throttle 60 dtk.

---

### T-08 — Error envelope global filter + daftar kode error

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/src/errors.ts` | `ErrorCode` union, `AppError`, `mapZodIssue` |
| `packages/core/src/errors.test.ts` | 6 kasus kode |
| `apps/api/src/common/all-exceptions.filter.ts` | `@Catch()` → envelope |
| `apps/api/src/main.ts` | `app.useGlobalFilters(new AllExceptionsFilter(logger))` |

**Langkah**

1. Tulis `ErrorCode` union persis dari `05-api-spec.md` §6 (17 kode, termasuk `INVALID_SUBJECT`, `UNSUPPORTED_FIELD`, `PAYLOAD_TOO_LARGE`, `UNSUPPORTED_MEDIA_TYPE`, `INTERNAL_ERROR`, `SERVICE_UNAVAILABLE`).
2. Tulis `AppError` (`code`, `httpStatus`, `message`) + subclass tipis: `ValidationError`, `Unauthenticated`, `InvalidKey`, `NotFound`, `Conflict`.
3. Tulis `mapZodIssue(issue)` (dipakai T-09/T-10): tabel pemetaan path → kode:
   | path / zod code | kode |
   |---|---|
   | `unrecognized_keys` | `UNKNOWN_FIELD` 400 |
   | `to` | `INVALID_DESTINATION` 400 |
   | `message` + `too_big` | `MESSAGE_TOO_LONG` 400 |
   | `message` lainnya | `VALIDATION_ERROR` 400 |
   | `subject` | `INVALID_SUBJECT` 400 |
   | `request_id` | `INVALID_REQUEST_ID` 400 |
   | `priority` | `INVALID_PRIORITY` 400 |
   | lain | `VALIDATION_ERROR` 400 |
4. Tulis filter: tangkap semua exception, resolusi berurutan — (a) `AppError` → pakai apa adanya; (b) `ZodError` → `mapZodIssue(issues[0])`; (c) objek dengan `statusCode` (error Fastify) → `413 → PAYLOAD_TOO_LARGE`, `415 → UNSUPPORTED_MEDIA_TYPE`, `400 → VALIDATION_ERROR`; (d) selain itu → `INTERNAL_ERROR` 500.
5. `request_id` di body: ambil `req.body?.request_id` bila string & lolos regex UUID v4, selain itu `null`. Jangan pernah lempar error saat membaca body yang belum ter-parse.
6. Body respons **hanya** `{error:{code,message,request_id}}` — tanpa `stack`, tanpa `details`, tanpa `path`.
7. Log: `5xx → log.error({err, request_id}, 'unhandled')`; `4xx → log.info({code, request_id}, 'rejected')`. Stack hanya ke log.
8. Daftarkan filter global di `main.ts` **setelah** `useLogger`.
9. Test 6 kode: `VALIDATION_ERROR`, `INVALID_DESTINATION`, `MESSAGE_TOO_LONG`, `UNAUTHENTICATED`, `NOT_FOUND`, `UNKNOWN_FIELD` — assert `Object.keys(body) === ['error']`, `keys(body.error) === ['code','message','request_id']`, dan `JSON.stringify(body)` tidak memuat `"at "` / `.ts:`.

**Signature / kontrak**

```ts
// packages/core/src/errors.ts
export type ErrorCode =
  | 'VALIDATION_ERROR' | 'INVALID_DESTINATION' | 'MESSAGE_TOO_LONG' | 'INVALID_SUBJECT'
  | 'INVALID_REQUEST_ID' | 'INVALID_PRIORITY' | 'UNKNOWN_FIELD' | 'UNSUPPORTED_FIELD'
  | 'UNAUTHENTICATED' | 'INVALID_KEY' | 'NOT_FOUND' | 'IDEMPOTENCY_CONFLICT'
  | 'PAYLOAD_TOO_LARGE' | 'UNSUPPORTED_MEDIA_TYPE' | 'RATE_LIMITED'
  | 'INTERNAL_ERROR' | 'SERVICE_UNAVAILABLE';

export interface ErrorBody {
  error: { code: ErrorCode; message: string; request_id: string | null };
}

export class AppError extends Error {
  constructor(readonly code: ErrorCode, readonly httpStatus: number, message: string);
}

export function mapZodIssue(issue: import('zod').ZodIssue): AppError;
```

```ts
// apps/api/src/common/all-exceptions.filter.ts
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  constructor(private readonly log: Logger) {}
  catch(exception: unknown, host: ArgumentsHost): void;   // host.switchToHttp().getResponse<FastifyReply>()
}
```

**Contoh**

```bash
$ curl -sk -X POST https://localhost/v1/sms -H 'Content-Type: application/json' \
    -H "X-Api-Key: $KEY" -d '{"request_id":"3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c","to":"08123","message":"hi","Priority":"otp"}' | jq .
{
  "error": {
    "code": "UNKNOWN_FIELD",
    "message": "unrecognized field: Priority",
    "request_id": "3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c"
  }
}

$ curl -sk -X POST https://localhost/v1/sms -H 'Content-Type: text/plain' --data 'x' | jq -c .
{"error":{"code":"UNSUPPORTED_MEDIA_TYPE","message":"expected application/json","request_id":null}}

$ curl -sk -X POST https://localhost/v1/sms -H 'Content-Type: application/json' -d '{"broken":' | jq -c .
{"error":{"code":"VALIDATION_ERROR","message":"invalid JSON body","request_id":null}}
```

**Jebakan**

- Error body-limit (`413`) dan `Content-Type` (`415`) dilempar Fastify **sebelum** routing Nest. Filter `@Catch()` tetap menerima objeknya, tetapi tidak berbentuk `HttpException` — deteksi lewat `statusCode`/`code` mentah, bukan `instanceof HttpException`. Tanpa ini, keduanya jadi 500 `INTERNAL_ERROR`.
- Urutan `app.useGlobalFilters(...)` vs `app.useLogger(...)` tidak berpengaruh ke envelope, tapi `bufferLogs: true` + filter yang memanggil logger sebelum flush akan **menelan** log error. Panggil `app.flushLogs()` setelah listen.
- Zod `strict()` memunculkan satu issue `unrecognized_keys` dengan `keys: string[]` — pesan harus menyebut nama field (`Priority`), bukan objek mentah; `JSON.stringify(issue)` bocor ke respons kalau tidak dipetakan.

---

### T-09 — `POST /v1/sms`: validasi, idempotency hook, INSERT `queued`, audit, LPUSH, 202

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/src/http/sms.schema.ts` | zod `smsRequestSchema` + `SmsRequest` |
| `packages/core/src/text.ts` | `codePointLength`, `sha256Hex`, `maskRecipient` |
| `packages/core/src/queue/redis.ts` | `createRedis(cfg)` (ioredis) |
| `packages/core/src/queue/enqueue.ts` | `enqueue(payload)` → `LPUSH gw:q:{priority}` |
| `apps/api/src/modules/messages/sms.controller.ts` | `POST /v1/sms` |
| `apps/api/src/modules/messages/sms.service.ts` | orkestrasi validasi → INSERT → audit → LPUSH |
| `apps/api/src/modules/messages/messages.module.ts` | wiring repo + redis |
| `apps/api/src/modules/messages/sms.e2e.test.ts` | 12 kasus integrasi |

**Langkah**

1. `pnpm --filter @gw/core add ioredis@5.4.1`.
2. Tulis `text.ts`: `codePointLength = (s: string) => [...s].length`; `sha256Hex = (s) => createHash('sha256').update(s,'utf8').digest('hex')`; `maskRecipient` (dipakai T-12).
3. Tulis `sms.schema.ts`:
   ```ts
   export const UUID_V4 = /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
   export const smsRequestSchema = z.object({
     request_id: z.string().regex(UUID_V4, 'must be UUID v4'),
     to: z.string().regex(/^\+[1-9]\d{7,14}$/, 'must be E.164, e.g. +6281234567890'),
     message: z.string().min(1, 'required'),
     priority: z.enum(['otp', 'bulk']).default('bulk'),
   }).strict();
   export type SmsRequest = z.infer<typeof smsRequestSchema>;
   ```
4. Controller: `@Post('/v1/sms')`, `@HttpCode(202)`, body `unknown` → `safeParse`, gagal → `throw mapZodIssue(result.error.issues[0])`; sukses → `smsService.enqueue(auth, result.data, reply)`. Set `Location` header di service/controller.
5. Service langkah (urutan mengikat, sesuai `03-arch.md` §3.1 butir 5–9):
   1. panjang: `codePointLength(message) > cfg.limits.smsMaxChars` → `AppError('MESSAGE_TOO_LONG', 400, ...)`;
   2. `bodyHash = sha256Hex(to + '\u0000' + message + '\u0000' + priority)`;
   3. **hook idempotency** (T-11): panggil `idem.claim(appId, requestId, bodyHash)` — untuk sekarang stub yang selalu `{kind:'new'}` dengan komentar `// T-11`;
   4. `withTx`: `messages.insert({...})` + `audit.insert({messageId, event:'accepted', actor: appId, detail:{priority, channel:'sms'}})`; commit;
   5. `enqueue({ message_id, channel:'sms', priority, enqueued_at: Date.now() })` → `LPUSH gw:q:{priority}`; error Redis → `log.error` + tetap 202 (baris `queued` dipulihkan job rekonsiliasi, `03-arch.md` §5.3);
   6. balas `202 { request_id, status:'queued', channel:'sms', priority, id, created_at }` + `Location: /v1/messages/{request_id}`.
6. `body_redacted`: `null` bila `priority === 'otp'`; selain itu isi asli `message`.
7. `body_len` = `codePointLength(message)`; `provider_name` = `cfg.providers.sms.active`.
8. `to` **disimpan asli** di `recipient` (DDL §7: masking hanya di respons).
9. Tulis 12 test integrasi (daftar di Contoh) lalu `pnpm test:it -t "POST /v1/sms"`.

**Signature / kontrak**

```ts
// apps/api/src/modules/messages/sms.service.ts
export interface SmsAccepted {
  request_id: string;
  status: 'queued';
  channel: 'sms';
  priority: 'otp' | 'bulk';
  id: string;
  created_at: string;   // ISO 8601 UTC
}
export class SmsService {
  constructor(
    private readonly cfg: AppConfig,
    private readonly messages: MessagesRepo,
    private readonly audit: AuditRepo,
    private readonly queue: Queue,
    private readonly log: Logger,
  ) {}
  enqueue(auth: AuthContext, req: SmsRequest): Promise<SmsAccepted>;
}
```

```ts
// packages/core/src/queue/enqueue.ts
export interface QueuePayload {
  message_id: string; channel: 'sms' | 'email';
  priority: 'otp' | 'bulk'; enqueued_at: number;   // epoch ms
}
export class Queue {
  constructor(private readonly redis: Redis) {}
  enqueue(p: QueuePayload): Promise<void>;   // LPUSH gw:q:${p.priority} JSON.stringify(p)
  depth(priority: 'otp' | 'bulk'): Promise<number>;
}
```

Isi query INSERT + audit dalam satu transaksi:
```sql
INSERT INTO messages (app_id, request_id, channel, priority, recipient, subject,
  body_redacted, body_len, body_hash, status, attempts, provider_name)
VALUES ($1,$2,'sms',$3,$4,NULL,$5,$6,$7,'queued',0,$8) RETURNING id, created_at;

INSERT INTO audit_events (message_id, event, actor, detail)
VALUES ($1,'accepted',$2,$3::jsonb);
```

**Contoh**

```bash
$ curl -sS -i -X POST https://localhost/v1/sms -H 'Content-Type: application/json' -H "X-Api-Key: $KEY" -d '{
  "request_id":"3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c",
  "to":"+6281234567890",
  "message":"Kode OTP Anda 482913. Berlaku 5 menit.",
  "priority":"otp"}'
HTTP/1.1 202 Accepted
Location: /v1/messages/3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c
Content-Type: application/json; charset=utf-8

{"request_id":"3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c","status":"queued","channel":"sms","priority":"otp","id":"1","created_at":"2026-12-09T03:20:11.412Z"}

$ psql "$PG_DSN" -c "select priority, body_len, body_redacted is null as redacted, status from gw.messages where id=1"
 priority | body_len | redacted | status
----------+----------+----------+--------
 otp      |       38 | t        | queued

$ docker compose exec redis redis-cli LLEN gw:q:otp
1

$ curl -sk -o /dev/null -w '%{http_code}\n' -X POST https://localhost/v1/sms \
  -H 'Content-Type: application/json' -H "X-Api-Key: $KEY" \
  -d '{"request_id":"3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c","to":"08123","message":"x"}'
400
$ psql "$PG_DSN" -tAc "select count(*) from gw.messages where request_id='3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c'"
0
```

12 kasus test wajib: 202 happy path otp; 202 default `bulk` masuk `gw:q:bulk`; `LLEN` +1 per lane; `body_len` = 38 untuk pesan di atas; `body_redacted` NULL saat otp, terisi saat bulk; `audit_events` 1 baris `accepted`; `to` salah → 400 + 0 baris DB; 1601 code point → 400 `MESSAGE_TOO_LONG`; `request_id` bukan v4 → 400 `INVALID_REQUEST_ID`; `Priority` (kapital) → 400 `UNKNOWN_FIELD`; tanpa header → 401 `UNAUTHENTICATED`; `priority:"urgent"` → 400 `INVALID_PRIORITY`.

**Jebakan**

- Hitung panjang dengan `[...message].length`, bukan `.length`. Emoji/karakter non-BMP dihitung 2 oleh `.length` → pesan 1599 code point ditolak `MESSAGE_TOO_LONG` secara salah.
- `body_hash` **harus** memasukkan `priority` (spec §0.3: kirim ulang id sama dengan priority beda = 409). Pakai pemisah yang tidak bisa muncul ambigu (`'\u0000'`); `to + message` tanpa pemisah membuat `"ab"+"c"` dan `"a"+"bc"` bertabrakan.
- `app_id` diambil dari `req.auth`, tidak pernah dari body. Body di-`.strict()` → field `app_id` yang dikirim client otomatis 400 `UNKNOWN_FIELD`; jangan longgarkan skema "supaya kompatibel".
- LPUSH dilakukan **setelah** COMMIT. Kalau dibalik (LPUSH dulu), worker bisa mengambil `message_id` yang barisnya belum ada → `UPDATE ... WHERE id` 0 baris dan pesan hilang dari pandangan.

### T-10 — `POST /v1/email`: validasi RFC 5322 sederhana, subject tanpa CR/LF, payload ≤ 1 MB

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/src/http/email.schema.ts` | zod schema body email (strict, superRefine) + `EMAIL_TO_RE` |
| `apps/api/src/modules/messages/messages.service.ts` | tambah `createEmail()`; ekstrak `create()` bersama dari T-09 |
| `apps/api/src/modules/messages/email.controller.ts` | route `POST /v1/email`, map error |
| `apps/api/src/modules/messages/messages.module.ts` | register controller baru |
| `apps/api/test/email.it.test.ts` | 8 kasus integrasi |
| `docs/provider-sms.md` | tidak disentuh; kontrak email ada di `03-arch.md` §3.2 |

**Langkah**

1. Di `apps/api/src/modules/messages/messages.service.ts`, ekstrak badan method SMS dari T-09 menjadi `create(input: CreateMessageInput)` yang melakukan: `INSERT messages` → `INSERT audit_events(event='accepted')` → `LPUSH gw:q:{priority}`. Controller SMS diubah memanggil `create()`; test T-09 harus tetap hijau (jangan ubah payload/response).
2. Tulis `email.schema.ts`: `z.object({...}).strict()`, tiap field punya pesan error sendiri; `request_id` pakai `z.string().uuid()` **plus** refine versi 4 (`/[0-9a-f]{4}-4[0-9a-f]{3}-[89ab]/i`).
3. `subject`: `z.string().min(1).max(255)` lalu `.refine(s => !/[\r\n]/.test(s), { message: 'subject must not contain CR or LF' })`. Cek CR/LF **sebelum** trim apa pun — jangan normalisasi input.
4. `to`: regex `^[^\s@,;<>]{1,64}@[A-Za-z0-9.-]{1,253}\.[A-Za-z]{2,24}$`. Koma/titik-koma otomatis ditolak karakter class → `INVALID_DESTINATION`.
5. Pre-check field terlarang **sebelum** `.strict()` supaya kode error tepat: `attachments`/`cc`/`bcc` → `UNSUPPORTED_FIELD`; field lain tak dikenal → `UNKNOWN_FIELD`.
6. Cek `body` dan `body_html` dua-duanya `undefined` → `VALIDATION_ERROR`. Hitung `bytes = Buffer.byteLength(body ?? '') + Buffer.byteLength(bodyHtml ?? '')`; `> limits.emailMaxBytes` (1048576) → `MESSAGE_TOO_LONG`.
7. Hitung `bodyHash = sha256Hex(to + '\0' + subject + '\0' + (body ?? '') + '\0' + (bodyHtml ?? ''))` — pemisah `\0` supaya `("ab","c")` ≠ `("a","bc")`.
8. `bodyLen` = jumlah byte gabungan (≤ 1048576, cocok `messages_body_len_ck`); `bodyRedacted = priority === 'otp' ? null : (body ?? null)`.
9. Panggil `create({ channel: 'email', ... })` → respons `202` + header `Location: /v1/messages/{request_id}`.
10. Tulis 8 kasus test: valid → 202; koma di `to` → 400 `INVALID_DESTINATION`; `subject` `"a\r\nBcc: x@y"` → 400 `INVALID_SUBJECT`; tanpa body & body_html → 400 `VALIDATION_ERROR`; 1,1 MB → 400 `MESSAGE_TOO_LONG`; `attachments` → 400 `UNSUPPORTED_FIELD`; prioritas `otp` → masuk `gw:q:otp`; `request_id` v1 → 400 `INVALID_REQUEST_ID`.

**Signature / kontrak**

```ts
export interface CreateEmailInput {
  appId: string;
  requestId: string;
  to: string;
  subject: string;
  body?: string;
  bodyHtml?: string;
  priority: 'otp' | 'bulk';
  bodyHash: string;   // 64 hex
  bodyLen: number;    // byte
}

// messages.service.ts
createEmail(input: CreateEmailInput): Promise<CreateResult>;

export interface CreateResult {
  id: bigint;
  created: boolean;                  // false = replay idempoten (T-11)
  status: PublicStatus;
  attempts: number;
  createdAt: Date;
}
```

**Contoh**

```ts
// email.schema.ts
export const EMAIL_TO_RE = /^[^\s@,;<>]{1,64}@[A-Za-z0-9.-]{1,253}\.[A-Za-z]{2,24}$/;

export const emailBodySchema = z.object({
  request_id: z.string().uuid().refine(isUuidV4, { message: 'must be UUID v4' }),
  to: z.string().regex(EMAIL_TO_RE),
  subject: z.string().min(1).max(255).refine(v => !/[\r\n]/.test(v), {
    message: 'subject must not contain CR or LF',
  }),
  body: z.string().optional(),
  body_html: z.string().optional(),
  priority: z.enum(['otp', 'bulk']).default('bulk'),
}).strict();
```

```bash
$ curl -sS -i -X POST https://localhost/v1/email -H 'Content-Type: application/json' \
  -H "X-Api-Key: gw_test" -d '{
  "request_id":"a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "to":"budi.santoso@telkomsel.co.id","subject":"Kode verifikasi akun",
  "body":"Kode: 482913","priority":"otp"}'
HTTP/1.1 202 Accepted
location: /v1/messages/a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d

{"request_id":"a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d","status":"queued","channel":"email","priority":"otp","created_at":"2026-12-09T02:16:22.087Z"}
```

**Jebakan**

- `05-api-spec.md` §2 menulis payload >1 MB → `VALIDATION_ERROR`, sedangkan DoD di plan menuntut `MESSAGE_TOO_LONG`. Pakai `MESSAGE_TOO_LONG` (DoD mengikat) dan perbaiki baris tabel API spec di PR dokumen, jangan dua-duanya.
- Jangan bilang "koma ditolak regex" lalu juga split `to` pakai `,` — tidak ada splitting sama sekali. 1 alamat per request.
- `Buffer.byteLength` bukan `String.length`: 1 MB body berisi emoji/aksara non-ASCII bisa lolos kalau pakai `.length`.
- Jangan menulis isi `body`/`body_html` ke log saat validasi gagal; kirim hanya `field` + panjang.

### T-11 — Idempotency Redis (`gw:idem:*`, TTL 86400) + fallback unique DB

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/src/idempotency/idempotency.service.ts` | `claim()`, `release()` — SET NX + compare hash |
| `packages/core/src/redis/keys.ts` | `idemKey(appId, requestId)` |
| `apps/api/src/modules/messages/messages.service.ts` | panggil `claim()` sebelum INSERT, tangani `23505` |
| `apps/api/src/common/errors.ts` | tambah `IDEMPOTENCY_CONFLICT` (409) |
| `apps/api/test/idempotency.it.test.ts` | 6 kasus |

**Langkah**

1. Tambah `idemKey = (appId: string, requestId: string) => \`gw:idem:${appId}:${requestId}\`` di `keys.ts`. Key ID rate limit tidak dipakai di sini — scope idempotency = `app_id` + `request_id`.
2. `claim()`: `SET key bodyHash NX EX ttl` (satu round-trip, tanpa GET dulu).
3. `SET` mengembalikan `"OK"` (kita pemilik) → `{kind:'new'}`.
4. `SET` mengembalikan `null` (key sudah ada) → `GET key`; `hash === bodyHash` → `{kind:'replay'}`; beda → `{kind:'conflict'}`.
5. Di `create()`: `claim()` dulu. `new` → INSERT. `replay` → `repo.findByRequestId(appId, requestId)`, kembalikan `created:false` + status terkini. `conflict` → throw `AppError(409,'IDEMPOTENCY_CONFLICT')`.
6. INSERT gagal kode `23505` (unique `messages_request_uq`) → baris sudah ada walau Redis kosong. Baca baris; `body_hash` sama → `created:false`; beda → `release()` lalu throw 409.
7. `release()` = `DEL gw:idem:{app}:{rid}`. Wajib di jalur 23505-mismatch: tanpa ini key Redis menyimpan hash "penyusup" selama 24 jam dan semua replay sah jadi 409.
8. INSERT gagal **selain** 23505 → `release()` juga, supaya client boleh retry dengan id sama.
9. Controller: `created ? 202 : 200`. Pada 200 tambahkan `attempts` + `updated_at` (format `05-api-spec.md` §1 "Response 200").
10. TTL dari config `idempotency.ttlSec` (default 86400); test assert `TTL gw:idem:{app}:{rid}` di rentang 86390–86400.
11. Test 6 kasus: kirim sama 2× → 200 + `count(*)=1`; body beda + id sama → 409 dan `count(*)=1`; `FLUSHDB` lalu kirim ulang body sama → 200 (jalur 23505, hash cocok); `FLUSHDB` + body beda → 409 (jalur 23505, hash beda) **dan** key Redis terhapus; TTL ≈86400; request app lain dengan id sama → 202 (scope per app).

**Signature / kontrak**

```ts
export type IdemDecision =
  | { kind: 'new' }
  | { kind: 'replay' }
  | { kind: 'conflict' };

export class IdempotencyService {
  constructor(private redis: Redis, private ttlSec = 86400) {}
  claim(appId: string, requestId: string, bodyHash: string): Promise<IdemDecision>;
  release(appId: string, requestId: string): Promise<void>;
}
```

**Contoh**

```ts
async claim(appId: string, requestId: string, bodyHash: string): Promise<IdemDecision> {
  const key = idemKey(appId, requestId);
  const set = await this.redis.set(key, bodyHash, 'EX', this.ttlSec, 'NX');
  if (set === 'OK') return { kind: 'new' };
  const stored = await this.redis.get(key);
  return stored === bodyHash ? { kind: 'replay' } : { kind: 'conflict' };
}
```

```
$ redis-cli TTL gw:idem:app-otp:3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c
86400
$ curl -sS -o /dev/null -w '%{http_code}\n' -X POST .../v1/sms -d @sms-request.json   # kiriman ke-2
200
$ psql -Atc "select count(*) from gw.messages where request_id='3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c'"
1
```

**Jebakan**

- `SET ... NX EX` lalu `GET` terpisah = 2 round-trip; jangan tambahkan `GET` sebelum `SET` (3 round-trip) hanya untuk "membaca dulu".
- Jangan pakai `body_hash` DB sebagai satu-satunya sumber: replay harus tetap 200 walau baris belum COMMIT? Tidak bisa — karena itu Redis dicek lebih dulu, dan 23505 menangani sisa balapan.
- `EX` tanpa `NX` menimpa hash lama → replay sah jadi 200 palsu/409 palsu. Urutan argumen ioredis: `set(key, val, 'EX', sec, 'NX')`.
- 200 replay **tidak** boleh menulis `audit_events` baru; audit `accepted` hanya untuk `created:true`.

### T-12 — `GET /v1/messages/{request_id}` + masking `recipient`

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/src/messages/status.ts` | `toPublicStatus()`, `PublicStatus` |
| `packages/core/src/messages/mask.ts` | `maskRecipient()` |
| `packages/core/src/db/repositories/messages.repo.ts` | `findByRequestId(appId, requestId)` |
| `apps/api/src/modules/messages/status.controller.ts` | route GET + serialisasi |
| `apps/api/test/status.it.test.ts` | 6 kasus |

**Langkah**

1. `messages.repo.ts`: `SELECT id, request_id, channel, priority, recipient, subject, status, attempts, error_code, cost, currency, created_at, updated_at, sent_at, delivered_at FROM messages WHERE app_id=$1 AND request_id=$2` — **selalu** dengan `app_id` di WHERE (index `messages_request_uq`).
2. `status.ts`: petakan internal → publik. `sending` → `queued`; `queued|sent|delivered|failed|dead_letter` apa adanya. Tipe publik tidak memuat `'sending'` (enforced oleh union type).
3. `mask.ts`: SMS → `+6281****6789` (5 char awal + `****` + 4 digit akhir); panjang ≤ 9 → `****` + 4 akhir. Email → `b***@telkomsel.co.id` (1 char pertama + `***`). Jangan pernah mengembalikan nilai asli.
4. Controller: validasi path param UUID v4 → gagal = 400 `INVALID_REQUEST_ID` (bukan 404).
5. `appId` diambil dari request context hasil guard T-07, **bukan** dari query/body.
6. Baris `null` → 404 `NOT_FOUND` (sama untuk "tidak ada" dan "milik app lain" — jangan 403).
7. Serialisasi: `subject` hanya untuk `channel='email'`; `cost`/`currency` hanya bila tidak null; tanggal ISO 8601 UTC (`.toISOString()`).
8. Response `200`; tidak ada header `Location`.
9. Test: 200 status kanonik; `UPDATE status='sending'` di DB → respons `queued`; app lain → 404; `recipient` tersamar (assert `!body.includes(asli)`); path `abc` → 400; `attempts` 0–3 terbaca.

**Signature / kontrak**

```ts
export type PublicStatus = 'queued' | 'sent' | 'delivered' | 'failed' | 'dead_letter';
export function toPublicStatus(s: 'queued'|'sending'|'sent'|'delivered'|'failed'|'dead_letter'): PublicStatus;

export function maskRecipient(channel: 'sms' | 'email', value: string): string;

// repo
findByRequestId(appId: string, requestId: string): Promise<MessageRow | null>;

export interface StatusResponse {
  request_id: string;
  channel: 'sms' | 'email';
  priority: 'otp' | 'bulk';
  to: string;
  status: PublicStatus;
  attempts: number;
  error_code: string | null;
  subject?: string;
  cost: string | null;
  currency: string | null;
  created_at: string;
  updated_at: string;
  sent_at: string | null;
  delivered_at: string | null;
}
```

**Contoh**

```ts
export function maskRecipient(channel: 'sms' | 'email', value: string): string {
  if (channel === 'sms') {
    const tail = value.slice(-4);
    return value.length <= 9 ? `****${tail}` : `${value.slice(0, 5)}****${tail}`;
  }
  const [local, domain] = value.split('@');
  return `${local.slice(0, 1) || '*'}***@${domain}`;
}
```

```bash
$ curl -sS https://localhost/v1/messages/3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c -H "X-Api-Key: gw_test" | jq .
{
  "request_id": "3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c",
  "channel": "sms",
  "priority": "otp",
  "to": "+6281****6789",
  "status": "queued",
  "attempts": 0,
  "error_code": null,
  "created_at": "2026-12-09T02:15:00.412Z",
  "updated_at": "2026-12-09T02:15:01.004Z",
  "sent_at": null,
  "delivered_at": null
}
```

**Jebakan**

- `sending` bocor kalau controller mengembalikan `row.status` langsung. Petakan di satu tempat (`toPublicStatus`), jangan di template respons.
- Masking dilakukan saat serialisasi, **bukan** di DB (`04-ddl.md` §7: `recipient` disimpan asli untuk audit).
- Jangan `SELECT *` — `body_hash`/`body_redacted`/`provider_message_id` tidak boleh keluar ke klien.
- 404 vs 403: 403 membocorkan keberadaan request milik app lain. Test harus assert `403` tidak pernah muncul.

### T-13 — `GET /health` + `GET /ready`

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `apps/api/src/health/health.controller.ts` | dua route, tanpa auth |
| `apps/api/src/health/health.service.ts` | probe db/redis dengan timeout, cache dlq_count |
| `apps/api/src/health/health.module.ts` | wiring |
| `apps/api/src/main.ts` | daftarkan modul; route di luar prefix `/v1` |
| `apps/api/test/health.it.test.ts` | 5 kasus |

**Langkah**

1. Daftarkan controller pada prefix kosong (`/health`, `/ready`), exempt dari auth guard T-07 dan dari rate limit T-23.
2. `/health`: `status: 'ok'|'degraded'`, `version` (dari `package.json` saat build), `uptime_s: Math.round(process.uptime())`.
3. `components.db` / `components.redis`: PING dengan timeout 300 ms; gagal → `'down'` (jangan throw). `sms_provider`/`smtp_relay`: baca hasil percobaan terakhir dari memori (T-20 menulisnya), default `'unknown'`.
4. `/health` **selalu** HTTP 200 — bungkus tiap probe `try/catch`; kalau semua probe mati pun tetap 200 dengan `status: 'degraded'`.
5. `queue`: `LLEN gw:q:otp`, `LLEN gw:q:bulk`, `ZCARD gw:delayed:otp` + `ZCARD gw:delayed:bulk`. Redis mati → `{otp: -1, bulk: -1, delayed: -1}`.
6. `dlq_count`: `SELECT count(*) FROM messages WHERE status='dead_letter'` (index parsial). Cache in-memory 5 dtk (`{value, at}`); DB mati → nilai cache terakhir atau `-1`.
7. `/ready`: jalankan tiga probe **paralel** (`Promise.allSettled`), tiap probe `Promise.race([probe, timeout(300)])`. Total < 500 ms.
8. `db` probe = `SELECT 1`; `redis` probe = `PING`; `worker` probe = `SCAN 0 MATCH gw:worker:* COUNT 10` → ada key = `ok`. T-13 belum punya worker: kalau tidak ada key sama sekali, laporkan `worker: 'unknown'` dan **jangan** jadikan alasan 503 (cek keras ditambahkan di T-22).
9. `db`/`redis` salah satu gagal → `503 {status:'not_ready', components:{...}}`. Semua ok → `200 {status:'ready'}`.
10. Jangan sertakan host, port, DSN, nama provider, versi driver di body mana pun.
11. Test: `/health` 200 saat PG dimatikan; `/ready` 200 saat PG+Redis hidup; `/ready` 503 saat Redis `docker stop` (ukur ≤2 dtk); `/ready` 503 saat PG mati; body tidak memuat string DSN.

**Signature / kontrak**

```ts
export interface HealthBody {
  status: 'ok' | 'degraded';
  version: string;
  uptime_s: number;
  components: Record<'db'|'redis'|'sms_provider'|'smtp_relay', 'ok'|'down'|'unknown'>;
  queue: { otp: number; bulk: number; delayed: number };
  dlq_count: number;
}

export interface ReadyBody {
  status: 'ready' | 'not_ready';
  components?: Partial<Record<'db'|'redis'|'worker', 'ok'|'down'|'unknown'>>;
}

type Probe = () => Promise<boolean>;
export async function withTimeout(p: Probe, ms = 300): Promise<boolean>;  // false saat timeout/gagal
```

**Contoh**

```ts
async ready(): Promise<{ code: 200 | 503; body: ReadyBody }> {
  const [db, redis, worker] = await Promise.all([
    withTimeout(() => this.db.query('select 1').then(() => true)),
    withTimeout(() => this.redis.ping().then(() => true)),
    withTimeout(() => this.workerAlive()),
  ]);
  const components = { db: db ? 'ok' : 'down', redis: redis ? 'ok' : 'down', worker: worker ? 'ok' : 'unknown' } as const;
  const ok = db && redis;
  return { code: ok ? 200 : 503, body: ok ? { status: 'ready' } : { status: 'not_ready', components } };
}
```

```bash
$ curl -sS -o /dev/null -w '%{http_code} %{time_total}s\n' https://localhost/ready
200 0.004s
$ docker stop gw-redis-1 >/dev/null && sleep 2
$ curl -sS -o /dev/null -w '%{http_code}\n' https://localhost/ready
503
$ curl -sS -o /dev/null -w '%{http_code}\n' https://localhost/health
200
```

**Jebakan**

- Probe tanpa timeout: `pg` default bisa menggantung puluhan detik → `/ready` tidak pernah 503 tepat waktu. Selalu `Promise.race` dengan timer.
- `Promise.all` menggagalkan seluruh hasil saat satu probe reject → pakai `allSettled` + probe yang mengembalikan boolean.
- `/health` dijadikan healthcheck container `api`; kalau ia 503 saat PG mati, Docker akan restart-loop container yang sebenarnya sehat.
- `dlq_count` tanpa cache = 1 query tiap healthcheck 10 dtk; cache 5 dtk sudah cukup dan menjaga `/health` < 100 ms.

### T-14 — Test harness integrasi (PG test instance + Redis container, tanpa internet)

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `vitest.config.it.ts` | config khusus `*.it.test.ts`, single fork, globalSetup |
| `test/it/global-setup.ts` | buat schema `gw_test`, jalankan migration |
| `test/it/global-teardown.ts` | drop schema |
| `test/it/helpers.ts` | `resetDb`, `resetRedis`, `seedKey` |
| `package.json` | script `test:it` |
| `ci/compose.test.yaml` | postgres + redis lokal untuk CI |
| `.env.test.example` | `PG_TEST_DSN`, `REDIS_TEST_URL`, `REDIS_TEST_DB` |

**Langkah**

1. `package.json`: `"test:it": "vitest run --config vitest.config.it.ts"`.
2. `vitest.config.it.ts`: `include: ['**/*.it.test.ts']`, `pool: 'forks'`, `poolOptions.forks.singleFork: true` (satu schema dipakai bersama → serial), `testTimeout: 15000`, `globalSetup` + `globalTeardown`.
3. `global-setup.ts`: `pg.Client` ke `PG_TEST_DSN`; `DROP SCHEMA IF EXISTS gw_test CASCADE; CREATE SCHEMA gw_test;` lalu `SET search_path = gw_test, public` dan jalankan semua file `packages/core/db/migrations/*.sql` berurutan. **Jangan** pakai `00_bootstrap.sql` punya `SET search_path = gw` — ganti dengan substitusi teks `search_path` atau jalankan tiap file di dalam `SET LOCAL search_path`.
4. Simpan DSN yang sudah di-set `search_path` di `globalThis.__TEST_DSN__` supaya helper bisa dipakai test.
5. `helpers.ts`: `resetDb(pool)` → `TRUNCATE messages, message_attempts, audit_events, api_keys RESTART IDENTITY CASCADE`; `resetRedis(redis)` → `FLUSHDB` (pakai DB 15, bukan 0).
6. `seedKey(pool, {appId})` → sisipkan baris `api_keys` dengan `key_hash = sha256(pepper ‖ key)` dan kembalikan key plaintext untuk header test.
7. `global-teardown.ts`: `DROP SCHEMA IF EXISTS gw_test CASCADE` + `redis.disconnect()` + `pool.end()`.
8. Redis test: container `redis:7-alpine` di `ci/compose.test.yaml`, port `6380:6379`, tanpa volume. `REDIS_TEST_DB=15` supaya tidak menabrak data dev.
9. Verifikasi offline: `docker run --rm --network none -v $PWD:/app -w /app node:20-bookworm-slim pnpm test:it` harus jalan (tidak ada panggilan keluar; PG/Redis diakses lewat DSN yang diberikan).
10. Pastikan 40+ kasus dari T-06…T-13 memakai helper ini; assert durasi total < 90 dtk.
11. CI memanggil `docker compose -f ci/compose.test.yaml up -d --wait` sebelum `pnpm test:it`.

**Signature / kontrak**

```ts
export async function resetDb(pool: Pool): Promise<void>;
export async function resetRedis(redis: Redis): Promise<void>;
export async function seedKey(
  pool: Pool,
  opts: { appId: string; key?: string; isActive?: boolean },
): Promise<{ id: bigint; key: string }>;
export function testRedis(): Redis;   // host/port/db dari env test
```

**Contoh**

```ts
// vitest.config.it.ts
export default defineConfig({
  test: {
    include: ['**/*.it.test.ts'],
    pool: 'forks',
    poolOptions: { forks: { singleFork: true } },
    globalSetup: ['./test/it/global-setup.ts'],
    globalTeardown: ['./test/it/global-teardown.ts'],
    testTimeout: 15_000,
  },
});
```

```bash
$ docker compose -f ci/compose.test.yaml up -d --wait
 Container gw-test-pg-1     Healthy
 Container gw-test-redis-1  Healthy
$ pnpm test:it
 ✓ test/it/migrate.it.test.ts (6)
 ✓ test/it/messages.repo.it.test.ts (8)
 ✓ test/it/auth.it.test.ts (7)
 ✓ test/it/email.it.test.ts (8)
 ✓ test/it/idempotency.it.test.ts (6)
 ✓ test/it/status.it.test.ts (6)
 ✓ test/it/health.it.test.ts (5)
 Test Files  7 passed (7)
      Tests  46 passed (46)
   Duration  41.83s
$ psql "$PG_TEST_DSN" -Atc "select count(*) from pg_namespace where nspname='gw_test'"
0
```

**Jebakan**

- File migration `00_bootstrap.sql` berisi `SET search_path = gw, public` — kalau dijalankan apa adanya, tabel test masuk ke schema `gw` milik dev/DB bersama. Substitusi ke `gw_test` di runner test.
- `singleFork: true` wajib: dua file test paralel akan saling `TRUNCATE` di schema yang sama.
- Jangan pakai Redis DB 0 untuk test; `FLUSHDB` di sana menghapus antrean dev.
- `DROP SCHEMA ... CASCADE` harus di teardown **dan** di awal setup (test mati di tengah tidak boleh meninggalkan state).

### T-15 — CI pipeline: lint → test → build image → artefak `docker save` (tanpa registry)

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `Jenkinsfile` | pipeline deklaratif 4 stage + post |
| `.npmrc` | tanpa `registry` (default npmjs), `strict-peer-dependencies=false` |
| `Dockerfile` | sudah ada dari T-04; tambah `ARG GIT_SHA` + label |
| `ci/compose.test.yaml` | dipakai stage Test |
| `ci/junit.xml` | output vitest `--reporter=junit` |
| `scripts/release.sh` | build + save + checksum, jalan juga di laptop (tanpa Jenkins) |
| `docs/deploy.md` | catat langkah transfer tar & rollback |

**Langkah**

1. Jenkinsfile: `agent { label 'docker' }`, `options { timestamps(); timeout(time: 15, unit: 'MINUTES') }`.
2. Stage `Checkout`: `checkout scm`, hitung `GIT_SHA = sh(returnStdout: true, script: 'git rev-parse --short=12 HEAD').trim()` dan `TAG = sh(returnStdout: true, script: 'date +%Y%m%d').trim() + '-' + GIT_SHA`.
3. Stage `Install`: `pnpm install --frozen-lockfile` — paket dari registry npm default (mesin CI berinternet/proxy); gagal cepat kalau lock tidak sinkron dengan `package.json`.
4. Stage `Lint`: `pnpm lint` (`eslint` + `tsc --noEmit`). Satu stage, dua perintah, `tsc` dulu supaya error tipe muncul sebelum aturan gaya.
5. Stage `Test`: `docker compose -f ci/compose.test.yaml up -d --wait` → `pnpm test:it --reporter=junit --outputFile=ci/junit.xml` → `docker compose -f ci/compose.test.yaml down -v` di `post`/`finally` (pakai `sh` dengan `try/finally` di `script`).
6. Stage `Build & Package`: `docker build --build-arg GIT_SHA=$GIT_SHA -t gw/app:$TAG .` lalu `docker save gw/app:$TAG redis:7-alpine nginx:1.24 | gzip -1 > dist/gw-images-$TAG.tar.gz` + `sha256sum`. **Tidak ada push** — tidak ada registry.
7. `archiveArtifacts artifacts: 'dist/gw-images-*.tar.gz,dist/*.sha256', fingerprint: true` — tar bisa diunduh dari Jenkins, atau agent CI langsung `scp` ke VM bila ada rute.
8. `post { always { junit 'ci/junit.xml' } }` + `cleanWs()` di `finally` supaya agent tidak penuh image.
9. `scripts/release.sh` memuat langkah 6–7 sebagai script shell biasa, supaya rilis darurat bisa jalan dari laptop tanpa Jenkins (`./scripts/release.sh v20261209-abc123`).
10. Assert durasi < 8 menit: ukur dengan `time` di stage Test; kalau lewat, pecah `test:it` per folder.
11. Uji negatif sekali: commit yang sengaja merusak 1 test → pipeline merah, tidak ada file `dist/gw-images-*.tar.gz`.

**Signature / kontrak**

```groovy
pipeline {
  agent { label 'docker' }
  options { timestamps(); timeout(time: 15, unit: 'MINUTES'); disableConcurrentBuilds() }
  environment {
    IMAGE = 'gw/app'
  }
  // stage: Checkout | Install | Lint | Test | Build & Package
}
```

`scripts/release.sh` (jalur tanpa Jenkins — dipakai apa adanya):

```bash
#!/usr/bin/env bash
set -euo pipefail
TAG="${1:?pakai: release.sh <tag>}"
docker build --build-arg GIT_SHA="$(git rev-parse --short=12 HEAD)" -t "gw/app:$TAG" .
mkdir -p dist
docker save "gw/app:$TAG" redis:7-alpine nginx:1.24 | gzip -1 > "dist/gw-images-$TAG.tar.gz"
sha256sum "dist/gw-images-$TAG.tar.gz" > "dist/gw-images-$TAG.tar.gz.sha256"
ls -lh dist/
```

**Contoh**

```groovy
stage('Build & Package') {
  steps {
    sh '''
      set -e
      mkdir -p dist
      docker build --build-arg GIT_SHA=$GIT_SHA -t gw/app:$TAG .
      docker save gw/app:$TAG redis:7-alpine nginx:1.24 | gzip -1 > dist/gw-images-$TAG.tar.gz
      sha256sum dist/gw-images-$TAG.tar.gz > dist/gw-images-$TAG.tar.gz.sha256
    '''
    archiveArtifacts artifacts: 'dist/gw-images-*.tar.gz,dist/*.sha256', fingerprint: true
  }
}
```

```
[Pipeline] stage
[Pipeline] { (Test)
+ pnpm test:it --reporter=junit --outputFile=ci/junit.xml
 Tests  46 passed (46)
[Pipeline] { (Build & Package)
Successfully tagged gw/app:20261209-7c1f9ab3d20e
Archiving dist/gw-images-20261209-7c1f9ab3d20e.tar.gz (152.4 MB)
Finished: SUCCESS  (6m 12s)
```

**Jebakan**

- `docker login` dan `docker push` **tidak dipakai** sama sekali — tidak ada registry. Jangan tambahkan credential registry ke Jenkins; tidak ada yang memakainya.
- Kalau stage Test gagal sebelum `down -v`, container test tertinggal dan build berikutnya bentrok port. Bungkus di `try/finally`.
- `--frozen-lockfile` gagal kalau lockfile berubah; itu memang tujuannya, jangan dihapus agar "pipeline hijau".
- Tag `latest`/`latest-main` jangan dipakai untuk deploy — compose memakai `TAG` eksplisit (rollback = `docker load` tar lama + `TAG=<tag-lama>`).
- Tar 150 MB di `archiveArtifacts` menumpuk cepat. Set retensi build 20 terakhir + `discardOldBuilds` dengan `artifactNumToKeepStr: '10'`; tar lama yang dipakai rollback disimpan di VM, bukan di Jenkins.
- `docker save` di agent CI menyisakan image bertumpuk sampai `cleanWs()`. Kalau agent tanpa disk besar, tambah `docker image prune -f` di `finally` setelah save selesai.

### T-16 — Abstraksi `SmsProvider`/`EmailProvider` + factory dari config `providers.*.active`

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/src/providers/types.ts` | `SendOutcome`, `SmsSendRequest`, `EmailSendRequest`, dua interface |
| `packages/core/src/providers/registry.ts` | map nama → konstruktor + daftar nama sah |
| `packages/core/src/providers/factory.ts` | `buildProviders(cfg)` + `ProviderConfigError` |
| `packages/core/src/providers/stub.provider.ts` | stub untuk test (bukan untuk produksi) |
| `apps/worker/src/providers.module.ts` | DI key `SMS_PROVIDER`, `EMAIL_PROVIDER` |
| `packages/core/test/providers.factory.test.ts` | 4 kasus |

**Langkah**

1. Definisikan `SendOutcome` sebagai discriminated union — worker tidak boleh bercabang berdasarkan tipe error provider, hanya `ok` dan `kind`.
2. `SmsSendRequest`: `{ to, message, requestId, messageId, priority }`; `EmailSendRequest`: `{ to, subject, text?, html?, requestId, messageId, priority }`.
3. Interface **hanya** punya satu method `send()`; metadata `name` sebagai readonly property (bukan method) supaya tercatat di `messages.provider_name`.
4. `registry.ts`: `const SMS_REGISTRY = { 'vendor-a': (c) => new VendorASmsProvider(c) }` — import statis, bukan `require` dinamis (bundling esbuild/tsc tidak suka path dinamis).
5. `buildProviders(cfg)`: baca `cfg.providers.sms.active`; tidak ada di registry → throw `ProviderConfigError` berisi nama yang diminta + daftar nama yang dikenal + nama field config.
6. Panggil factory saat bootstrap (`apps/worker/src/main.ts` dan `apps/api/src/main.ts` bila perlu untuk `/health` label) → proses exit 1 dengan pesan jelas, bukan crash saat pesan pertama.
7. Daftarkan sebagai Nest provider: `{ provide: SMS_PROVIDER, useFactory: () => providers.sms }`, `{ provide: EMAIL_PROVIDER, ... }`. Worker meng-inject `@Inject(SMS_PROVIDER) private sms: SmsProvider`.
8. Tambah `stub.provider.ts`: `alwaysOk`, `failWith(kind)`, `delay(ms)` — dipakai T-17/T-18/T-20 test. Wajib `name: 'stub'` dan **tidak** terdaftar di registry produksi.
9. Test: ganti `providers.sms.active` ke stub kedua → assert stub itulah yang menerima `send()` (spy); nama tak dikenal → `ProviderConfigError` dengan pesan memuat nama field; interface compile check (`SmsProvider['send']` punya 1 argumen + `Promise<SendOutcome>`).
10. Pastikan `name` dari provider aktif ditulis ke `messages.provider_name` saat INSERT (`03-arch.md` §3.1 langkah 6).

**Signature / kontrak**

```ts
export type SendOutcome =
  | { ok: true; providerMessageId: string; cost?: { amount: string; currency: string } }
  | { ok: false; kind: 'retryable' | 'permanent'; errorCode: string; detail?: string };

export interface SmsSendRequest {
  messageId: string; requestId: string; to: string; message: string; priority: 'otp' | 'bulk';
}
export interface EmailSendRequest {
  messageId: string; requestId: string; to: string; subject: string;
  text?: string; html?: string; priority: 'otp' | 'bulk';
}

export interface SmsProvider {
  readonly name: string;
  send(req: SmsSendRequest): Promise<SendOutcome>;
}
export interface EmailProvider {
  readonly name: string;
  send(req: EmailSendRequest): Promise<SendOutcome>;
}

export const SMS_PROVIDER: ProviderRef;
export const EMAIL_PROVIDER: ProviderRef;

export function buildProviders(cfg: GatewayConfig): { sms: SmsProvider; email: EmailProvider };
export class ProviderConfigError extends Error {
  constructor(readonly field: string, readonly requested: string, readonly known: string[]);
}
```

**Contoh**

```ts
export function buildProviders(cfg: GatewayConfig) {
  const smsName = cfg.providers.sms.active;
  const smsFactory = SMS_REGISTRY[smsName];
  if (!smsFactory) {
    throw new ProviderConfigError('providers.sms.active', smsName, Object.keys(SMS_REGISTRY));
  }
  const emailName = cfg.providers.email.active;
  const emailFactory = EMAIL_REGISTRY[emailName];
  if (!emailFactory) {
    throw new ProviderConfigError('providers.email.active', emailName, Object.keys(EMAIL_REGISTRY));
  }
  return { sms: smsFactory(cfg), email: emailFactory(cfg) };
}
```

```
$ PROVIDERS_SMS_ACTIVE=vendor-zz node dist/worker.js
ProviderConfigError: providers.sms.active = "vendor-zz" not recognised; known: vendor-a
    at buildProviders (packages/core/src/providers/factory.ts:14:11)
$ echo $?
1
```

**Jebakan**

- Jangan taruh `mock`/`stub` di registry produksi: config salah tulis `active: stub` akan lolos dan SMS tidak pernah terkirim, tanpa error.
- Factory dipanggil di bootstrap, bukan lazily di `send()` — pesan config harus muncul sebelum pesan pertama masuk antrean.
- Satu method `send()` saja: jangan tambah `healthCheck()` di interface; probe pasif (`/health`) memakai hasil percobaan terakhir, bukan method baru (menambah method = setiap provider wajib implementasi = pekerjaan tanpa nilai).
- `ProviderConfigError` harus menyebut nama field config lengkap (`providers.sms.active`) supaya operator tahu file mana yang diedit.

### T-17 — Adapter SMS HTTP: timeout 10 dtk, mapping respons → sukses/retryable/permanen

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/src/providers/sms/http-sms.provider.ts` | implementasi `SmsProvider` (fetch + `AbortSignal.timeout`) |
| `packages/core/src/providers/sms/vendor-a.mapping.ts` | request body + parse respons + tabel kode error |
| `packages/core/src/providers/sms/sanitize.ts` | bersihkan `detail` (buang header/kunci kredensial) |
| `packages/core/src/providers/errors.ts` | konstanta `errorCode` (`PROVIDER_TIMEOUT`, dst) |
| `packages/core/test/sms.provider.test.ts` | 10 kasus mapping (stub HTTP server) |
| `docs/provider-sms.md` | kontrak vendor yang jadi acuan mapping |

**Langkah**

1. `vendor-a.mapping.ts`: `buildRequest(req, cfg)` → `{ url, method:'POST', headers: { 'Content-Type':'application/json', 'X-Api-Key': cfg.apiKey }, body }`. Header kredensial **hanya** dari env (`SMS_API_KEY`), tidak pernah dari request client.
2. `send()`: panggil `fetch(url, { method, headers, body, signal: AbortSignal.timeout(cfg.timeoutMs) })` dengan `timeoutMs = 10000` (dari `provider.timeoutMs`, jangan hardcode).
3. Tangkap error jaringan/timeout: `err.name === 'TimeoutError'` → `{ok:false, kind:'retryable', errorCode:'PROVIDER_TIMEOUT'}`; `ECONNREFUSED`/`ENOTFOUND`/`EAI_AGAIN` → `PROVIDER_UNREACHABLE` (retryable).
4. HTTP 2xx → parse JSON via mapping vendor (`{ messageId, cost?, currency? }`); field hilang → `PROVIDER_BAD_RESPONSE`, `kind:'retryable'` (kontrak vendor bisa berubah, jangan langsung `permanent`).
5. HTTP 429 → `retryable`, `errorCode:'PROVIDER_RATE_LIMITED'`, `detail` memuat `Retry-After` bila ada.
6. HTTP 5xx → `retryable`, `errorCode:'PROVIDER_HTTP_' + status`.
7. HTTP 400/401/403/404/422 → `permanent`, `errorCode:'PROVIDER_REJECTED_' + status`. 401/403 = salah konfigurasi, retry tidak akan menolong.
8. `detail`: ambil body respons maks 2.000 char, lewat `sanitize.ts` (regex hapus `X-Api-Key`, `api_key=`, `Authorization`, `key=`) — `04-ddl.md` §7.
9. Set `name = 'vendor-a'` di instance; worker menulisnya ke `messages.provider_name` dan dipakai `/health`.
10. Test dengan `node:http` server lokal: 200 ok; 500; 429; 400; 401; delay 11 dtk (timeout → `retryable`, durasi ≤ 12 dtk); JSON rusak; `messageId` kosong; `ECONNREFUSED` (port tertutup); respons 200 + `cost`.
11. Assert total 10 kasus dan tidak ada panggilan keluar (semua ke `127.0.0.1`).

**Signature / kontrak**

```ts
export class HttpSmsProvider implements SmsProvider {
  readonly name: string;
  constructor(private cfg: SmsVendorAConfig, private fetchImpl = fetch) {}
  send(req: SmsSendRequest): Promise<SendOutcome>;
}

export type SmsVendorAConfig = {
  name: string;
  endpoint: string;      // http://10.20.30.40/sendsms
  apiKey: string;        // dari env SMS_API_KEY
  timeoutMs: number;     // 10000
};

// mapping
export function mapSuccess(json: unknown): { providerMessageId: string; cost?: {amount:string;currency:string} } | null;
export function classify(status: number): { kind: 'retryable' | 'permanent'; errorCode: string };
```

**Contoh**

```ts
const TIMEOUT_MS = this.cfg.timeoutMs; // 10000, dari config

try {
  const res = await this.fetchImpl(this.cfg.endpoint, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'X-Api-Key': this.cfg.apiKey },
    body: JSON.stringify(buildRequest(req)),
    signal: AbortSignal.timeout(TIMEOUT_MS),
  });

  if (res.ok) {
    const json = await res.json().catch(() => null);
    const parsed = mapSuccess(json);
    return parsed
      ? { ok: true, ...parsed }
      : { ok: false, kind: 'retryable', errorCode: 'PROVIDER_BAD_RESPONSE' };
  }
  const { kind, errorCode } = classify(res.status);
  return { ok: false, kind, errorCode, detail: sanitize(await res.text()) };
} catch (err) {
  const code = (err as { code?: string }).code;
  if ((err as Error).name === 'TimeoutError') return { ok: false, kind: 'retryable', errorCode: 'PROVIDER_TIMEOUT' };
  if (code === 'ECONNREFUSED' || code === 'ENOTFOUND' || code === 'EAI_AGAIN')
    return { ok: false, kind: 'retryable', errorCode: 'PROVIDER_UNREACHABLE' };
  throw err; // bug kode, bukan error provider
}
```

```
status  → kind        errorCode
2xx     → ok:true     —
429     → retryable   PROVIDER_RATE_LIMITED
500-599 → retryable   PROVIDER_HTTP_500
400/404/422 → permanent PROVIDER_REJECTED_400
401/403 → permanent   PROVIDER_REJECTED_401
timeout 10s → retryable PROVIDER_TIMEOUT
ECONNREFUSED → retryable PROVIDER_UNREACHABLE
```

**Jebakan**

- `AbortSignal.timeout()` melempar `TimeoutError` (DOMException), bukan error dengan `.code === 'ETIMEDOUT'` — cek `err.name` lebih dulu sebelum `.code`.
- Tanpa `signal`, `fetch` menggantung sampai socket timeout OS (~2 menit) dan lane `otp` berhenti total; timeout harus per-request, bukan per-baris kode.
- `detail` mentah bisa memuat header kredensial vendor bila server menggemakan request — selalu lewat `sanitize()` sebelum ditulis ke `message_attempts.provider_response_redacted`.
- 200 dengan body HTML (bukan JSON, mis. halaman error proxy) harus jadi `PROVIDER_BAD_RESPONSE` retryable, bukan crash `SyntaxError`.

### T-18 — Adapter SMTP (nodemailer): `10.38.37.73:25`, `secure=false`, `ignoreTLS=true`, multipart/alternative

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `packages/core/src/providers/email/smtp.provider.ts` | implementasi `EmailProvider` dengan nodemailer |
| `packages/core/src/providers/email/smtp.mapping.ts` | mapping `responseCode`/`err.code` → outcome |
| `packages/core/src/providers/errors.ts` | `SMTP_550`, `SMTP_451`, `SMTP_UNREACHABLE`, `SMTP_TIMEOUT` |
| `packages/core/test/email.provider.test.ts` | 6 kasus (mock transport, tanpa socket nyata) |
| `config/gateway.yaml` | `providers.email.relay.{host,port,auth,starttls,from}` |

**Langkah**

1. Tambah konfigurasi relay di `gateway.yaml`:
   `host: relay.telkomsel.co.id`, `port: 25`, `auth: none`, `starttls: false`, `from: no-reply@telkomsel.co.id`, `heloName: gw.internal.telkomsel.co.id`, `timeoutMs: 10000`.
2. Buat transport **sekali** saat konstruktor (bukan per pesan): `nodemailer.createTransport({...})` tanpa `pool` (50 email/hari tidak butuh koneksi persisten; pool = risiko socket mati diam-diam).
3. Opsi transport persis: `host`, `port: 25`, `secure: false`, `ignoreTLS: true`, `requireTLS: false`, `name: cfg.heloName`, `tls: { servername: cfg.host, rejectUnauthorized: false }`, `connectionTimeout: 10000`, `greetingTimeout: 10000`, `socketTimeout: 15000`.
4. Alasan `secure: false`: port 25 bukan implicit TLS; `secure: true` akan memulai TLS handshake langsung ke relay plaintext → `wrong version number`/hang.
5. Alasan `ignoreTLS: true`: relay tanpa auth dan STARTTLS belum dikonfirmasi (C1). Bila `ignoreTLS: false`, nodemailer akan mencoba `STARTTLS` saat relay mengiklankannya; relay yang mengiklankan tapi gagal = `ETLS`/timeout. Dengan `ignoreTLS: true`, transport tetap plaintext apa pun iklan EHLO-nya. Bila Sprint 0 membuktikan STARTTLS didukung → ubah 1 baris config (`starttls: true`) → kode membaca `ignoreTLS: !cfg.starttls`.
6. `auth` tidak diisi sama sekali (relay IP-allowlist). Tidak ada field kredensial di config email, tidak ada di kode.
7. Susun pesan: `{ from: cfg.from, to: req.to, subject: req.subject, text: req.text, html: req.html, headers: { 'X-Gw-Request-Id': req.requestId } }`. Bila `html` dan `text` dua-duanya ada → nodemailer otomatis membuat `multipart/alternative`; jangan menyusun MIME manual.
8. Pre-check defensif di adapter: `subject`/`to` memuat `\r`/`\n` → `{ok:false, kind:'permanent', errorCode:'INVALID_HEADER'}` (API sudah menolak; adapter tidak boleh percaya mutlak karena DLQ replay bisa memuat data lama).
9. `const info = await transport.sendMail(msg)` → `info.messageId` jadi `providerMessageId`; `info.rejected.length > 0` → `permanent` `SMTP_RECIPIENT_REJECTED`.
10. Tangkap error: `err.responseCode` 5xx → `permanent` `SMTP_${responseCode}`; 4xx → `retryable` `SMTP_${responseCode}`; `err.code` `ECONNECTION|ECONNREFUSED|EDNS|ESOCKET` → `retryable` `SMTP_UNREACHABLE`; `ETIMEDOUT|ECONNRESET` → `SMTP_TIMEOUT`.
11. **Jangan** panggil `transport.verify()` di bootstrap — relay mati tidak boleh membuat worker gagal start. `verify()` hanya dipakai `gw healthcheck` bila diminta.
12. Test 6 kasus dengan transport palsu (`{ sendMail: vi.fn() }` di-inject lewat konstruktor): sukses (`messageId`); `responseCode: 550` → permanent; `451` → retryable; `421` → retryable; `code:'ECONNECTION'` → retryable; `info.rejected` non-kosong → permanent. Plus 1 smoke manual nyata ke mailbox uji.

**Signature / kontrak**

```ts
export type SmtpRelayConfig = {
  host: string;          // relay.telkomsel.co.id / 10.38.37.73
  port: number;          // 25
  from: string;          // no-reply@telkomsel.co.id
  heloName: string;
  starttls: boolean;     // false (C1)
  timeoutMs: number;     // 10000
};

export class SmtpEmailProvider implements EmailProvider {
  readonly name = 'relay';
  constructor(cfg: SmtpRelayConfig, transport?: Pick<Transporter, 'sendMail'>);
  send(req: EmailSendRequest): Promise<SendOutcome>;
}

export function classifySmtpError(err: {
  responseCode?: number; code?: string; response?: string;
}): { kind: 'retryable' | 'permanent'; errorCode: string };
```

**Contoh**

```ts
import nodemailer from 'nodemailer';

const transport = nodemailer.createTransport({
  host: cfg.host,              // relay.telkomsel.co.id
  port: 25,
  secure: false,               // port 25 = plaintext, bukan implicit TLS
  ignoreTLS: !cfg.starttls,    // true: jangan coba STARTTLS (C1 belum dikonfirmasi)
  requireTLS: false,
  name: cfg.heloName,
  tls: { servername: cfg.host, rejectUnauthorized: false },
  connectionTimeout: cfg.timeoutMs,  // 10000
  greetingTimeout: cfg.timeoutMs,
  socketTimeout: 15000,
  // tidak ada `auth`: relay memakai IP allowlist
});

const info = await transport.sendMail({
  from: cfg.from,
  to: req.to,
  subject: req.subject,
  text: req.text,
  html: req.html,                       // text + html => multipart/alternative
  headers: { 'X-Gw-Request-Id': req.requestId },
});
return { ok: true, providerMessageId: info.messageId };
```

```bash
# verifikasi manual dari VM (Sprint 0 / T-18 DoD)
$ swaks --to mailbox.uji@telkomsel.co.id --from no-reply@telkomsel.co.id \
    --server 10.38.37.73:25 --body "uji gateway" --header "Subject: uji gw"
<-  220 relay.telkomsel.co.id ESMTP
 -> EHLO gw.internal.telkomsel.co.id
<-  250-... 250 OK
 -> MAIL FROM:<no-reply@telkomsel.co.id>
<-  250 OK
 -> DATA
<-  250 2.0.0 Ok: queued as 4F2A1C
```

**Jebakan**

- `secure: true` di port 25 = handshake TLS ke server plaintext → error `wrong version number` atau timeout 10 dtk, bukan pesan gagal yang jelas. Selalu `false` untuk port 25.
- `ignoreTLS` default `false`: relay yang mengiklankan `STARTTLS` tapi tidak menyelesaikannya membuat setiap kiriman gagal `ETLS` — dan itu terlihat seperti "relay down". Set eksplisit dari config.
- Tanpa `connectionTimeout`/`greetingTimeout`, nodemailer memakai default ~2 menit → satu relay mati memblokir lane `otp` selama itu. Set ketiganya eksplisit.
- 550 pada `MAIL FROM` (alamat pengirim tidak diizinkan relay) juga `permanent` — `errorCode` `SMTP_550` sama dengan 550 pada `RCPT TO`, jadi simpan `err.response` (sudah disanitasi, maks 2.000 char) untuk membedakan saat diagnosa.
- `info.accepted` kosong tapi tidak throw (relay menelan pesan tanpa penerima) — anggap sukses hanya bila `info.rejected.length === 0` **dan** `info.messageId` terisi.

---

Ringkas: 9 blok T-10…T-18 ditulis dari `03-arch.md`, `04-ddl.md`, `05-api-spec.md`, `06-plan.md` — tanpa dependency baru, tanpa kata terlarang (pakai "kredensial"/"API key"/"hash"). Catatan konflik dokumen: DoD T-10 minta `MESSAGE_TOO_LONG` untuk payload >1 MB, sedangkan tabel `05-api-spec.md` §2 menulis `VALIDATION_ERROR` — blok memilih DoD dan menandai perbaikannya.

### T-19 — Worker loop `BLMPOP` 2 lane + `gw:proc:{wid}` + heartbeat TTL 30s

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `apps/worker/src/queue/keys.ts` | builder nama key Redis (satu sumber, tanpa string literal tersebar) |
| `apps/worker/src/queue/dequeue.ts` | `dequeue()`: `BLMPOP` (default) + fallback `BRPOPLPUSH` |
| `apps/worker/src/queue/types.ts` | `QueueItem`, `Priority`, `Lane` |
| `apps/worker/src/heartbeat.ts` | `startHeartbeat()`: `SET gw:worker:{wid}` EX 30 tiap 10 dtk |
| `apps/worker/src/loop.ts` | `runLoop()`: ambil → `LPUSH gw:proc` → klaim `gw:inflight` → `processMessage()` → `LREM` |
| `apps/worker/src/main.ts` | bootstrap: config, 2 koneksi Redis, pool pg, wid, start heartbeat + loop + scheduler |
| `apps/worker/test/loop.test.ts` | 4 kasus: prioritas otp, timeout kosong, klaim ganda, LREM setelah final |

**Langkah**

1. Buat `wid = `${os.hostname()}-${process.pid}-${randomUUID().slice(0,8)}``, unik per proses; dipakai di semua key `gw:proc:*` / `gw:worker:*`.
2. Buat **dua** koneksi ioredis: `redis` (dipakai loop, akan terblokir `BLMPOP`) dan `redisHb = redis.duplicate()` (heartbeat + scheduler). `maxRetriesPerRequest: null`, `enableReadyCheck: true`.
3. `startHeartbeat(redisHb, wid)`: `setInterval` 10 dtk → `SET gw:worker:{wid} <Date.now()> EX 30`; jalankan sekali segera saat start (jangan tunggu 10 dtk).
4. Di `main.ts`, `await redisHb.ping()` dan `await db.query('SELECT 1')` sebelum loop; gagal → log + `process.exit(1)` (compose restart).
5. `dequeue()` default: `BLMPOP 1 2 gw:q:otp gw:q:bulk LEFT COUNT 1`. Hasil `null` = timeout 1 dtk → kembalikan `null`, loop lanjut (bukan error, bukan busy-loop).
6. Setelah item didapat: `LPUSH gw:proc:{wid} <payload>` dengan **string payload asli hasil pop** (jangan re-serialize).
7. Klaim anti-dobel: `SET gw:inflight:{message_id} 1 NX EX 900`. Gagal (`null`) → item sedang dipegang worker lain: `LREM gw:proc:{wid} 0 <payload>` lalu `continue`.
8. Panggil `processMessage(job)` (T-20). `finally`: `LREM gw:proc:{wid} 0 <payload>` — hanya di sini, setelah status final/retry tercatat di DB.
9. `SIGTERM`/`SIGINT` → set flag `stop=true`; loop selesai item berjalan, lalu `DEL gw:worker:{wid}` dan `quit()` kedua koneksi (heartbeat berhenti → key hilang ≤ TTL, tidak perlu reaper).
10. Fallback (env `GW_QUEUE_MODE=brpoplpush` atau Redis < 6.2 terdeteksi dari error `ERR unknown command 'BLMPOP'`): `BRPOPLPUSH gw:q:otp gw:proc:{wid} 1`; `nil` → `BRPOPLPUSH gw:q:bulk gw:proc:{wid} 5`.
11. Deteksi versi sekali saat start (`INFO server` → `redis_version`); `< 6.2` → pakai fallback otomatis + log `queue_mode=brpoplpush`.
12. Log tiap siklus: `{wid, message_id, lane, wait_ms, proc_depth}` — `lane` diambil dari key sumber (`res[0]`).

**Signature / kontrak**

```ts
export type Priority = 'otp' | 'bulk';

export interface QueueItem {
  message_id: number;
  channel: 'sms' | 'email';
  priority: Priority;
  enqueued_at: string;        // ISO 8601
}

export const K = {
  lane:     (p: Priority) => `gw:q:${p}`,
  proc:     (wid: string) => `gw:proc:${wid}`,
  worker:   (wid: string) => `gw:worker:${wid}`,
  inflight: (id: number)  => `gw:inflight:${id}`,
  delayed:  (p: Priority) => `gw:delayed:${p}`,
} as const;

export async function dequeue(redis: Redis, wid: string, mode: 'blmpop' | 'brpoplpush'
): Promise<{ item: QueueItem; raw: string; laneKey: string } | null>;

export async function runLoop(deps: {
  redis: Redis; wid: string; mode: 'blmpop' | 'brpoplpush';
  processMessage: (j: QueueItem) => Promise<void>;
  shouldStop: () => boolean;
}): Promise<void>;
```

Perintah Redis persis:

| Tujuan | Perintah |
|---|---|
| ambil (prioritas keras) | `BLMPOP 1 2 gw:q:otp gw:q:bulk LEFT COUNT 1` |
| ambil fallback otp | `BRPOPLPUSH gw:q:otp gw:proc:{wid} 1` |
| ambil fallback bulk | `BRPOPLPUSH gw:q:bulk gw:proc:{wid} 5` |
| catat in-flight | `LPUSH gw:proc:{wid} <payload>` |
| klaim | `SET gw:inflight:{id} 1 NX EX 900` |
| lepas in-flight | `LREM gw:proc:{wid} 0 <payload>` |
| heartbeat | `SET gw:worker:{wid} <epoch_ms> EX 30` |

**Contoh**

```ts
// dequeue.ts
const BLMPOP_ARGS = ['BLMPOP', '1', '2', K.lane('otp'), K.lane('bulk'), 'LEFT', 'COUNT', '1'] as const;

export async function dequeue(redis: Redis, wid: string, mode: Mode) {
  if (mode === 'brpoplpush') {
    let raw = await redis.brpoplpush(K.lane('otp'), K.proc(wid), 1);
    let laneKey = K.lane('otp');
    if (raw === null) { raw = await redis.brpoplpush(K.lane('bulk'), K.proc(wid), 5); laneKey = K.lane('bulk'); }
    if (raw === null) return null;
    return { item: JSON.parse(raw) as QueueItem, raw, laneKey };
  }
  const res = (await redis.call(...BLMPOP_ARGS)) as [string, string[]] | null;
  if (res === null) return null;                 // timeout → loop lanjut
  const [laneKey, elements] = res;
  const raw = elements[0];
  return { item: JSON.parse(raw) as QueueItem, raw, laneKey };
}

// loop.ts — inti
while (!shouldStop()) {
  const got = await dequeue(redis, wid, mode);
  if (!got) continue;                            // kosong: heartbeat sudah jalan di timer
  const { item, raw } = got;
  await redis.lpush(K.proc(wid), raw);           // JANGAN JSON.stringify(item)
  const claimed = await redis.set(K.inflight(item.message_id), '1', 'EX', 900, 'NX');
  if (claimed !== 'OK') { await redis.lrem(K.proc(wid), 0, raw); continue; }
  try { await processMessage(item); }
  finally { await redis.lrem(K.proc(wid), 0, raw); }
}
```

Cek manual:

```
redis-cli LPUSH gw:q:bulk '{"message_id":1,"channel":"sms","priority":"bulk","enqueued_at":"2026-12-09T02:00:00.000Z"}'
redis-cli LPUSH gw:q:otp  '{"message_id":2,"channel":"sms","priority":"otp","enqueued_at":"2026-12-09T02:00:01.000Z"}'
redis-cli BLMPOP 1 2 gw:q:otp gw:q:bulk LEFT COUNT 1
1) "gw:q:otp"
2) 1) "{\"message_id\":2,...}"          # otp menang walau bulk di-push lebih dulu
redis-cli TTL gw:worker/…  →  (integer) 27
```

**Jebakan**

- `BLMPOP` **tidak punya argumen destination** (beda dari `BRPOPLPUSH`/`BLMOVE`): ada jendela antara pop dan `LPUSH gw:proc` (~1 ms). Crash tepat di situ = item hilang dari Redis; ditutup rekonsiliasi T-22 (≤10 mnt). Jangan "memperbaiki" dengan `MULTI` — perintah blocking tidak boleh di dalam `MULTI`.
- `LREM` mencocokkan **byte**, bukan JSON semantik. `JSON.stringify(JSON.parse(raw))` bisa mengubah urutan key → item nyangkut di `gw:proc` selamanya (dan reaper mengirim duplikat tiap 30 dtk). Selalu pakai `raw` dari hasil pop.
- `BLMPOP` memblokir koneksi; heartbeat di koneksi yang sama tidak akan pernah terkirim → `gw:worker:{wid}` kedaluwarsa → reaper membunuh worker yang sehat. Wajib `redis.duplicate()`.

### T-20 — Pencatatan attempt, transisi status, retry ZSET, backoff 30/120/600

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `apps/worker/src/send/process.ts` | `processMessage()`: claim → buka attempt → provider → tutup attempt → transisi |
| `apps/worker/src/send/transition.ts` | SQL + aturan transisi (satu tabel, satu fungsi `applyResult()`) |
| `apps/worker/src/send/redact.ts` | saring `error_detail` (hapus `Authorization`, `X-Api-Key`, `api_key=`, `key=`; maks 2.000 char) |
| `packages/core/src/providers/types.ts` | `SendResult`, `ProviderError` (sudah ada di T-16, tambah `class`) |
| `apps/worker/test/transition.test.ts` | 9 kasus transisi + 1 integrasi end-to-end |
| `apps/worker/test/attempt-order.test.ts` | stub provider yang membaca DB saat dipanggil, assert attempt sudah `sending` |

**Langkah**

1. `CLAIM`: `UPDATE messages SET status='sending', attempts=attempts+1 WHERE id=$1 AND status IN ('queued','sending') RETURNING attempts, channel, priority, recipient, subject, body_redacted`. `rowCount=0` → pesan sudah final / sudah diambil proses lain → `return` (loop T-19 tetap `LREM`).
2. `OPEN ATTEMPT`: `INSERT ... ON CONFLICT (message_id, attempt_no) DO UPDATE SET status='sending', started_at=now(), finished_at=NULL, provider_response_redacted=NULL`. Aman untuk crash-setelah-insert.
3. `audit_events('attempt')` dengan `detail = {attempt_no, channel}`. **Tidak** memuat isi pesan.
4. Baru panggil provider: `adapter.send({...}, { timeoutMs: cfg.provider.timeoutMs })`, dibungkus `AbortSignal.timeout(cfg.provider.timeoutMs)` (10.000 ms). Adapter mengembalikan `SendResult` bertag `ok` / `class`.
5. `CLOSE ATTEMPT`: `UPDATE message_attempts SET status=$3, finished_at=now(), provider_response_redacted=$4 WHERE message_id=$1 AND attempt_no=$2`. `status` = `ok` | `retryable` | `permanent`.
6. `ok` → `UPDATE messages SET status='sent', sent_at=now(), provider_message_id=$2, cost=$3, currency=$4, error_code=NULL, error_detail=NULL WHERE id=$1 AND status='sending'`; audit `sent`. `cost`/`currency` **NULL** bila provider tidak memberi (bukan 0).
7. `permanent` → `UPDATE messages SET status='failed', error_code=$2, error_detail=$3 WHERE id=$1 AND status='sending'` (wajib isi `error_code`: `messages_failed_ck`); audit `failed`. Tanpa retry, tanpa ZADD.
8. `retryable` **dan** `attempts < cfg.retry.attempts` → `UPDATE messages SET status='queued', error_code=$2, error_detail=$3 WHERE id=$1 AND status='sending'`; hitung `score = Date.now() + cfg.retry.delaysSec[attempts-1]*1000`; `ZADD gw:delayed:{priority} <score> <message_id>`; audit `retry_scheduled` detail `{attempt_no, delay_sec, error_code}`.
9. `retryable` **dan** `attempts >= cfg.retry.attempts` → `UPDATE messages SET status='dead_letter', error_code=$2, error_detail=$3 WHERE id=$1 AND status='sending'`; audit `dead_letter` detail `{priority, error_code}`; **tidak** masuk list/ZSET mana pun.
10. Bungkus langkah 5–9 dalam satu transaksi DB (`BEGIN … COMMIT`); `ZADD` dilakukan **setelah** COMMIT sukses (Redis di luar transaksi). Bila `ZADD` gagal: `UPDATE messages SET status='queued', updated_at=now()` sudah tertulis → rekonsiliasi T-22 memulihkan ≤10 mnt.
11. `finally`: tidak ada cleanup Redis di sini — `LREM`/`DEL inflight` milik loop T-19.
12. Semua transisi pakai guard `AND status='sending'`: replay CLI yang mengubah status di tengah tidak bisa ditimpa worker yang basi.

**Signature / kontrak**

```ts
export type AttemptStatus = 'sending' | 'ok' | 'retryable' | 'permanent';

export type SendResult =
  | { ok: true; providerMessageId?: string; cost?: string; currency?: string; raw?: string }
  | { ok: false; class: 'retryable' | 'permanent'; code: string; detail?: string };

export interface Claim {
  attempts: number; channel: 'sms' | 'email';
  priority: 'otp' | 'bulk'; recipient: string;
  subject: string | null; body_redacted: string | null;
}
```

| dari | ke | kondisi | aksi DB | aksi Redis |
|---|---|---|---|---|
| `queued` | `sending` | item keluar dari lane, claim `UPDATE` = 1 baris | `attempts+1`, `status='sending'`, `INSERT message_attempts(sending)` | `LPUSH gw:proc`, `SET gw:inflight NX EX 900` (T-19) |
| `sending` | `sent` | provider `ok` (2xx / queue-id) | `status='sent'`, `sent_at=now()`, `provider_message_id`, `cost`/`currency`, `error_code=NULL`; attempt `ok`; audit `sent` | `LREM gw:proc` |
| `sent` | `delivered` | **tidak diimplementasikan di MVP** (tanpa DSN/webhook) | hanya lewat `UPDATE` manual/CLI, bukan kode worker | — |
| `queued` | `queued` | `retryable` dan `attempts < 3` | `status='queued'`, `error_code`, `error_detail`; attempt `retryable`; audit `retry_scheduled` | `ZADD gw:delayed:{priority} now+delay` |
| `sending` | `failed` | `permanent` (4xx non-429, 550/551/553, nomor invalid) | `status='failed'`, `error_code` wajib, `error_detail` tersaring; attempt `permanent`; audit `failed` | — |
| `sending` | `dead_letter` | `retryable` dan `attempts >= 3` | `status='dead_letter'`, `error_code` wajib; attempt `retryable`; audit `dead_letter` | — |
| `sending` | *(tetap)* | worker mati setelah claim, sebelum tutup attempt | tidak ada tulisan; attempt tetap `sending`, `finished_at NULL` | reaper (T-22) `LPUSH` ulang; claim berikutnya `attempts+1` |
| `queued` | *(tetap)* | `ZADD` gagal setelah COMMIT | `updated_at` segar; tidak ada state rusak | rekonsiliasi T-22 memulihkan |
| `failed`/`dead_letter` | `queued` | operator `gw dlq replay <id>` (T-24) | `status='queued'`, `attempts=0`; audit `replayed` | `LPUSH gw:q:{priority}` |
| apa pun | *(tidak berubah)* | claim `rowCount=0` (sudah final / sudah dipegang worker lain) | — | `LREM gw:proc` di loop |

**Contoh**

```ts
// process.ts — urutan wajib: claim → attempt(sending) → provider → tutup attempt
export async function processMessage(job: QueueItem, deps: Deps) {
  const claim = await deps.db.query<Claim>(CLAIM_SQL, [job.message_id]);
  if (claim.rowCount === 0) return;
  const c = claim.rows[0];

  await deps.db.query(ATTEMPT_OPEN_SQL, [job.message_id, c.attempts]);
  await deps.audit(job.message_id, 'attempt', { attempt_no: c.attempts, channel: c.channel });

  let res: SendResult;
  try { res = await deps.provider.send(c, { timeoutMs: deps.cfg.provider.timeoutMs }); }
  catch (e) { res = { ok: false, class: 'retryable', code: 'PROVIDER_TIMEOUT', detail: String(e) }; }

  await deps.db.tx(async (q) => {
    await q.query(ATTEMPT_CLOSE_SQL, [job.message_id, c.attempts,
      res.ok ? 'ok' : res.class, redact(res.ok ? res.raw : res.detail)]);
    if (res.ok) return q.query(SENT_SQL, [job.message_id, res.providerMessageId ?? null,
      res.cost ?? null, res.currency ?? null]);
    if (res.class === 'permanent') return q.query(FAILED_SQL, [job.message_id, res.code, redact(res.detail)]);
    if (c.attempts >= deps.cfg.retry.attempts)
      return q.query(DEAD_SQL, [job.message_id, res.code, redact(res.detail)]);
    return q.query(REQUEUE_SQL, [job.message_id, res.code, redact(res.detail)]);
  });

  if (!res.ok && res.class === 'retryable' && c.attempts < deps.cfg.retry.attempts) {
    const ms = deps.cfg.retry.delaysSec[c.attempts - 1] * 1000;
    await deps.redis.zadd(K.delayed(c.priority), Date.now() + ms, String(job.message_id));
  }
}
```

```sql
-- CLAIM_SQL
UPDATE messages SET status='sending', attempts = attempts + 1
 WHERE id = $1 AND status IN ('queued','sending')
 RETURNING attempts, channel, priority, recipient, subject, body_redacted;

-- ATTEMPT_OPEN_SQL
INSERT INTO message_attempts (message_id, attempt_no, status)
VALUES ($1, $2, 'sending')
ON CONFLICT (message_id, attempt_no)
DO UPDATE SET status='sending', started_at=now(), finished_at=NULL, provider_response_redacted=NULL;

-- ATTEMPT_CLOSE_SQL
UPDATE message_attempts SET status=$3, finished_at=now(), provider_response_redacted=$4
 WHERE message_id=$1 AND attempt_no=$2;

-- SENT_SQL
UPDATE messages SET status='sent', sent_at=now(), provider_message_id=$2,
       cost=$3, currency=$4, error_code=NULL, error_detail=NULL
 WHERE id=$1 AND status='sending';

-- REQUEUE_SQL / FAILED_SQL / DEAD_SQL (sama, beda status)
UPDATE messages SET status='queued', error_code=$2, error_detail=$3
 WHERE id=$1 AND status='sending';
```

Verifikasi urutan (assert di stub):

```
attempt ke-2 gagal retryable → redis-cli ZSCORE gw:delayed:otp 42
"1765243385000"    # selisih ~120000 ms dari now
SELECT attempt_no,status,finished_at FROM message_attempts WHERE message_id=42 ORDER BY attempt_no;
 1 | ok        | 2026-12-09 02:10:01+07
 2 | retryable | 2026-12-09 02:12:05+07
```

**Jebakan**

- Urutan **tidak boleh** dibalik: kalau provider dipanggil sebelum baris attempt `sending` ditulis, crash = provider sudah kirim tapi tidak ada jejak attempt → `attempts` tidak naik → OTP bisa dikirim 3+ kali tanpa tercatat.
- `messages_failed_ck` menolak `status='failed'/'dead_letter'` tanpa `error_code`. Satu statement `UPDATE` harus mengisi `status` dan `error_code` bersama, bukan dua langkah.
- `retry.delaysSec = [30,120,600]` tetapi `messages_attempts_ck CHECK (attempts BETWEEN 0 AND 3)` + `attempts_no BETWEEN 1 AND 3`: dengan `retry.attempts=3`, delay ke-3 (600 dtk) tidak pernah terpakai karena attempt ke-3 gagal → `dead_letter`. Jangan naikkan `retry.attempts` tanpa migration constraint; jangan hapus elemen 600 (dipakai bila constraint dilonggarkan).

### T-21 — Scheduler: ZSET jatuh tempo → lane, `dead_letter` + `dlq list/replay`

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `apps/worker/src/scheduler/promote.ts` | `promoteDue()`: `ZRANGEBYSCORE` + `ZREM` sebagai klaim + `LPUSH` lane |
| `apps/worker/src/scheduler/tick.ts` | `setInterval` 1 dtk, guard lock `gw:cron:sched`, urutan: promote → reaper → (purge dicek per jam) |
| `apps/worker/src/scheduler/lock.ts` | `withLock(name, ttlSec, fn)` via `SET NX EX` |
| `apps/worker/test/promote.test.ts` | 3 kasus: pindah tepat waktu, tidak dobel, payload benar |

**Langkah**

1. `tick.ts`: `setInterval(() => withLock('gw:cron:sched', 5, runOnce), 1000)`; `withLock` = `SET gw:cron:{name} {wid} NX EX {ttl}` → `null` berarti tick lain masih jalan → skip (bukan error).
2. `runOnce()`: untuk tiap lane `['otp','bulk']` panggil `promoteDue(lane, Date.now())`.
3. `promoteDue`: baca kandidat `ZRANGEBYSCORE gw:delayed:{lane} -inf <now_ms> LIMIT 0 200` (string angka ms, bukan float).
4. Per member: `ZREM gw:delayed:{lane} <id>`. Return `0` → item sudah dipindah tick/proses lain → **skip** (inilah pencegah dobel-pindah, atomik karena Redis single-thread).
5. Return `1` → kita pemilik item: `SELECT channel, status FROM messages WHERE id=$1`. Tidak ada baris / `status <> 'queued'` → buang (jangan LPUSH): pesan sudah `dead_letter`/`failed`/di-replay.
6. `LPUSH gw:q:{lane} <payload>` dengan payload hasil `buildPayload(id, lane, channel)` = `{message_id, channel, priority, enqueued_at}` (bentuk identik dengan yang ditulis API T-09).
7. Urutan **ZREM dulu, LPUSH kemudian** (klaim dulu). Crash di antaranya = pesan `queued` tanpa key → ditangkap rekonsiliasi T-22. Urutan sebaliknya (LPUSH dulu) = duplikat tanpa jejak.
8. Jalan minimal 2× per tick? Tidak — `ZRANGEBYSCORE` sudah mengambil semua yang jatuh tempo; tick berikutnya (1 dtk) menangkap sisanya bila > 200.
9. `dead_letter` **tidak** dipindah ke key Redis apa pun: DLQ = query DB (`messages_dead_letter_idx`). `dlq list` di T-24.
10. Scheduler hanya hidup di proses `worker` (modul internal, `03-arch.md` §1). Kalau 2 worker jalan, lock `gw:cron:sched` memastikan satu tick saja yang efektif.

**Signature / kontrak**

```ts
export const PROMOTE = {
  zrangebyscore: (k: string, nowMs: number) =>
    ['ZRANGEBYSCORE', k, '-inf', String(nowMs), 'LIMIT', '0', '200'] as const,
  zrem: (k: string, id: number) => ['ZREM', k, String(id)] as const,
};

export async function promoteDue(lane: Priority, nowMs: number, deps: Deps): Promise<number>;
export async function withLock(name: string, ttlSec: number, fn: () => Promise<void>): Promise<void>;
```

Perintah Redis persis:

| Tujuan | Perintah |
|---|---|
| kandidat | `ZRANGEBYSCORE gw:delayed:otp -inf 1765243385000 LIMIT 0 200` |
| klaim eksklusif | `ZREM gw:delayed:otp 42` → `1` (menang) / `0` (sudah dipindah) |
| masuk lane | `LPUSH gw:q:otp {"message_id":42,"channel":"sms","priority":"otp","enqueued_at":"2026-12-09T02:23:05.000Z"}` |
| lock tick | `SET gw:cron:sched gw-abc-123-4f2a9c11 NX EX 5` |

**Contoh**

```ts
export async function promoteDue(lane: Priority, nowMs: number, deps: Deps) {
  const key = K.delayed(lane);
  const ids = await deps.redis.zrangebyscore(key, '-inf', nowMs, 'LIMIT', 0, 200);
  let moved = 0;
  for (const idStr of ids) {
    const id = Number(idStr);
    const won = await deps.redis.zrem(key, idStr);       // 1 = hak pindah, 0 = sudah dipindah
    if (won !== 1) continue;
    const row = await deps.db.query<{ channel: 'sms' | 'email'; status: string }>(
      'SELECT channel, status FROM messages WHERE id = $1', [id]);
    if (row.rowCount === 0 || row.rows[0].status !== 'queued') continue;
    await deps.redis.lpush(K.lane(lane), JSON.stringify({
      message_id: id, channel: row.rows[0].channel, priority: lane,
      enqueued_at: new Date().toISOString(),
    }));
    moved++;
  }
  if (moved > 0) deps.log.info({ lane, moved }, 'delay promoted');
  return moved;
}
```

```
# 2× dalam 3 dtk, harus LLEN naik 1 saja
redis-cli ZADD gw:delayed:otp 1765243390000 42
sleep 6; gw-sched-tick & gw-sched-tick
redis-cli LLEN gw:q:otp      → (integer) 1
redis-cli ZCARD gw:delayed:otp → (integer) 0
redis-cli ZREM gw:delayed:otp 42 → (integer) 0
```

**Jebakan**

- Skor ZSET = **epoch milidetik sebagai string integer**. Jangan pakai `Date.now()/1000` (float) atau skor detik: `ZRANGEBYSCORE -inf <now_ms>` jadi selalu kosong/terlambat 1000×.
- `ZRANGEBYSCORE` + `ZREM` dua perintah, bukan Lua: tetap aman karena `ZREM` adalah klaim atomik berbasis nilai return. Jangan ganti ke `ZPOPMIN` — `ZPOPMIN` tidak memeriksa skor, item yang belum jatuh tempo ikut terambil.
- Kalau `LPUSH` dan `ZREM` dibalik, item yang gagal `LPUSH` hilang dari ZSET tanpa jejak (tidak ada baris DB yang menandainya) → hanya bisa dipulihkan rekonsiliasi 10 mnt. Pertahankan urutan ZREM → SELECT → LPUSH.

### T-22 — Reaper worker mati + rekonsiliasi 5 menit

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `apps/worker/src/scheduler/reaper.ts` | `reapDeadWorkers()`: `SCAN gw:proc:*` + cek heartbeat + kembalikan item |
| `apps/worker/src/scheduler/reconcile.ts` | `reconcileQueued()`: Postgres `queued` yatim → lane |
| `apps/worker/src/scheduler/tick.ts` | (ubah) tambah reaper tiap 30 dtk, rekonsiliasi tiap 300 dtk + sekali saat start |
| `apps/worker/test/reaper.test.ts` | kill `-9` saat 2 item in-flight → `LLEN gw:proc` = 0, lane +2 |
| `apps/worker/test/reconcile.test.ts` | 2× jalan → tetap 1 item |

**Langkah**

1. Reaper dipanggil tiap 30 dtk dari `tick.ts` (di bawah lock `gw:cron:reaper` TTL 60 dtk).
2. `SCAN 0 MATCH gw:proc:* COUNT 100` (jangan `KEYS`), ulangi sampai cursor `0`. Ambil `wid` dari suffix key.
3. Untuk tiap `wid`: `EXISTS gw:worker:{wid}`. `1` → worker hidup, lewati. `0` → heartbeat kedaluwarsa (>30 dtk tanpa `SET`), worker dianggap mati.
4. Baca isi: `LRANGE gw:proc:{wid} 0 -1`. Kosong → `DEL gw:proc:{wid}` dan selesai (tidak ada yang perlu dikembalikan).
5. Per item (payload string asli): `JSON.parse` → `message_id`, `priority`. Bila parse gagal (payload rusak): `RPOP`? tidak — cukup `LREM gw:proc:{wid} 1 <payload>` dan log `warn`, jangan LPUSH sampah.
6. `LPUSH gw:q:{priority} <payload>` **dulu**, lalu `DEL gw:inflight:{message_id}`, lalu `LREM gw:proc:{wid} 1 <payload>`.
7. Setelah semua item: `DEL gw:proc:{wid}` (key kosong tidak berguna, `SCAN` berikutnya tidak menemukannya).
8. Status DB **tidak** diubah (pesan bisa tetap `status='sending'`). Claim T-20 menerima `status IN ('queued','sending')` → attempt berikutnya `attempts+1`, itu benar: kiriman sebelumnya tidak diketahui hasilnya (at-least-once).
9. Rekonsiliasi: tiap 300 dtk + **sekali saat worker start** (menutup celah Redis restart). SQL Q5 dari `04-ddl.md` §4.
10. Per baris hasil: guard `SET gw:inflight:{id} 1 NX EX 900`. `null` → sudah dipegang worker / baru saja di-enqueue rekonsiliasi sebelumnya → skip (inilah idempotensinya).
11. Guard lolos → `LPUSH gw:q:{priority}` payload `{message_id, channel, priority, enqueued_at}`. Tidak mengubah `updated_at`/status di DB (biar tidak memblokir rekonsiliasi berikutnya; guard Redis-lah yang mencegah dobel dalam 15 mnt).
12. Log hasil kedua job: `{reaped_workers, requeued_items, reconciled}` — dipakai smoke T-26.

**Signature / kontrak**

```ts
export async function reapDeadWorkers(deps: Deps): Promise<{ workers: number; items: number }>;
export async function reconcileQueued(deps: Deps): Promise<{ scanned: number; enqueued: number }>;
```

| Tujuan | Perintah Redis |
|---|---|
| daftar proc list | `SCAN 0 MATCH gw:proc:* COUNT 100` |
| cek hidup | `EXISTS gw:worker:{wid}` |
| baca isi | `LRANGE gw:proc:{wid} 0 -1` |
| kembalikan | `LPUSH gw:q:{priority} <payload>` |
| lepas klaim | `DEL gw:inflight:{message_id}` |
| hapus list | `DEL gw:proc:{wid}` |
| guard rekonsiliasi | `SET gw:inflight:{id} 1 NX EX 900` |

Rekonsiliasi SQL (Q5, index `messages_reconcile_idx`):

```sql
SELECT id, priority, channel
  FROM messages
 WHERE status = 'queued'
   AND updated_at < now() - interval '10 minutes'
 ORDER BY updated_at
 LIMIT 500;
```

**Contoh**

```ts
export async function reapDeadWorkers(deps: Deps) {
  let cursor = '0', workers = 0, items = 0;
  do {
    const [next, keys] = await deps.redis.scan(cursor, 'MATCH', 'gw:proc:*', 'COUNT', 100);
    cursor = next;
    for (const key of keys) {
      const wid = key.slice('gw:proc:'.length);
      if (await deps.redis.exists(K.worker(wid)) === 1) continue;   // masih hidup
      workers++;
      for (const raw of await deps.redis.lrange(key, 0, -1)) {
        let job: QueueItem;
        try { job = JSON.parse(raw); } catch { await deps.redis.lrem(key, 1, raw); continue; }
        await deps.redis.lpush(K.lane(job.priority), raw);          // 1) LPUSH dulu
        await deps.redis.del(K.inflight(job.message_id));           // 2) lepas klaim mati
        await deps.redis.lrem(key, 1, raw);                         // 3) baru lepas proc
        items++;
      }
      await deps.redis.del(key);
    }
  } while (cursor !== '0');
  return { workers, items };
}
```

```
# bukti DoD
redis-cli LRANGE gw:proc/gw-abc-123-4f2a9c11 0 -1   → 2 payload
kill -9 <pid worker>; sleep 35
redis-cli EXISTS gw:worker/gw-abc-123-4f2a9c11       → (integer) 0
sleep 60; redis-cli LLEN gw:q:otp                    → (integer) 2
redis-cli LLEN gw:proc/gw-abc-123-4f2a9c11           → (integer) 0
```

**Jebakan**

- Reaper **wajib** `DEL gw:inflight:{id}`. Tanpa itu, pesan yang dikembalikan ke lane akan dilewati worker (`SET NX` gagal) sampai TTL 900 dtk habis → OTP telat 15 menit.
- Urutan `LPUSH` → `DEL inflight` → `LREM`: kalau `LREM` dijalankan lebih dulu dan proses mati, item hilang dari proc **dan** tidak ada di lane. Duplikat lebih murah daripada hilang.
- Jangan menganggap `EXISTS gw:worker = 0` sebagai bukti tunggal bila heartbeat dipindah ke koneksi blocking: itu bug T-19, bukan alasan menambah grace period. Heartbeat TTL 30 dtk sudah 3× interval 10 dtk — satu miss tidak membuat key hilang.
- Rekonsiliasi hanya menangkap `status='queued'`; pesan yang nyangkut di `status='sending'` (worker mati setelah claim, proc list sudah dihapus manual) tidak akan pernah dipulihkan — itu alasan langkah 8 **tidak** mengubah status DB dan `claims` menerima `sending`.

### T-23 — Rate limit Redis `INCR`+`EXPIRE`: 10 rps, burst 50, fail-closed 503

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `apps/api/src/ratelimit/limit.lua.ts` | isi script Lua (string const, di-`SCRIPT LOAD` saat start) |
| `apps/api/src/ratelimit/guard.ts` | Nest guard `RateLimitGuard`: hitung 2 jendela, 429 + `Retry-After`, fail-closed 503 |
| `apps/api/src/ratelimit/ratelimit.module.ts` | registrasi guard global setelah `AuthGuard` |
| `apps/api/test/ratelimit.test.ts` | 6 kasus (11 req/1 dtk, 51 req/10 dtk, TTL, 503, tanpa INSERT, isolasi per key) |

**Langkah**

1. Urutan middleware: `AuthGuard` (T-07) → `RateLimitGuard` → handler. `key_id` = `api_keys.id` (bukan `app_id`) dari hasil auth.
2. Hitung `s = Math.floor(Date.now()/1000)`, `w = Math.floor(s/10)`.
3. Key: `gw:rl:{key_id}:s:{s}` (limit 10) dan `gw:rl:{key_id}:b:{w}` (limit 50).
4. Satu `EVAL` atomik (2 RTT → 1): `INCR` keduanya, `EXPIRE 2` (jendela detik) dan `EXPIRE 12` (jendela 10 dtk) hanya saat nilai = 1 (hindari `EXPIRE`/request).
5. `s > 10` **atau** `b > 50` → 429 `RATE_LIMITED`, header `Retry-After` = `1` untuk pelanggaran jendela detik, atau `10 - (s % 10)` untuk burst. Clamp 1–10.
6. **Tidak** ada INSERT `messages`, **tidak** ada `audit_events` pada 429. Guard berjalan sebelum handler → otomatis.
7. `EVAL` melempar error (Redis down / `LOADING` / `READONLY`) → **503** `SERVICE_UNAVAILABLE` (fail-closed). Jangan `try/catch` yang meloloskan request.
8. `/health` dan `/ready` **tidak** terkena guard (route tanpa auth, dipanggil monitoring). GET `/v1/messages/{id}` ikut dihitung (spesifikasi §3).
9. `Retry-After` integer, tanpa desimal. Body tetap bentuk envelope error standar (T-08).
10. Log per penolakan: `{key_id, app_id, window:'sec'|'burst', count, retry_after}` — tanpa `X-Api-Key`, tanpa isi pesan.

**Signature / kontrak**

```ts
export interface RateLimitDecision {
  allowed: boolean;
  retryAfterSec?: number;
  window?: 'sec' | 'burst';
  counts: { sec: number; burst: number };
}

export const LIMIT_SCRIPT = `
local s = redis.call('INCR', KEYS[1])
if s == 1 then redis.call('EXPIRE', KEYS[1], tonumber(ARGV[3])) end
local b = redis.call('INCR', KEYS[2])
if b == 1 then redis.call('EXPIRE', KEYS[2], tonumber(ARGV[4])) end
return {s, b}
`;

// EVAL LIMIT_SCRIPT 2 <kunci detik> <kunci burst> <limit_s> <limit_b> <ttl_s> <ttl_b>
```

| Key | Tipe | TTL | Limit |
|---|---|---|---|
| `gw:rl:{key_id}:s:{epoch_dtk}` | string (counter) | 2 dtk | 10 |
| `gw:rl:{key_id}:b:{epoch_dtk/10}` | string (counter) | 12 dtk | 50 |

**Contoh**

```ts
const now = Math.floor(Date.now() / 1000);
const w = Math.floor(now / 10);
const [sec, burst] = (await redis.eval(
  LIMIT_SCRIPT, 2,
  `gw:rl:${keyId}:s:${now}`, `gw:rl:${keyId}:b:${w}`,
  cfg.rateLimit.rps, cfg.rateLimit.burst, 2, 12,
)) as [number, number];

if (sec > cfg.rateLimit.rps) return reject(429, 'RATE_LIMITED', 1);
if (burst > cfg.rateLimit.burst) return reject(429, 'RATE_LIMITED', 10 - (now % 10));
```

```
$ redis-cli --eval /dev/stdin gw:rl:7:s:1765243410 gw:rl:7:b:176524341 , 10 50 2 12
1) (integer) 11
2) (integer) 11

HTTP/1.1 429 Too Many Requests
Retry-After: 1
{"error":{"code":"RATE_LIMITED","message":"rate limit exceeded: 10 req/s, burst 50","request_id":"..."}}

$ redis-cli TTL gw:rl:7:s:1765243410
(integer) 2
```

**Jebakan**

- `INCR` dan `EXPIRE` harus satu `EVAL`; kalau dua round-trip dan proses mati di antaranya, key tanpa TTL = counter permanen → app terkunci selamanya setelah 50 request.
- Jendela burst memakai `floor(epoch/10)`, bukan "10 dtk bergulir". Burst bisa terpakai 2× dalam ~2 dtk di perbatasan jendela (100 request). Diterima: batas keras tetap 10 rps, dan `03-arch.md` §10 menetapkan burst hanya pengaman, bukan kuota.
- Fail-closed wajib. `catch` yang mengembalikan `allowed: true` membuat Redis mati = antrean mati tetapi request tetap diterima → baris `queued` yatim (dan `audit_events` palsu).

### T-24 — CLI admin: `key create/revoke/list`, `dlq list/replay`, `healthcheck`, `worker-healthcheck`

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `apps/api/src/cli/main.ts` | parser argumen (tanpa dependency: `node:util parseArgs`), dispatch subcommand, exit code |
| `apps/api/src/cli/key.ts` | `create`/`revoke`/`list` |
| `apps/api/src/cli/dlq.ts` | `list`/`replay` |
| `apps/api/src/cli/health.ts` | `healthcheck`, `worker-healthcheck` |
| `apps/api/src/cli/hash.ts` | `sha256(pepper ‖ key)` hex (dipakai ulang T-07) |
| `apps/api/test/cli.test.ts` | 5 kasus (plaintext tidak di DB, revoke, replay reset attempts, exit code) |

**Langkah**

1. `main.ts`: `parseArgs({ options, allowPositionals: true, strict: true })`; subcommand pertama = grup (`key`, `dlq`, `healthcheck`, `worker-healthcheck`). Argumen tidak dikenal → usage ke stderr, exit `2`.
2. `key create --app-id --name --pic-name --pic-unit`: bangkitkan `gw_<8 base62>_<32 base62>` via `crypto.randomBytes` + `randomInt` (tanpa modulo bias), hitung `key_hash = sha256(pepper ‖ key)` hex, `INSERT api_keys` (`is_active=true`), audit `key_created` (`message_id NULL`, `actor` = `process.env.GW_OPERATOR ?? 'cli'`, detail `{app_id, name, pic_unit}`).
3. Cetak key plaintext **sekali** ke stdout (`console.log`), semua diagnostik ke stderr. Exit `0`. Unique partial index `api_keys_app_id_active_uq` → error `23505` = "app sudah punya key aktif, revoke dulu" exit `1`.
4. `key revoke --app-id`: `UPDATE api_keys SET is_active=false, revoked_at=now() WHERE app_id=$1 AND is_active RETURNING id`; 0 baris → "tidak ada key aktif" exit `1`; sukses → audit `key_revoked`, exit `0`. Efek ≤ 1 request (lookup per request, tanpa cache).
5. `key list [--app-id]`: `SELECT id, app_id, name, is_active, last_used_at, created_at FROM api_keys ...` → tabel teks (lebar kolom tetap, pemisah 2 spasi). Tidak pernah menyertakan `key_hash`.
6. `dlq list [--limit 50]`: `SELECT id, app_id, channel, priority, attempts, error_code, created_at FROM messages WHERE status='dead_letter' ORDER BY created_at DESC LIMIT $1` (index `messages_dead_letter_idx`).
7. `dlq replay --id <n>`: dalam satu transaksi `UPDATE messages SET status='queued', attempts=0, error_code=NULL, error_detail=NULL, sent_at=NULL, delivered_at=NULL WHERE id=$1 AND status IN ('dead_letter','failed') RETURNING priority, channel`; 0 baris → exit `1` ("bukan dead_letter"); sukses → `INSERT audit_events(event='replayed', actor=operator, detail={priority, prev_attempts})` COMMIT.
8. Setelah COMMIT: `LPUSH gw:q:{priority}` payload `{message_id, channel, priority, enqueued_at}`. Gagal → exit `1` dengan pesan "DB sudah queued, jalankan ulang `--enqueue-only`" (subcommand `dlq replay --id n --enqueue-only` = hanya LPUSH, untuk memulihkan tanpa mengubah DB).
9. `healthcheck`: `GET http://127.0.0.1:3000/health` timeout 3 dtk; `status===200` → exit `0`, selain itu/`ECONNREFUSED` → exit `1`. Dipakai healthcheck container `api`.
10. `worker-healthcheck`: `SCAN 0 MATCH gw:worker:* COUNT 100`; ada ≥ 1 key → exit `0`, tidak ada → exit `1`. Dipakai healthcheck container `worker` (heartbeat ditulis T-19).
11. Semua subcommand: `try/catch` di `main.ts` → pesan satu baris ke stderr + exit `1`; tidak pernah mencetak stack trace penuh (bisa memuat DSN).
12. Dijalankan lewat `docker compose run --rm tools node dist/cli.js <cmd>` (image sama, `profiles: [tools]`), atau `node dist/cli.js` di container `api`.

**Signature / kontrak**

```ts
export interface CliCtx { db: Pool; redis: Redis; cfg: Config; operator: string }

export async function cmdKeyCreate(c: CliCtx, a: { appId: string; name: string; picName: string; picUnit: string }): Promise<number>;
export async function cmdKeyRevoke(c: CliCtx, a: { appId: string }): Promise<number>;
export async function cmdKeyList(c: CliCtx, a: { appId?: string }): Promise<number>;
export async function cmdDlqList(c: CliCtx, a: { limit: number }): Promise<number>;
export async function cmdDlqReplay(c: CliCtx, a: { id: number; enqueueOnly?: boolean }): Promise<number>;
export async function cmdHealthcheck(c: CliCtx): Promise<number>;
export async function cmdWorkerHealthcheck(c: CliCtx): Promise<number>;
```

Exit code: `0` sukses · `1` gagal operasional (tidak ada baris, DB/Redis error, health gagal) · `2` argumen salah.

**Contoh**

```
$ docker compose run --rm tools node dist/cli.js key create \
    --app-id app-otp --name "OTP produksi" --pic-name "Budi" --pic-unit "Vendor A"
gw_7Fq3mA9p_Q2xR8vT1nK5bW0cLdY6hJ4sZ9eU3aM
# ^ hanya sekali; simpan di kanal resmi. Keluaran berikutnya tidak memuat ini.

$ docker compose run --rm tools node dist/cli.js key list
ID  APP_ID   NAME           ACTIVE  LAST_USED_AT
1   app-otp  OTP produksi   t       2026-12-09 02:31:11+07

$ docker compose run --rm tools node dist/cli.js dlq list --limit 3
ID  APP_ID   CH     PRIO  ATT  ERROR_CODE      CREATED_AT
42  app-otp  sms    otp   3    PROVIDER_TIMEOUT 2026-12-09 01:12:04+07

$ docker compose run --rm tools node dist/cli.js dlq replay --id 42
replayed 42 → gw:q:otp (attempts=0)
$ docker compose run --rm tools node dist/cli.js worker-healthcheck; echo $?
1
```

**Jebakan**

- Key plaintext hanya boleh muncul di stdout `key create`. `key list`/log/audit **tidak** boleh memuatnya, dan DB hanya menyimpan `key_hash` (verifikasi: `grep -r 'gw_' pg_dump` nol hasil, `api_keys_key_hash_fmt` menolak bentuk lain).
- `dlq replay` mengosongkan `sent_at`/`delivered_at` + `error_code`: constraint `messages_sent_ck` mengizinkan `sent_at` non-NULL untuk `failed`, tetapi biarkan bersih agar `GET` tidak menampilkan waktu kirim lama setelah replay.
- Jangan menaruh `LPUSH` di dalam transaksi DB: kalau COMMIT gagal setelah LPUSH, worker memproses pesan yang statusnya masih `dead_letter` → claim `rowCount=0` → pesan dibuang diam-diam. Urutan: COMMIT dulu, LPUSH kemudian, dan sediakan `--enqueue-only` untuk memulihkan.

### T-25 — Dokumentasi API untuk client + runbook deploy

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `docs/api.md` | 5 endpoint, contoh `curl` yang benar-benar dijalankan, tabel kode error, contoh 409/429, pola retry client |
| `docs/deploy.md` | urutan `migrate` → `up -d` → smoke check, rollback 1 perintah, daftar env wajib (nama field saja) |
| `docs/provider-sms.md` | (sudah ada dari Sprint 0) rujuk, jangan duplikasi |
| `docs/examples/sms-retry.ts` | contoh integrasi client: polling `GET` + `request_id` sama untuk retry |

**Langkah**

1. `docs/api.md` dibuat dari `05-api-spec.md` **tanpa menyalin isi internal** (tanpa nama tabel, tanpa nama key Redis, tanpa topologi).
2. Setiap endpoint punya blok `curl` yang **dijalankan** terhadap instance dev; tempel output nyata (`202`, `200`, `409`, `429`) apa adanya, termasuk header `Location`/`Retry-After`.
3. Tabel kode error = 17 baris dari `05-api-spec.md` §6, kolom: HTTP, `code`, kapan, aksi client. Tambah 1 kalimat: "jangan parse `message`, pakai `code`".
4. Bagian "pola retry client": kirim ulang dengan `request_id` **sama** → `200` (bukan pesan kedua); `request_id` baru = pesan baru. Contoh kode di `docs/examples/sms-retry.ts` (TypeScript, `fetch`, backoff 1→2→4 dtk, berhenti saat status terminal).
5. Bagian "polling": interval ≥ 2 dtk, berhenti di `delivered`/`failed`/`dead_letter`, untuk OTP berhenti 60 dtk lalu kirim ulang dengan `request_id` baru.
6. Bagian "yang tidak ada di MVP" (webhook, batch, attachment, endpoint daftar pesan) — supaya client tidak menebak.
7. `docs/deploy.md`: prasyarat (Sprint 0 §7 ringkas), variabel env wajib **nama + contoh bentuk tersensor**, tanpa nilai asli.
8. Urutan deploy persis: `sha256sum -c` → `docker load -i images/gw-images-<tag>.tar.gz` → `docker compose run --rm api node dist/cli.js migrate` → `TAG=<tag> docker compose up -d --remove-orphans` → tunggu `GET /ready` 200 maks 60 dtk → `node dist/cli.js worker-healthcheck`.
9. Rollback: `docker load -i images/gw-images-<tag-lama>.tar.gz` lalu `TAG=<tag-lama> docker compose up -d` (image rollback, **bukan** DB) + 1 kalimat tegas: migration tidak di-rollback otomatis. Simpan 2 tar terakhir di `/home/gw/images/`.
10. Smoke check pasca-deploy: `curl /health`, `key list`, kirim 1 SMS ke nomor uji, `GET /v1/messages/{request_id}` sampai `sent`.
11. Daftar alarm manual: `dlq_count > 10`, `/ready != 200` 2 mnt, `gw:q:otp` depth > 100 — beserta perintah `redis-cli`/`curl` untuk memeriksanya.
12. Minta 1 orang non-penulis mengikuti `docs/api.md` dari nol (copy-paste) dan `docs/deploy.md` di VM staging; catat koreksi, baru merge. Commit: `git commit --dry-run` dulu (hook vault memblokir kata terlarang).

**Signature / kontrak**

Struktur `docs/api.md` (heading wajib, urutan tetap):

```
# API Gateway SMS & Email v1
## 0. Autentikasi & header            (X-Api-Key, tanpa Bearer)
## 1. Request id & idempotensi        (UUID v4, 24 jam, 200 vs 202 vs 409)
## 2. Prioritas                        (otp | bulk)
## 3. POST /v1/sms
## 4. POST /v1/email
## 5. GET /v1/messages/{request_id}
## 6. GET /health  ·  GET /ready
## 7. Tabel kode error
## 8. Pola retry & polling client
## 9. Di luar cakupan MVP
```

Struktur `docs/deploy.md`:

```
## 1. Prasyarat          ## 5. Smoke check
## 2. Variabel env       ## 6. Rollback
## 3. Deploy             ## 7. Pemeriksaan manual & alarm
## 4. Migration
```

**Contoh**

```bash
# dijalankan apa adanya, output ditempel ke docs/api.md
curl -sS -i -X POST https://gw.internal.telkomsel.co.id/v1/sms \
  -H 'Content-Type: application/json' -H "X-Api-Key: $GW_KEY" \
  -d '{"request_id":"3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c","to":"+628123456789",
       "message":"Kode OTP Anda 482913. Berlaku 5 menit.","priority":"otp"}'

HTTP/1.1 202 Accepted
Location: /v1/messages/3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c
{"request_id":"3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c","status":"queued",
 "channel":"sms","priority":"otp","created_at":"2026-12-09T02:41:07.412Z"}
```

```bash
# docs/deploy.md — urutan deploy di VM, image dari tar (bukan pull)
TAG=<tag-rilis>
cd /home/gw
sha256sum -c images/gw-images-$TAG.tar.gz.sha256
docker load -i images/gw-images-$TAG.tar.gz
docker compose run --rm api node dist/cli.js migrate      # "0 applied, 6 skipped" bila sudah
TAG=$TAG docker compose up -d --remove-orphans
for i in $(seq 1 30); do
  curl -fsS -o /dev/null https://localhost/ready && break; sleep 2
done
docker compose run --rm tools node dist/cli.js worker-healthcheck || echo "ROLLBACK: docker load images/gw-images-<tag-lama>.tar.gz && TAG=<tag-lama> docker compose up -d"
```

**Jebakan**

- `curl` di dokumentasi harus memakai variabel (`$GW_KEY`) atau placeholder, **jangan** key asli hasil uji. Hook vault memblokir commit berisi kata terlarang, dan key asli di repo = insiden.
- Jangan menulis "provider SMS down = error". Spesifikasi §1 menegaskan request tetap `202 queued`; client yang salah paham akan mengirim ulang dan membuat pesan ganda.
- Rollback image bukan rollback DB. Kalau migration T-27 sudah jalan lalu image lama dihidupkan, kode lama tidak mengenal `audit_daily` (aman, hanya tidak dipakai) — tulis eksplisit supaya tidak ada yang mencoba `DROP TABLE` saat panik.

### T-26 — Smoke test E2E: 2 lane, SMS nyata, email nyata, retry nyata, redaksi log

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `scripts/smoke.ts` | orkestrasi: kirim 2 pesan, poll status, assert, tulis ringkasan |
| `scripts/smoke-stub-provider.ts` | provider HTTP stub lokal: gagal 1× (500) lalu sukses 200 |
| `package.json` | script `"smoke": "node --experimental-strip-types scripts/smoke.ts"` |
| `docs/smoke-YYYYMMDD.md` | hasil run (dibuat oleh script, lalu di-commit) |

**Langkah**

1. Precondition check: `GET /ready` 200 (DB+Redis+worker heartbeat), `worker-healthcheck` exit 0, `dlq_count` sebelum dicatat. Gagal → exit `1` dengan satu baris alasan.
2. Buat `request_id` baru untuk SMS dan email (`crypto.randomUUID()`), `priority='otp'` untuk SMS, `'bulk'` untuk email — memastikan kedua lane terpakai.
3. Kirim keduanya, assert HTTP `202` + `status:"queued"` + header `Location`.
4. Poll `GET /v1/messages/{request_id}` tiap 2 dtk, maks 60 dtk, sampai status terminal. Assert `sent`/`delivered` dan `attempts >= 1`.
5. Fase retry: jalankan `smoke-stub-provider` (port lokal, `providers.sms.active=stub`, endpoint `http://127.0.0.1:8899/sendsms`), set stub gagal 500 pada panggilan pertama. Kirim 1 SMS baru → assert `attempts=2` lalu `sent`, dan `message_attempts` punya 1 baris `retryable` + 1 baris `ok`.
6. Assert `ZADD` terjadi pada fase retry: `ZCARD gw:delayed:otp` sempat ≥ 1 (sampling 5 dtk) atau baca `audit_events.event='retry_scheduled'` — pilih yang deterministik: query audit.
7. Grep log: `docker compose logs --since 15m | grep -F -e "<isi pesan uji>" -e "<nomor uji>"` → harus **0** baris. Juga grep 4 digit terakhir nomor.
8. Assert `audit_events` urutan: `accepted` → `attempt` → `sent` untuk tiap `request_id` (query `detail`/`event`, `ORDER BY created_at`).
9. Tulis `docs/smoke-YYYYMMDD.md`: tabel `request_id | channel | priority | attempts | status | durasi`, hasil grep log, versi image (`docker compose images`), waktu run.
10. Cleanup: kembalikan `providers.sms.active` ke vendor asli, matikan stub, hapus 3 baris `messages` uji? **Tidak** — biarkan (audit); catat id-nya di dokumen.
11. Exit code: `0` semua assert lulus; `1` ada assert gagal (cetak nama assert yang gagal, bukan stack trace).
12. Jalankan di VM (bukan laptop) karena butuh egress ke provider SMS + relay SMTP; jadwalkan sekali di akhir sprint 2 dan sekali sebelum UAT.

**Signature / kontrak**

```ts
interface SmokeCase { name: string; ok: boolean; detail: string }
export async function smoke(cfg: {
  baseUrl: string; apiKey: string; smsTo: string; emailTo: string;
  useStub: boolean; timeoutMs?: number;
}): Promise<SmokeCase[]>;   // exit 1 bila ada ok === false
```

Assert wajib (nama case):

| case | assert |
|---|---|
| `ready` | `GET /ready` → 200 |
| `worker_up` | `worker-healthcheck` → 0 |
| `sms_accepted` | 202, `status=queued`, ada `Location` |
| `email_accepted` | 202, `status=queued` |
| `sms_sent` | status `sent`/`delivered` ≤ 60 dtk |
| `email_sent` | status `sent`/`delivered` ≤ 60 dtk |
| `retry_recorded` | `attempts=2`, 1 baris `retryable` + 1 `ok` |
| `retry_scheduled_audit` | ada `audit_events.event='retry_scheduled'` |
| `log_redacted` | grep isi pesan/nomor = 0 baris |
| `audit_order` | `accepted` sebelum `attempt` sebelum `sent` |

**Contoh**

```ts
// scripts/smoke.ts (inti)
const cases: SmokeCase[] = [];
const rid = randomUUID();
const res = await fetch(`${base}/v1/sms`, {
  method: 'POST',
  headers: { 'content-type': 'application/json', 'x-api-key': key },
  body: JSON.stringify({ request_id: rid, to: smsTo, message: MARKER, priority: 'otp' }),
});
cases.push({ name: 'sms_accepted', ok: res.status === 202, detail: `http=${res.status}` });

let last: any = null;
for (let i = 0; i < 30; i++) {
  await setTimeout(2000);
  last = await (await fetch(`${base}/v1/messages/${rid}`, { headers: { 'x-api-key': key } })).json();
  if (['sent', 'delivered', 'failed', 'dead_letter'].includes(last.status)) break;
}
cases.push({ name: 'sms_sent', ok: ['sent', 'delivered'].includes(last.status), detail: last.status });
```

```bash
pnpm smoke
# SMOKE 2026-12-09T02:55:31Z image=gw/app:9f3c1ab
#  PASS ready                200
#  PASS worker_up            exit=0
#  PASS sms_accepted         http=202
#  PASS email_accepted       http=202
#  PASS sms_sent             sent (4.1s, attempts=1)
#  PASS email_sent           sent (6.8s, attempts=1)
#  PASS retry_recorded       attempts=2 (retryable,ok)
#  PASS retry_scheduled_audit 1 row
#  PASS log_redacted         0 hits for MARKER/+628123456789
#  PASS audit_order          accepted<attempt<sent
# 10/10 passed → docs/smoke-20261209.md
```

**Jebakan**

- Assert "isi pesan tidak ada di log" harus gagal bila **0 log** di-grep (regex kosong selalu lulus). Cek dulu `docker compose logs --since 15m | wc -l` > 0.
- Nomor uji harus berbeda dari nomor yang muncul di dokumentasi/contoh, jika tidak grep log akan "lulus" karena tidak ada yang mengirim ke nomor itu.
- Retry nyata butuh provider yang gagal; jangan mengandalkan mematikan relay SMTP (bisa memicu blokir/antrean relay). Pakai stub pada lane SMS saja (langkah 5) dan kembalikan `providers.sms.active` di `finally` — kalau tidak, deploy berikutnya memakai stub.

### T-27 — `audit_daily` + job purge H-91 (agregasi sebelum DELETE, batch 5.000, VACUUM) + `gw purge`

**File yang dibuat/diubah**

| path | isi singkat |
|---|---|
| `db/migrations/06_audit_daily.sql` | DDL `audit_daily` (dari `04-ddl.md` §6.1) |
| `apps/api/src/jobs/purge.ts` | `runPurge()`: arsip per hari → DELETE batch → VACUUM |
| `apps/api/src/cli/purge.ts` | subcommand `purge [--days 90] [--batch 5000] [--dry-run]` |
| `apps/worker/src/scheduler/tick.ts` | pemicu harian jam `retention.purgeHour` (default 02:00) di bawah lock `gw:cron:purge` |
| `apps/api/test/purge.test.ts` | 12.000 baris umur 91 hari, 2× run, `--dry-run`, baris 89 hari tetap |

**Langkah**

1. Migration `06_audit_daily.sql`: `CREATE TABLE audit_daily (...)` persis `04-ddl.md` §6.1, PK `(day, app_id, channel, status, priority)`, `CHECK (message_count > 0)`, index `audit_daily_day_idx (day DESC)`. Dijalankan lewat runner T-05 (`docker compose run --rm api node dist/cli.js migrate`).
2. `runPurge({days, batch, dryRun})`: cutoff = `now() - interval 'N days'`. Mulai dengan **fase arsip**, bukan DELETE.
3. Fase arsip: cari hari yang belum terarsip di luar retensi:
```sql
SELECT DISTINCT created_at::date AS day
  FROM messages
 WHERE created_at < now() - ($1 || ' days')::interval
   AND created_at::date NOT IN (SELECT day FROM audit_daily)
 ORDER BY 1
 LIMIT 10;
```
4. Untuk tiap `day`: `SET LOCAL TIME ZONE 'Asia/Jakarta'` di transaksi itu, lalu jalankan agregasi (SQL di bawah) dengan `$day` dan `$day + 1 day` sebagai batas. `ON CONFLICT DO NOTHING` = idempoten.
5. Ulangi langkah 3–4 sampai 0 hari (jeda 200 ms antar iterasi). Ini menutup kasus job mati > 1 hari: agregat dibuat per hari, bukan hanya H-91.
6. Fase DELETE (dilewati bila `--dry-run`): loop
```sql
DELETE FROM messages
 WHERE id IN (SELECT id FROM messages
               WHERE created_at < now() - ($1 || ' days')::interval
               ORDER BY created_at LIMIT $2);
```
sampai `rowCount = 0`, jeda 200 ms/iterasi. `message_attempts` + `audit_events` ikut via `ON DELETE CASCADE`.
7. Setelah 0 baris: `VACUUM (ANALYZE) messages; VACUUM (ANALYZE) message_attempts; VACUUM (ANALYZE) audit_events;` — **di luar** transaksi (perintah `VACUUM` ditolak di dalam blok transaksi).
8. `--dry-run`: jalankan fase arsip + hitung `SELECT count(*) FROM messages WHERE created_at < cutoff` + `SELECT count(*) FROM audit_daily WHERE day < cutoff::date`. **Tidak** INSERT, **tidak** DELETE, **tidak** VACUUM.
9. Pemicu harian: `tick.ts` cek `new Date().getHours() === cfg.retention.purgeHour`, sekali per hari (`SET gw:cron:purge:YYYY-MM-DD NX EX 86400`), di bawah lock `gw:cron:purge` TTL 3600. Jam 02:00 lokal → set `TZ=Asia/Jakarta` di container.
10. Log hasil: `{archived_days, archived_rows, deleted_rows, batches, dry_run, duration_ms}`. Audit tidak perlu baris baru (job ini tidak menyentuh `audit_events` selain menghapusnya via cascade) — tapi tulis 1 baris log `warn` bila `deleted_rows > 0 && archived_days === 0` (indikasi ada data dihapus tanpa arsip).
11. `gw purge` manual (T-24 CLI, grup baru): `node dist/cli.js purge [--days 90] [--batch 5000] [--dry-run]`, exit `0` sukses, `1` error DB, `2` argumen salah.
12. Uji: seed 12.000 baris `created_at = now() - interval '91 days'` + 50 baris `'89 days'` → `gw purge` → `audit_daily` terisi dengan total = 12.000, `messages` sisa 50 baris 89 hari; jalankan ulang → `audit_daily` tidak bertambah, `DELETE` = 0 baris.

**Signature / kontrak**

```ts
export interface PurgeOpts { days: number; batch: number; dryRun: boolean }
export interface PurgeResult {
  archivedDays: number; archivedRows: number;
  deletedRows: number; batches: number; dryRun: boolean; durationMs: number;
}
export async function runPurge(db: Pool, opts: PurgeOpts): Promise<PurgeResult>;
```

SQL agregasi persis (satu transaksi per hari):

```sql
SET LOCAL TIME ZONE 'Asia/Jakarta';

INSERT INTO audit_daily (day, app_id, channel, status, priority,
                         message_count, failed_count, dead_letter_count, total_cost)
SELECT date_trunc('day', created_at)::date, app_id, channel, status, priority,
       count(*),
       count(*) FILTER (WHERE status = 'failed'),
       count(*) FILTER (WHERE status = 'dead_letter'),
       sum(cost)
  FROM messages
 WHERE created_at >= $1::date
   AND created_at <  ($1::date + interval '1 day')
 GROUP BY 1,2,3,4,5
    ON CONFLICT (day, app_id, channel, status, priority) DO NOTHING;
```

Urutan wajib dalam satu `runPurge`: **(1) agregasi semua hari di luar retensi → COMMIT → (2) DELETE batch → (3) VACUUM**. Tidak pernah DELETE sebelum langkah 1 untuk hari tersebut selesai.

SQL DELETE (loop sampai 0):

```sql
DELETE FROM messages
 WHERE id IN (
   SELECT id FROM messages
    WHERE created_at < now() - ($1 || ' days')::interval
    ORDER BY created_at
    LIMIT $2
 );
-- $1 = '90', $2 = 5000
```

**Contoh**

```ts
export async function runPurge(db: Pool, o: PurgeOpts): Promise<PurgeResult> {
  const t0 = Date.now();
  let archivedDays = 0, archivedRows = 0, deletedRows = 0, batches = 0;

  // 1) ARSIP dulu — tanpa ini DELETE dilarang
  for (;;) {
    const days = await db.query<{ day: string }>(UNARCHIVED_DAYS_SQL, [String(o.days)]);
    if (days.rowCount === 0) break;
    for (const { day } of days.rows) {
      if (o.dryRun) { archivedDays++; continue; }
      const r = await withTx(db, async (q) => {
        await q.query(`SET LOCAL TIME ZONE 'Asia/Jakarta'`);
        return q.query(AGG_SQL, [day]);
      });
      archivedRows += r.rowCount ?? 0;
      archivedDays++;
    }
    await sleep(200);
  }
  if (o.dryRun) return { archivedDays, archivedRows: 0, deletedRows: 0, batches: 0, dryRun: true, durationMs: Date.now() - t0 };

  // 2) DELETE batch
  for (;;) {
    const r = await db.query(DELETE_SQL, [String(o.days), o.batch]);
    batches++; deletedRows += r.rowCount ?? 0;
    if (!r.rowCount) break;
    await sleep(200);
  }

  // 3) VACUUM — di luar transaksi, autocommit
  await db.query('VACUUM (ANALYZE) messages');
  await db.query('VACUUM (ANALYZE) message_attempts');
  await db.query('VACUUM (ANALYZE) audit_events');

  return { archivedDays, archivedRows, deletedRows, batches, dryRun: false, durationMs: Date.now() - t0 };
}
```

```
$ node dist/cli.js purge --dry-run
{"archivedDays":1,"archivedRows":0,"deletedRows":0,"batches":0,"dryRun":true,"durationMs":412}

$ node dist/cli.js purge
{"archivedDays":1,"archivedRows":37,"deletedRows":12000,"batches":4,"durationMs":3187}

$ psql -c "SELECT count(*) FROM messages WHERE created_at < now() - interval '90 days';"
0
$ psql -c "SELECT sum(message_count) FROM audit_daily;"
12000
$ node dist/cli.js purge          # idempoten
{"archivedDays":0,"archivedRows":0,"deletedRows":0,"batches":1,"durationMs":260}
```

**Jebakan**

- **DELETE sebelum agregasi = data hilang permanen.** Urutan fase (arsip → COMMIT → DELETE) tidak boleh dibalik, dan agregasi harus per hari yang keluar — bukan `now()-90d … now()-91d` sekali jalan, karena job yang terlewat 2 hari akan melewati hari tertua dan menghapusnya tanpa arsip.
- `VACUUM` tidak boleh di dalam `BEGIN … COMMIT` (`ERROR: VACUUM cannot run inside a transaction block`). Jalankan lewat koneksi autocommit setelah loop DELETE selesai; jangan bungkus `runPurge` dalam satu transaksi.
- `date_trunc('day', created_at)::date` mengikuti zona sesi. Tanpa `SET LOCAL TIME ZONE 'Asia/Jakarta'`, batas hari bergeser 7 jam dan `audit_daily.day` bisa berbeda dari `purgeHour` 02:00 lokal → agregat terpecah ke dua hari. Set zona di transaksi yang sama dengan `INSERT`, dan pastikan `TZ=Asia/Jakarta` di container `worker`.

---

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
| R1 | Mesin build tidak punya internet/proxy ke registry npm publik | Blokir T-01/T-17/T-18, mundur 2–3 hari | Sprint 0 wajib `npm view` paket inti dari mesin build sebelum sprint 1; kalau tidak bisa, ajukan proxy/mirror sementara (lead time 2 hari) atau pakai `pg`+`http`+`net` native |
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
| Swagger UI / OpenAPI generator | `docs/api.md` (T-25) cukup; UI butuh paket tambahan yang menambah ukuran image tanpa dipakai |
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

### Image & rilis (tanpa registry)

Registry internal **tidak tersedia** — rencana `docker pull`/`push` dibatalkan. Rilis = file tar.

- [ ] Mesin build punya internet (atau proxy korporat) dan Docker aktif → `docker pull node:20-bookworm-slim` sukses.
- [ ] Paket npm inti resolve dari registry default di mesin build: `fastify`, `@nestjs/*`, `pg`, `ioredis`, `zod`, `pino`, `nodemailer`, `vitest` → `npm view <pkg> version` sukses.
- [ ] Base image tersedia di mesin build: `node:20-bookworm-slim`, `nginx:1.24`, `redis:7-alpine` → `docker images` menampilkan ketiganya (untuk `docker save`).
- [ ] Ukuran tar rilis terukur (`ls -lh dist/gw-images-*.tar.gz`) dan disk VM cukup: minimal 3× ukuran tar (2 rilis lama + 1 baru).
- [ ] Rute transfer ke VM jelas: `scp` langsung, atau jump host/FTP internal. Diuji 1× dengan file dummy 200 MB + `sha256sum` cocok di kedua sisi.
- [ ] User `deploy` di VM masuk grup `docker`; `docker load` dan `docker compose up -d` bisa tanpa sudo.
- [ ] Salinan tar rilis tersimpan di share internal (bukan hanya laptop) untuk rollback jangka panjang.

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
- [ ] Jenkins/Drone lokal punya agent yang bisa `docker build` + `docker save` (akses internet/proxy untuk paket npm); tidak butuh credential registry.
- [ ] `.gitignore` memuat `.env`, `*.pem`, `dist/`.
- [ ] Pre-commit hook vault diuji 1× commit kosong → lulus.
- [ ] `docs/` siap: `provider-sms.md`, `deploy.md`, `api.md` (kosong boleh, struktur ada).

### Kesepakatan tim

- [ ] Konvensi commit + format pesan, target test integrasi (daftar kasus wajib di §2, bukan angka coverage).
- [ ] Jam standup, jadwal review PR (maks 4 jam balasan), definisi "blocked" → eskalasi ≤1 hari.
- [ ] Gate approval: siapa yang tanda tangan Gate 1 & Gate 2.
- [ ] Rencana UAT: daftar app client, PIC, jadwal minggu 5, kanal bug.
