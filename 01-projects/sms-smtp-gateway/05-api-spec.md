# 05 — API Spec: SMS & SMTP Gateway MVP 1.0

| Field | Isi |
|---|---|
| Base URL internal | `https://gw.internal.telkomsel.co.id` (via nginx, TLS internal) |
| Versi | `/v1` |
| Format | `application/json; charset=utf-8`, respons selalu JSON |
| Auth | header **`X-Api-Key`** (satu key = satu app) |
| Batas body | 2 MB (ditolak nginx sebelum masuk app: `413`) |
| Timeout server | 10 dtk (client disarankan 15 dtk) |

## 0. Konvensi

### 0.1 Header auth

```
X-Api-Key: gw_7Fq2LmXa_9dK3pQzR8sT1vW4yB6nC0eH5jU2gA7kM
```

- Nama header: `X-Api-Key`. Tidak ada skema `Bearer`, tidak ada header kedua.
- Key diberikan tim platform lewat kanal resmi, **ditampilkan sekali** saat dibuat. Gateway hanya menyimpan hash-nya.
- Key bocor/berakhir → minta revoke; key lama mati ≤ 1 detik setelah revoke (lookup per request, tanpa cache).
- Jangan taruh key di URL, query string, atau repo. Key di query **tidak** dibaca gateway (selalu 401).

### 0.2 `request_id`

- **Wajib** dikirim client, format **UUID v4** (36 char, contoh `3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c`).
- Bukan UUID v4 → `400 INVALID_REQUEST_ID`.
- Unik **per app**, berlaku **24 jam**. Kirim ulang id yang sama + body identik → `200` (bukan `202`), tidak ada pesan kedua.
- Id yang sama + body beda → `409 IDEMPOTENCY_CONFLICT`. Body pembanding = `to` + isi (`message`, atau `subject`+`body`+`body_html`) + `priority`.
- Id yang sama dari app lain = request baru (scope = `app_id` + `request_id`).
- Saran: pakai UUID v4 sekali per pesan, simpan di sisi client bila butuh retry.

### 0.3 `priority`

Dikirim di **body** (bukan header, bukan query), nilai string: `"otp"` atau `"bulk"`.

| Nilai | Lane | Kapan dipakai |
|---|---|---|
| `"otp"` | `gw:q:otp` — selalu didahulukan | Kode verifikasi / transaksional mendesak |
| `"bulk"` | `gw:q:bulk` | Default. Field tidak dikirim = `bulk` |

Nilai lain → `400 INVALID_PRIORITY`. `priority` adalah bagian dari hash idempotency: kirim ulang id sama dengan `priority` beda = `409`.

### 0.4 Bentuk respons & error

Sukses: field sesuai endpoint. Error: **selalu** bentuk ini, tanpa field tambahan:

```json
{
  "error": {
    "code": "INVALID_DESTINATION",
    "message": "recipient must be E.164, e.g. +628123456789",
    "request_id": "3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c"
  }
}
```

`request_id` di error = nilai dari body bila berhasil diparse, selain itu `null`. `message` untuk manusia; **jangan** di-parse program — pakai `code`.

---

## 1. `POST /v1/sms`

Kirim satu SMS. Enqueue saja, bukan kirim sinkron.

### Request

Header: `Content-Type: application/json`, `X-Api-Key: <key>`

| Field | Tipe | Wajib | Aturan |
|---|---|---|---|
| `request_id` | string (uuid v4) | **ya** | lihat §0.2 |
| `to` | string | **ya** | E.164: `^\+[1-9]\d{7,14}$` (8–15 digit, tanpa spasi/strip) |
| `message` | string | **ya** | 1–1600 karakter (UTF-8, dihitung per code point). `\n` diizinkan |
| `priority` | string | tidak | `"otp"` \| `"bulk"`, default `"bulk"` |

Field tak dikenal → `400 UNKNOWN_FIELD` (strict, cegah salah tulis `Priority`).

```json
{
  "request_id": "3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c",
  "to": "+628123456789",
  "message": "Kode OTP Anda 482913. Berlaku 5 menit.",
  "priority": "otp"
}
```

### Response `202 Accepted` (request baru)

```json
{
  "request_id": "3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c",
  "status": "queued",
  "channel": "sms",
  "priority": "otp",
  "created_at": "2026-12-08T10:15:00.412Z"
}
```

Header respons: `Location: /v1/messages/3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c`, `Retry-After` hanya pada 429.

### Response `200 OK` (kirim ulang idempoten, body identik)

Body sama seperti 202, tetapi `status` = status terkini (`queued`/`sent`/`delivered`/`failed`/`dead_letter`) dan ditambah `attempts` + `updated_at`. Tidak ada pesan kedua di antrean.

### Error

| HTTP | `code` | Kapan |
|---|---|---|
| 400 | `INVALID_DESTINATION` | `to` tidak cocok `^\+[1-9]\d{7,14}$` |
| 400 | `MESSAGE_TOO_LONG` | `message` > 1600 code point |
| 400 | `VALIDATION_ERROR` | `message` kosong/`null`, `to` kosong |
| 400 | `INVALID_REQUEST_ID` | `request_id` hilang atau bukan UUID v4 |
| 400 | `INVALID_PRIORITY` | `priority` bukan `otp`/`bulk` |
| 400 | `UNKNOWN_FIELD` | ada field di luar daftar |
| 401 | `UNAUTHENTICATED` | header `X-Api-Key` tidak ada |
| 401 | `INVALID_KEY` | key tidak dikenal atau sudah di-revoke |
| 409 | `IDEMPOTENCY_CONFLICT` | `request_id` sama, body beda |
| 413 | `PAYLOAD_TOO_LARGE` | body > 2 MB |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | `Content-Type` bukan `application/json` |
| 429 | `RATE_LIMITED` | > 10 req/dtk atau > 50 burst untuk key ini |
| 500 | `INTERNAL_ERROR` | galat tak terduga (tidak ada baris DB, aman di-retry) |
| 503 | `SERVICE_UNAVAILABLE` | Redis/DB tidak siap; **tidak** ada pesan masuk antrean |

Catatan penting: **provider SMS down bukan error**. Request tetap `202 queued`, pengiriman dicoba ulang sesuai retry. Kegagalan akhir terlihat lewat `GET /v1/messages/{request_id}` (`failed`/`dead_letter`).

### curl

```bash
curl -sS -i -X POST https://gw.internal.telkomsel.co.id/v1/sms \
  -H 'Content-Type: application/json' \
  -H "X-Api-Key: $GW_API_KEY" \
  -d '{
    "request_id": "3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c",
    "to": "+628123456789",
    "message": "Kode OTP Anda 482913. Berlaku 5 menit.",
    "priority": "otp"
  }'
```

Kirim ulang aman (idempoten):

```bash
# body identik + id sama -> 200, bukan pesan kedua
curl -sS -X POST https://gw.internal.telkomsel.co.id/v1/sms \
  -H 'Content-Type: application/json' -H "X-Api-Key: $GW_API_KEY" \
  -d @sms-request.json
```

---

## 2. `POST /v1/email`

Kirim satu email lewat SMTP relay internal.

### Request

| Field | Tipe | Wajib | Aturan |
|---|---|---|---|
| `request_id` | string (uuid v4) | **ya** | §0.2 |
| `to` | string | **ya** | 1 alamat, sintaks RFC 5322 sederhana: `^[^\s@,;<>]{1,64}@[A-Za-z0-9.-]{1,253}\.[A-Za-z]{2,24}$`. Tanpa nama tampilan, tanpa koma (1 tujuan/request) |
| `subject` | string | **ya** | 1–255 char, **tanpa** `\r`/`\n` (cegah header injection) |
| `body` | string | salah satu | Plain text, ≤ 1 MB total payload |
| `body_html` | string | salah satu | HTML, ≤ 1 MB total payload. Bila `body` dan `body_html` dua-duanya ada → `multipart/alternative` |
| `priority` | string | tidak | `"otp"` \| `"bulk"`, default `"bulk"` |

`body` dan `body_html` **keduanya tidak ada** → `400 VALIDATION_ERROR`. Attachment tidak didukung di MVP → `400 UNSUPPORTED_FIELD`.

```json
{
  "request_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "to": "budi.santoso@telkomsel.co.id",
  "subject": "Kode verifikasi akun",
  "body": "Kode verifikasi Anda: 482913. Berlaku 5 menit.",
  "body_html": "<p>Kode verifikasi Anda: <b>482913</b>. Berlaku 5 menit.</p>",
  "priority": "otp"
}
```

### Response `202 Accepted`

```json
{
  "request_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "status": "queued",
  "channel": "email",
  "priority": "otp",
  "created_at": "2026-12-08T10:16:22.087Z"
}
```

`200 OK` untuk kirim ulang idempoten — sama seperti SMS.

### Error

Sama seperti `POST /v1/sms` (§1) dengan tambahan:

| HTTP | `code` | Kapan |
|---|---|---|
| 400 | `INVALID_DESTINATION` | `to` bukan 1 alamat valid, atau berisi koma/titik-koma |
| 400 | `INVALID_SUBJECT` | `subject` kosong, > 255 char, atau memuat `\r`/`\n` |
| 400 | `VALIDATION_ERROR` | `body` dan `body_html` dua-duanya tidak ada, atau keduanya > 1 MB |
| 413 | `PAYLOAD_TOO_LARGE` | total body > 2 MB |
| 400 | `UNSUPPORTED_FIELD` | `attachments` / `cc` / `bcc` dikirim (tidak didukung MVP) |

Relay menolak permanen (5xx setelah retry habis, atau 4xx non-429 seperti `550 mailbox unavailable`) → bukan error HTTP di sini; status jadi `failed`, `error_code` = kode relay (`SMTP_550`), dilihat lewat `GET`.

### curl

```bash
curl -sS -i -X POST https://gw.internal.telkomsel.co.id/v1/email \
  -H 'Content-Type: application/json' \
  -H "X-Api-Key: $GW_API_KEY" \
  -d '{
    "request_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
    "to": "budi.santoso@telkomsel.co.id",
    "subject": "Kode verifikasi akun",
    "body": "Kode verifikasi Anda: 482913. Berlaku 5 menit.",
    "priority": "otp"
  }'
```

---

## 3. `GET /v1/messages/{request_id}`

Status satu pesan. Hanya pesan milik app pemegang key.

### Request

| Bagian | Isi |
|---|---|
| Path | `request_id` — UUID v4 |
| Header | `X-Api-Key` wajib |
| Body | — |

### Response `200 OK`

```json
{
  "request_id": "3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c",
  "channel": "sms",
  "priority": "otp",
  "to": "+62812****789",
  "status": "delivered",
  "attempts": 1,
  "error_code": null,
  "created_at": "2026-12-08T10:15:00.412Z",
  "updated_at": "2026-12-08T10:15:04.918Z",
  "sent_at": "2026-12-08T10:15:03.201Z",
  "delivered_at": "2026-12-08T10:15:04.918Z"
}
```

Email menambah `subject`. `cost`/`currency` disertakan bila provider memberi biaya (selain itu `null`).

| Field | Tipe | Catatan |
|---|---|---|
| `status` | string | `queued` \| `sent` \| `delivered` \| `failed` \| `dead_letter`. Status internal `sending` dipetakan ke `queued` — API tidak pernah mengembalikannya |
| `to` | string | **tersamarkan**: nomor `+62812****789` (4 digit akhir), email `b***@telkomsel.co.id` |
| `attempts` | integer | 0–3 |
| `error_code` | string \| null | terisi bila `failed`/`dead_letter`, mis. `PROVIDER_TIMEOUT`, `SMTP_550`, `INVALID_DESTINATION` |
| `updated_at` | string (ISO 8601 UTC) | berubah tiap transisi |

### Error

| HTTP | `code` | Kapan |
|---|---|---|
| 400 | `INVALID_REQUEST_ID` | path bukan UUID v4 |
| 401 | `UNAUTHENTICATED` / `INVALID_KEY` | key tak ada / tak valid |
| 404 | `NOT_FOUND` | id tidak ada **atau** milik app lain. Sengaja sama agar keberadaan request tidak bocor (bukan 403) |
| 429 | `RATE_LIMITED` | GET ikut dihitung pada limit yang sama |
| 503 | `SERVICE_UNAVAILABLE` | DB tidak siap |

### curl

```bash
curl -sS https://gw.internal.telkomsel.co.id/v1/messages/3f2b8c1e-9d4a-4f7b-a1c2-5e6d8f0a1b3c \
  -H "X-Api-Key: $GW_API_KEY" | jq .
```

Polling: interval ≥ 2 dtk, berhenti saat status terminal (`delivered`/`failed`/`dead_letter`). Untuk OTP, berhenti juga setelah 60 dtk dan tampilkan opsi kirim ulang dengan `request_id` **baru**.

---

## 4. `GET /health`

Liveness + ringkasan komponen. **Tanpa auth** (dipanggil monitoring internal, jangan diekspos ke luar segmen). Selalu `200` selama proses hidup — dipakai untuk memutuskan restart container.

### Response `200 OK`

```json
{
  "status": "ok",
  "version": "1.0.0",
  "uptime_s": 91834,
  "components": {
    "db": "ok",
    "redis": "ok",
    "sms_provider": "ok",
    "smtp_relay": "ok"
  },
  "queue": { "otp": 0, "bulk": 3, "delayed": 1 },
  "dlq_count": 2
}
```

| Field | Arti |
|---|---|
| `status` | `ok` \| `degraded` (ada komponen `down`, proses tetap hidup) |
| `components.*` | `ok` \| `down` \| `unknown`. `db`/`redis` = PING dengan timeout 300 ms. `sms_provider`/`smtp_relay` = hasil percobaan terakhir (pasif, bukan probe aktif — tidak memanggil provider tiap request health) |
| `queue` | panjang list per lane + jumlah item terjadwal retry |
| `dlq_count` | `count(*) messages WHERE status='dead_letter'` (di-cache 5 dtk). Alarm bila > 10 |

Tidak memuat: host, DSN, nama provider, versi driver, isi pesan, key. Waktu respons < 100 ms (tanpa query berat).

### curl

```bash
curl -sS https://gw.internal.telkomsel.co.id/health | jq '{status, dlq_count, queue}'
```

---

## 5. `GET /ready`

Readiness: siap terima trafik atau tidak. Dipakai compose healthcheck, gate script deploy, dan load balancer.

| Kondisi | HTTP | Body |
|---|---|---|
| DB `SELECT 1` < 300 ms **dan** Redis `PING` < 300 ms | `200` | `{"status":"ready"}` |
| DB atau Redis gagal | `503` | `{"status":"not_ready","components":{"db":"down","redis":"ok"}}` |
| Worker heartbeat > 60 dtk (tidak ada worker hidup) | `503` | `{"status":"not_ready","components":{"worker":"down"}}` |

- Tanpa auth. Tanpa detail koneksi.
- Tidak memeriksa provider SMS/relay: provider down **tidak** boleh membuat gateway berhenti menerima pesan (pesan tetap diantrekan + retry).
- Target < 500 ms; diimplementasikan dengan timeout 300 ms per dependensi (paralel, bukan berurutan).
- `200` di sini adalah gate deploy: script deploy menunggu `200` maks 60 dtk, gagal → `docker load` tar rilis sebelumnya + `TAG=<tag-lama> docker compose up -d`.

### curl

```bash
curl -sS -o /dev/null -w '%{http_code} %{time_total}s\n' \
  https://gw.internal.telkomsel.co.id/ready
```

---

## 6. Tabel ringkas kode error

| HTTP | `code` | Endpoint | Penyebab | Aksi client |
|---|---|---|---|---|
| 400 | `INVALID_DESTINATION` | POST /v1/sms, /v1/email | `to` tidak valid (bukan E.164 / bukan 1 alamat email) | Perbaiki input. **Jangan** retry apa adanya |
| 400 | `MESSAGE_TOO_LONG` | POST /v1/sms | `message` > 1600 code point | Pendekkan / pecah |
| 400 | `INVALID_SUBJECT` | POST /v1/email | subject kosong / > 255 / ada CR-LF | Perbaiki |
| 400 | `INVALID_REQUEST_ID` | POST, GET | hilang atau bukan UUID v4 | Pakai UUID v4 baru |
| 400 | `INVALID_PRIORITY` | POST | bukan `otp`/`bulk` | Pakai nilai sah atau hapus field |
| 400 | `VALIDATION_ERROR` | POST | field wajib kosong; email tanpa body | Perbaiki |
| 400 | `UNKNOWN_FIELD` | POST | field di luar daftar (mis. `Priority`) | Hapus / perbaiki nama |
| 400 | `UNSUPPORTED_FIELD` | POST /v1/email | `attachments`/`cc`/`bcc` | Hapus (tidak didukung MVP) |
| 401 | `UNAUTHENTICATED` | semua /v1 | header `X-Api-Key` tidak dikirim | Kirim header |
| 401 | `INVALID_KEY` | semua /v1 | key tak dikenal / di-revoke | Minta key baru ke tim platform |
| 404 | `NOT_FOUND` | GET | id tidak ada atau milik app lain | Cek id; jangan asumsikan 403 |
| 409 | `IDEMPOTENCY_CONFLICT` | POST | `request_id` sama, body beda | Pakai id baru untuk pesan baru |
| 413 | `PAYLOAD_TOO_LARGE` | POST | body > 2 MB (email > 1 MB isi) | Kecilkan |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | POST | bukan `application/json` | Set Content-Type |
| 429 | `RATE_LIMITED` | semua /v1 | > 10 req/dtk atau > 50 burst | Tunggu `Retry-After` detik |
| 500 | `INTERNAL_ERROR` | semua | galat tak terduga | Retry dengan id sama (idempoten), laporkan |
| 503 | `SERVICE_UNAVAILABLE` | semua /v1 | Redis/DB tidak siap | Retry dengan backoff + id sama |
| — | `200`/`202` | POST | sukses enqueue | Lanjut polling GET |

### 429 detail

```
HTTP/1.1 429 Too Many Requests
Retry-After: 1
Content-Type: application/json

{"error":{"code":"RATE_LIMITED","message":"rate limit exceeded: 10 req/s, burst 50","request_id":"..."}}
```

`Retry-After` = detik sampai jendela berikutnya (integer, 1–10). Limit **per key**: app lain tidak terpengaruh. Request yang kena 429 **tidak** masuk antrean dan **tidak** muncul di audit sebagai terkirim.

---

## 7. Di luar cakupan (jangan cari di sini)

| Tidak ada | Alasan |
|---|---|
| Endpoint admin HTTP (buat/revoke key, DLQ, replay) | Admin lewat CLI di server: `gw-admin key create --app X --pic "Nama" --unit "Vendor Y"`, `gw-admin key revoke --app X`, `gw-admin key list`, `gw-admin dlq list`, `gw-admin dlq replay --id 123`. Tanpa UI, tanpa port admin |
| Webhook / callback status | Non-goal MVP — poll `GET /v1/messages/{id}` |
| Batch / banyak tujuan per request | Non-goal MVP — 1 tujuan per request, loop di client |
| Attachment email | Non-goal MVP |
| SMS inbound | Non-goal MVP |
| Template / `template_id` | Client kirim isi final |
| Multi-provider / failover | Abstraksi adapter disiapkan; API publik tidak berubah saat provider ke-2 ditambah |
| Endpoint daftar pesan (`GET /v1/messages`) | Tidak diminta. Bila perlu, minta sebagai perubahan kecil (index `messages_app_created_idx` sudah siap) |

---

**Ringkas**

- Tulis 3 dokumen di `/home/banghid/vault/01-projects/sms-smtp-gateway/`: `03-arch.md` (351 baris), `04-ddl.md` (354), `05-api-spec.md` (398). Sumber: `02-prd.md` + constraint SA (1 VM, PG existing schema `gw`).
