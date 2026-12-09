# 04 — DDL: SMS & SMTP Gateway MVP 1.0

| Field | Isi |
|---|---|
| Target | PostgreSQL **instance existing tim** — database `gwdb`, schema `gw` |
| Versi minimum | PostgreSQL **13** (pakai `gen_random_uuid()` built-in) |
| Extension | **Tidak ada.** Tanpa pgcrypto, tanpa uuid-ossp, tanpa pg_partman |
| Volume | ~50 baris `messages`/hari → ~4.500 baris/90 hari |
| Migration | File SQL bernomor, dijalankan job CLI (`gw.schema_migrations`), bukan auto saat start |

## 0. Asumsi & grant

```sql
-- dijalankan tim DB existing, SEKALI (bukan oleh gateway)
CREATE DATABASE gwdb;
CREATE ROLE gw_app LOGIN;                       -- kredensial diserahkan ke tim gateway
CREATE SCHEMA gw AUTHORIZATION gw_app;
GRANT CONNECT ON DATABASE gwdb TO gw_app;
ALTER ROLE gw_app SET search_path = gw, public;
-- gateway butuh DDL di schema gw saja (untuk migration). Bila tim DB menolak:
-- tim DB menjalankan file DDL ini manual, lalu:
--   REVOKE CREATE ON SCHEMA gw FROM gw_app;   -- gateway jadi DML-only
```

`search_path` di-set per role supaya nama tabel di kode cukup `messages`, bukan `gw.messages`.
Semua DDL di bawah memakai nama tanpa schema karena dijalankan sebagai `gw_app`.

**UUID:** `gen_random_uuid()` built-in sejak PG 13. Bila instance ternyata PG ≤ 12 → ganti `DEFAULT gen_random_uuid()` dengan `DEFAULT uuid_generate_v4()` (butuh `uuid-ossp`) **atau** kirim UUID dari aplikasi (Node `crypto.randomUUID()`) dan hapus DEFAULT. Opsi kedua lebih disukai: tidak ada extension sama sekali.

## 1. Tipe & domain

Pakai `CHECK` constraint, **bukan** `CREATE TYPE ... AS ENUM`:

| | CHECK | ENUM |
|---|---|---|
| Tambah nilai baru | `ALTER TABLE ... DROP/ADD CONSTRAINT` (singkat, tabel kecil) | `ALTER TYPE ... ADD VALUE` (tidak bisa di dalam transaksi di PG < 12) |
| Hapus/urutkan nilai | mudah | sulit |
| Biaya | +4–8 byte/baris, validasi saat write | 4 byte |
| Perbandingan di query | teks biasa | butuh cast |

Pada 4.500 baris, biaya CHECK tidak terukur. ENUM mengunci kita pada urutan dan menyulitkan migration. **Pilih CHECK.**

## 2. DDL lengkap

```sql
-- ============================================================
-- 00_bootstrap.sql
-- ============================================================
SET search_path = gw, public;

CREATE TABLE IF NOT EXISTS schema_migrations (
  version      text        PRIMARY KEY,
  applied_at   timestamptz NOT NULL DEFAULT now()
);

-- ============================================================
-- 01_api_keys.sql
-- ============================================================
CREATE TABLE api_keys (
  id            bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  app_id        text        NOT NULL,
  name          text        NOT NULL,
  key_hash      char(64)    NOT NULL,          -- SHA-256 hex
  pic_name      text        NOT NULL,
  pic_unit      text        NOT NULL,
  is_active     boolean     NOT NULL DEFAULT true,
  created_at    timestamptz NOT NULL DEFAULT now(),
  revoked_at    timestamptz NULL,
  last_used_at  timestamptz NULL,

  CONSTRAINT api_keys_app_id_fmt   CHECK (app_id ~ '^[a-z0-9][a-z0-9._-]{1,62}$'),
  CONSTRAINT api_keys_key_hash_fmt CHECK (key_hash ~ '^[0-9a-f]{64}$'),
  CONSTRAINT api_keys_name_len    CHECK (char_length(name) BETWEEN 1 AND 120),
  CONSTRAINT api_keys_pic_len     CHECK (char_length(pic_name) BETWEEN 1 AND 120
                                          AND char_length(pic_unit) BETWEEN 1 AND 120),
  CONSTRAINT api_keys_revoked_ck  CHECK ((is_active AND revoked_at IS NULL)
                                      OR (NOT is_active))
);

-- 1 app = 1 key aktif. Rotasi = buat baris baru (name beda) lalu revoke lama.
CREATE UNIQUE INDEX api_keys_app_id_active_uq
  ON api_keys (app_id) WHERE is_active;
-- Lookup per request: 1 index probe.
CREATE UNIQUE INDEX api_keys_key_hash_uq
  ON api_keys (key_hash);

-- ============================================================
-- 02_messages.sql
-- ============================================================
CREATE TABLE messages (
  id                  bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  app_id              text        NOT NULL,               -- dari api_keys, BUKAN body
  request_id          uuid        NOT NULL,               -- dari client
  channel             text        NOT NULL,
  priority            text        NOT NULL DEFAULT 'bulk',
  recipient           text        NOT NULL,               -- asli; disamarkan saat respons API
  subject             text        NULL,
  body_redacted       text        NULL,                   -- NULL untuk OTP / isi terredaksi
  body_len            integer     NOT NULL,
  body_hash           char(64)    NOT NULL,               -- SHA-256 isi asli (untuk idempotency)
  status              text        NOT NULL DEFAULT 'queued',
  attempts            smallint    NOT NULL DEFAULT 0,
  provider_name       text        NULL,
  provider_message_id text        NULL,
  error_code          text        NULL,
  error_detail        text        NULL,                   -- respons provider, sudah disaring
  cost                numeric(14,4) NULL,                 -- NULL bila provider tak memberi biaya
  currency            char(3)     NULL,
  created_at          timestamptz NOT NULL DEFAULT now(),
  updated_at          timestamptz NOT NULL DEFAULT now(),
  sent_at             timestamptz NULL,
  delivered_at        timestamptz NULL,

  CONSTRAINT messages_request_uq       UNIQUE (app_id, request_id),
  CONSTRAINT messages_channel_ck       CHECK (channel IN ('sms','email')),
  CONSTRAINT messages_priority_ck      CHECK (priority IN ('otp','bulk')),
  CONSTRAINT messages_status_ck        CHECK (status IN
    ('queued','sending','sent','delivered','failed','dead_letter')),
  CONSTRAINT messages_attempts_ck      CHECK (attempts BETWEEN 0 AND 3),
  CONSTRAINT messages_body_len_ck      CHECK (body_len BETWEEN 0 AND 1048576),
  CONSTRAINT messages_currency_ck      CHECK (currency IS NULL
                                          OR currency ~ '^[A-Z]{3}$'),
  CONSTRAINT messages_cost_ck          CHECK (cost IS NULL OR cost >= 0),
  -- email wajib subject; sms tidak boleh punya subject
  CONSTRAINT messages_subject_ck       CHECK (
    (channel = 'email' AND subject IS NOT NULL AND char_length(subject) BETWEEN 1 AND 255)
    OR (channel = 'sms' AND subject IS NULL)),
  -- status terminal wajib punya jejak waktu yang sesuai
  CONSTRAINT messages_delivered_ck     CHECK (delivered_at IS NULL OR status = 'delivered'),
  CONSTRAINT messages_sent_ck          CHECK (sent_at IS NULL OR status IN
                                          ('sent','delivered','failed','dead_letter')),
  -- error wajib ada bila gagal
  CONSTRAINT messages_failed_ck        CHECK (
    status NOT IN ('failed','dead_letter') OR error_code IS NOT NULL)
);
-- Catatan: status internal 'sending' ada untuk mencegah dobel-klaim oleh 2 worker.
-- API TIDAK pernah mengembalikan 'sending'; dipetakan ke 'queued' di lapisan HTTP.
-- Catatan: `recipient` disimpan ASLI (bukan tersamarkan) karena audit butuh tujuan
-- sebenarnya; penyamaran dilakukan saat serialisasi respons API, bukan di DB.

CREATE INDEX messages_status_created_idx
  ON messages (status, created_at);
CREATE INDEX messages_app_created_idx
  ON messages (app_id, created_at DESC);
CREATE INDEX messages_created_idx
  ON messages (created_at);                       -- job purge 90 hari
CREATE INDEX messages_dead_letter_idx
  ON messages (created_at DESC) WHERE status = 'dead_letter';
CREATE INDEX messages_reconcile_idx
  ON messages (updated_at) WHERE status = 'queued';   -- job rekonsiliasi Redis
```

```sql
-- ============================================================
-- 03_message_attempts.sql
-- ============================================================
CREATE TABLE message_attempts (
  id                        bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  message_id                bigint      NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
  attempt_no                smallint    NOT NULL,
  status                    text        NOT NULL,
  provider_response_redacted text       NULL,
  started_at                timestamptz NOT NULL DEFAULT now(),
  finished_at               timestamptz NULL,

  CONSTRAINT attempts_no_uq      UNIQUE (message_id, attempt_no),
  CONSTRAINT attempts_no_ck      CHECK (attempt_no BETWEEN 1 AND 3),
  CONSTRAINT attempts_status_ck  CHECK (status IN ('sending','ok','retryable','permanent')),
  CONSTRAINT attempts_finish_ck  CHECK (
    (status = 'sending' AND finished_at IS NULL)
    OR (status <> 'sending' AND finished_at IS NOT NULL))
);

-- Riwayat percobaan satu pesan (untuk GET status + audit).
CREATE INDEX message_attempts_msg_idx
  ON message_attempts (message_id, attempt_no);
-- Purge: baris yatim karena ON DELETE CASCADE ikut terhapus oleh job delete messages.
```

```sql
-- ============================================================
-- 04_audit_events.sql
-- ============================================================
CREATE TABLE audit_events (
  id          bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  message_id  bigint      NULL REFERENCES messages(id) ON DELETE CASCADE,
  event       text        NOT NULL,
  actor       text        NOT NULL,               -- app_id, 'system', atau operator CLI
  detail      jsonb       NOT NULL DEFAULT '{}'::jsonb,
  created_at  timestamptz NOT NULL DEFAULT now(),

  CONSTRAINT audit_event_ck CHECK (event IN
    ('accepted','attempt','sent','delivered','failed','retry_scheduled',
     'dead_letter','replayed','duplicate_suspected','key_created','key_revoked')),
  CONSTRAINT audit_actor_len CHECK (char_length(actor) BETWEEN 1 AND 120)
);

CREATE INDEX audit_events_msg_idx     ON audit_events (message_id, created_at);
CREATE INDEX audit_events_created_idx ON audit_events (created_at);   -- purge
CREATE INDEX audit_events_event_idx   ON audit_events (event, created_at DESC);

-- Catatan: key_created / key_revoked memakai message_id = NULL (event level app).
-- detail untuk event OTP TIDAK memuat isi pesan: maksimal {"len":6,"sha256":".."}.
```

```sql
-- ============================================================
-- 05_touch_updated_at.sql
-- ============================================================
CREATE OR REPLACE FUNCTION touch_updated_at() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  NEW.updated_at := now();
  RETURN NEW;
END $$;

CREATE TRIGGER messages_touch_updated_at
  BEFORE UPDATE ON messages
  FOR EACH ROW EXECUTE FUNCTION touch_updated_at();
```

`updated_at` via trigger (bukan disiplin kode) supaya status `sending → queued` yang ditulis scheduler ikut ter-update. Biaya: 1 function call/UPDATE, tak terukur pada 50 baris/hari.

### 3. `rate_limit_counters` — TIDAK dibuat

**Keputusan: cukup Redis. Tidak ada tabel `rate_limit_counters`.**

| | Tabel Postgres | Redis (dipilih) |
|---|---|---|
| Operasi | `INSERT ... ON CONFLICT DO UPDATE RETURNING` tiap request + cleanup | `INCR` + `EXPIRE` (pipeline, ~0,1 ms) |
| Beban tulis | 10 req/dtk × 86.400 = 864.000 UPSERT/hari pada kapasitas 10 req/dtk; pada beban nyata 50/hari tetap 1 UPSERT/request ke DB **existing milik tim lain** | 2 INCR/request, in-memory |
| Kunci waktu | butuh `date_trunc` + cleanup job | TTL otomatis |
| Isolasi kegagalan | DB lambat = rate limit lambat = seluruh API lambat | Redis mati = `INCR` gagal |
| Konsistensi antar instans | kuat | cukup (1 VM, 1 proses api) |
| Kehilangan saat restart | tidak ada | counter 1 detik hilang → burst sesaat |

Alasan utama: rate limit adalah **data sementara berumur ≤ 12 detik**. Menyimpannya di DB yang dipakai bersama tim lain menambah 1 round-trip ke jalur kritis dan membebani instance yang bukan milik kita — untuk data yang nilainya nol setelah 12 detik.

Konsekuensi yang diterima:
- Redis restart → counter reset → dalam detik itu satu app bisa burst melebihi limit. Dampak: ≤ 50 pesan ekstra. Diterima (provider tidak akan down karena 50 pesan).
- **Fail-closed** wajib: bila `INCR` error (Redis down), kembalikan **503 `SERVICE_UNAVAILABLE`**, jangan loloskan request. Redis down juga berarti antrean mati, jadi meloloskan request hanya membuat baris `queued` yatim.
- Rekap harian pemakaian (kalau nanti dibutuhkan untuk billing) = query agregat `messages`, bukan tabel counter. Sudah ada index `messages_app_created_idx`.

Kalau suatu saat butuh kuota **bulanan** (bukan per detik): tambahkan tabel `app_quotas` (bukan `rate_limit_counters`), di-update 1×/hari oleh job agregasi — bukan di jalur request.

## 4. Query utama + index penutup

| # | Query | Frekuensi | Index |
|---|---|---|---|
| Q1 | `SELECT id, app_id, is_active FROM api_keys WHERE key_hash=$1` | tiap request | `api_keys_key_hash_uq` (unique, 1 probe) |
| Q2 | `SELECT ... FROM messages WHERE app_id=$1 AND request_id=$2` | tiap request (idempotency + GET status) | `messages_request_uq` (unique) |
| Q3 | `INSERT INTO messages (...)` | tiap request | — (identity) |
| Q4 | `SELECT count(*) FROM messages WHERE status='dead_letter'` | tiap `/health` (≤ 1×/10 dtk, di-cache 5 dtk) | `messages_dead_letter_idx` (partial; count via index-only scan) |
| Q5 | `SELECT id, priority FROM messages WHERE status='queued' AND updated_at < now()-interval '10 minutes' LIMIT 500` | tiap 5 mnt (rekonsiliasi) | `messages_reconcile_idx` (partial `status='queued'`) |
| Q6 | `SELECT ... FROM messages WHERE status IN ('queued','sending') AND created_at > now()-interval '1 day' ORDER BY created_at DESC LIMIT 100` | manual/diagnosa | `messages_status_created_idx` |
| Q7 | `DELETE FROM messages WHERE id IN (SELECT id FROM messages WHERE created_at < $cutoff ORDER BY created_at LIMIT 5000)` (loop) | 1×/hari | `messages_created_idx` |
| Q8 | `SELECT ... FROM message_attempts WHERE message_id=$1 ORDER BY attempt_no` | tiap GET status | `message_attempts_msg_idx` |
| Q9 | `SELECT ... FROM messages WHERE app_id=$1 AND created_at >= $d ORDER BY created_at DESC LIMIT 50` | manual/audit | `messages_app_created_idx` |
| Q10 | `SELECT count(*) FROM messages WHERE status='dead_letter'` sudah Q4; daftar DLQ → `messages_dead_letter_idx` | CLI DLQ | idem |
| Q11 | `SELECT ... FROM audit_events WHERE message_id=$1 ORDER BY created_at` | audit CLI | `audit_events_msg_idx` |
| Q12 | `UPDATE messages SET status='sending', attempts=attempts+1 WHERE id=$1 AND status IN ('queued','sending') RETURNING attempts` | per attempt | PK |

Catatan indeks:
- **Tidak** ada index pada `recipient`. Query per nomor tujuan tidak ada di API maupun CLI MVP; menambahkannya = biaya tulis tanpa pemakai.
- **Tidak** ada index pada `provider_message_id`. Dipakai hanya untuk diagnosa manual (seq scan 4.500 baris = < 5 ms).
- `status` sengaja tidak di-index tunggal; semua query memakai `(status, created_at)` atau partial index — index tunggal `status` hanya 6 nilai, tidak selektif.

## 5. Ukuran & pertumbuhan

| Tabel | Baris/hari | Baris/90 hari | Rata-rata baris | Total 90 hari |
|---|---|---|---|---|
| `messages` | 55 | ~4.950 | ~700 B | ~3,5 MB |
| `message_attempts` | 55–120 | ~8.000 | ~250 B | ~2 MB |
| `audit_events` | 150–250 | ~18.000 | ~200 B | ~3,6 MB |
| `api_keys` | ~0 | ≤ 20 | ~250 B | ~5 KB |
| **Total + index** | | | | **< 25 MB** |

25 MB untuk 90 hari. Ini angka yang menentukan semua keputusan retensi di bawah: **partisi tidak sepadan**.

## 6. Strategi purge 90 hari

Tiga opsi:

| Opsi | Cara | Cocok bila | Masalah di sini |
|---|---|---|---|
| **A. `DELETE` bertahap + index `created_at`** | Job harian 02:00, loop `DELETE ... WHERE created_at < cutoff LIMIT 5000` sampai 0, lalu `VACUUM (ANALYZE)` | < 1 juta baris, tanpa dependency | Tidak ada. 5.000 baris/iterasi = 1 iterasi/hari |
| B. Partisi bulanan (`RANGE (created_at)`) | `DROP PARTITION` | > 1 juta baris/bulan, butuh `pg_partman` atau DDL otomatis | Butuh DDL rutin (gateway mungkin DML-only), FK dari `message_attempts`/`audit_events` ke tabel terpartisi (didukung PG 12+, tapi menambah kompleksitas), dan tim DB harus ikut campur tiap bulan. Untuk 4.950 baris: tidak sepadan |
| C. `DELETE` massal tanpa batch | 1 `DELETE` besar | data kecil, downtime boleh | Lock lama + WAL spike pada DB **bersama** → mengganggu aplikasi lain tim. Ditolak |

**Dipilih: A.** Konkret:

```sql
-- dijalankan CLI/scheduler, 1×/hari 02:00 lokal, cutoff dari config retention.auditDays
-- loop sampai affected_rows = 0, jeda 200 ms antar iterasi
DELETE FROM messages
 WHERE id IN (
   SELECT id FROM messages
    WHERE created_at < now() - ($1 || ' days')::interval
    ORDER BY created_at
    LIMIT 5000
 );
-- message_attempts & audit_events ikut terhapus via ON DELETE CASCADE.
-- Setelah 0 baris:
VACUUM (ANALYZE) messages;
VACUUM (ANALYZE) message_attempts;
VACUUM (ANALYZE) audit_events;
```

| Detail | Nilai | Alasan |
|---|---|---|
| Batch | 5.000 baris | < 10 MB WAL/batch, lock < 50 ms. Total data/hari hanya 55 baris → 1 batch selalu cukup |
| Jam | 02:00 lokal | Di luar jam kerja; bisa diubah di config |
| `VACUUM` | wajib setelah purge | Tanpa vacuum, bloat menumpuk (DELETE tidak mengembalikan ruang ke OS, hanya ke halaman beku) |
| `autovacuum` | biarkan default | Tabel kecil; jangan naikkan `vacuum_cost_limit` di DB bersama |
| Arsip sebelum hapus | **WAJIB (diputuskan user 2026-12-08)**: job yang sama menulis agregat ke `audit_daily` SEBELUM `DELETE`. Lihat §6.1 |

### 6.1 Arsip agregat harian — `audit_daily` (WAJIB)

Keputusan user: data mentah dihapus setelah 90 hari, tapi ringkasan harian **disimpan permanen**.

```sql
-- 06_audit_daily.sql
CREATE TABLE audit_daily (
  day             date        NOT NULL,
  app_id          text        NOT NULL,
  channel         text        NOT NULL,
  status          text        NOT NULL,
  priority        text        NOT NULL,
  message_count   integer     NOT NULL,
  failed_count    integer     NOT NULL DEFAULT 0,
  dead_letter_count integer   NOT NULL DEFAULT 0,
  total_cost      numeric(14,4) NULL,
  created_at      timestamptz NOT NULL DEFAULT now(),

  CONSTRAINT audit_daily_pk PRIMARY KEY (day, app_id, channel, status, priority),
  CONSTRAINT audit_daily_channel_ck CHECK (channel IN ('sms','email')),
  CONSTRAINT audit_daily_count_ck   CHECK (message_count > 0)
);

CREATE INDEX audit_daily_day_idx ON audit_daily (day DESC);
```

Urutan job purge (satu transaksi per batch):

```sql
-- 1) agregasi H-91 (hanya hari yang akan dihapus), idempoten
INSERT INTO audit_daily (day, app_id, channel, status, priority,
                         message_count, failed_count, dead_letter_count, total_cost)
SELECT date_trunc('day', created_at)::date, app_id, channel, status, priority,
       count(*),
       count(*) FILTER (WHERE status = 'failed'),
       count(*) FILTER (WHERE status = 'dead_letter'),
       sum(cost)
  FROM messages
 WHERE created_at <  now() - interval '90 days'
   AND created_at >= now() - interval '91 days'
 GROUP BY 1,2,3,4,5
    ON CONFLICT (day, app_id, channel, status, priority) DO NOTHING;   -- idempoten

-- 2) baru hapus batch-nya (DELETE bertahap 5.000 seperti §6)
```

`DO NOTHING` membuat job aman dijalankan dua kali. Agregasi dilakukan **per hari yang keluar**,
bukan seluruh tabel, supaya tetap ringan.

Ukuran: ~10 app × 2 channel × 5 status × 2 priority = maks 200 baris/hari,
realistis < 20 baris/hari. Setahun < 8.000 baris. Tidak perlu purge.

**Yang hilang dari arsip:** detail per pesan (`recipient`, `request_id`, `error_code`).
Kalau compliance nanti minta itu, arsip harus disimpan sebagai dump, bukan tabel agregat.

| Detail | Nilai |
|---|---|
| Retensi `audit_daily` | selamanya (agregat, < 8.000 baris/tahun) |
| Retensi `schema_migrations` | selamanya | Puluhan baris |

Idempoten: job aman dijalankan 2× (DELETE kedua = 0 baris). Kalau job mati di tengah, sisa baris dipurge besok — tidak ada state.

## 7. Aturan tulis (kontrak aplikasi)

| Aturan | Alasan |
|---|---|
| `app_id` di `messages` **selalu** dari baris `api_keys`, tidak pernah dari body request | US-03 (cegah spoofing identitas) |
| `request_id` divalidasi UUID v4 di aplikasi sebelum INSERT | CHECK `uuid` hanya memvalidasi bentuk UUID apa pun, bukan versi; validasi versi di app |
| `body_hash` = SHA-256 isi asli (SMS: `message`, email: `subject‖body‖body_html`) | Deteksi `IDEMPOTENCY_CONFLICT` (US-04). Disimpan di `messages` sebagai fallback bila key Redis idempotency hilang |
| `body_redacted` **NULL** bila pesan terdeteksi OTP atau `priority='otp'`; selain itu isi asli | US-07: OTP hanya disimpan panjang + hash |
| `recipient` asli di DB, disamarkan di respons (`+62812****7890`) | Auditor butuh tujuan sebenarnya; API tidak boleh membocorkannya ke app lain (sudah dicegah `app_id` di WHERE) |
| `cost`/`currency` **NULL** bila provider tidak memberi biaya (bukan 0) | US-07 |
| `attempts` hanya naik di `UPDATE ... WHERE id=$1 AND status IN ('queued','sending')` — cek `RETURNING attempts` untuk tahu ini attempt ke berapa | Cegah 2 worker menaikkan `attempts` untuk pesan yang sama (klaim atomik) |
| `status='sending'` tidak pernah keluar dari API | Status kanonik PRD hanya 5; `sending` internal |
| `error_detail` = respons provider setelah disaring (regex hapus `Authorization`, `X-Api-Key`, `api_key=`, `key=`), maks 2.000 char | US-13 |
| Tidak ada `UPDATE`/`DELETE` manual pada `messages` kecuali: worker (status), CLI replay (status+attempts), job purge | Jejak audit |
| Semua waktu `timestamptz` (bukan `timestamp`) | Server & DB beda zona; `timestamptz` menyimpan UTC |

## 8. Verifikasi setelah migration

```sql
-- 1. semua tabel ada
SELECT tablename FROM pg_tables WHERE schemaname='gw' ORDER BY 1;
-- harapan: api_keys, audit_events, message_attempts, messages, schema_migrations

-- 2. constraint menolak status liar
INSERT INTO messages (app_id,request_id,channel,priority,recipient,body_len,body_hash)
VALUES ('x',gen_random_uuid(),'sms','urgent','+628123456789',5,repeat('a',64));
-- harapan: ERROR ... messages_priority_ck

-- 3. unique idempotency
-- (2× INSERT dengan app_id+request_id sama) → ERROR ... messages_request_uq

-- 4. index terpakai untuk Q2
EXPLAIN SELECT id,status FROM messages WHERE app_id='x' AND request_id=gen_random_uuid();
-- harapan: Index Scan menggunakan messages_request_uq
```
