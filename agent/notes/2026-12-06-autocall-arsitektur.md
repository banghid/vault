# AUTOCALL — Arsitektur Sistem (dari source code)

**Sumber:** repo privat `NSOC-Automation/autocall` (clone sementara, sudah dihapus)
**Branch:** `master` — commit tunggal `bfd73e8 first commit`
**Ukuran:** `autocall.js` (738 baris) + `autocall_vandalism.js` (239 baris)
**Tanggal catat:** 2026-12-06

---

## 1. Alur sebenarnya

```
INAP / AURA / IWFM / sistem pemanggil lain
        │  HTTPS POST + Basic Auth  →  port 3001
        ▼
autocall.js (Node.js + Express)
        │  1. verifikasi kredensial ke MySQL `infrix` tabel `auth_user` (bcrypt)
        │  2. SELECT call_id FROM <cdr_db> WHERE call_id = ?   → cek duplikat
        │  3. INSERT baris CDR, status awal `NO ANSWER`
        │  4. tulis file .call
        ▼
/var/spool/asterisk/outgoing/<username>-<dst>-<call_id>.call
        │  Asterisk file-based originate
        ▼
Channel: Local/20004<dst>@from-ovrs
        │  Context dipilih per endpoint
        ▼
AGI (start_agi / end_agi)  →  SBC  →  PSTN / telepon tujuan
        │  update status CDR
```

**Poin kunci:** tidak ada HTTP ke "autocall mapping dialplan". Yang dimaksud
mapping adalah nilai `Context:` di dalam file `.call`. Asterisk yang membacanya,
bukan service terpisah.

---

## 2. Diagram topologi vs kenyataan code

Diagram yang beredar menyederhanakan. Selisihnya:

| Diagram | Kenyataan di code |
|---|---|
| `incident gtr vip` jalur sendiri | Satu endpoint `/autocall`. GTR / VIP / CRITICAL / USO hanya flag hasil parsing string `VVIPflag` |
| Hanya 3 jalur masuk | Ada 5 endpoint (autocall, enhancement, vandalism, fme, sip-status) |
| Tidak ada database | MySQL `infrix`: `auth_user`, `log_api`, dan `<cdr_db>` per-user |
| `autocall mapping dialplan` kotak terpisah | Nama `Context:` di file `.call`. Tidak ada service |

---

## 3. Lima endpoint

| Endpoint | flag_type | Context Asterisk | Fungsi |
|---|---|---|---|
| `POST /infra/api/autocall` | dinamis dari `VVIPflag` | **`${req_username}`** (dinamis, per aplikasi) | Incident autocall |
| `POST /infra/api/autocall/enhancement` | — | `ovrs05_dev` | Enhancement + site counter (`under_12h`, `under_24h`, `under_3days`) |
| `POST /infra/api/vandalism` | — | `ovrs01_dev` | Vandalism |
| `POST /infra/api/fme` | `FME` (hardcoded) | `ovrs04_dev` | FME |
| `POST /infra/api/sip-status` | — | — | `asterisk -rx 'sip show peers'` |

### Pemetaan flag dari `VVIPflag`

```
CRITICAL >= 50                     → CRITICAL
CRITICAL >= 50 & GTR + NOP_USO     → USO
CRITICAL < 50 & GTR                → GTR
CRITICAL < 50 & VIP                → VIP
CRITICAL < 50 & GTR_VIP            → GTR_VIP
IWFM                               → IWFM
```

### Duplikasi implementasi vandalism

`autocall_vandalism.js` (berdiri sendiri) dan handler inline di `autocall.js`
baris 379 melakukan hal sama. Dua salinan = risiko drift saat salah satu diubah.

---

## 4. Konfigurasi per-user (tabel `auth_user`)

Kolom yang menentukan perilaku panggilan:

```
outbound_cid    trunk_name    prefix_out
start_agi       end_agi       cdr_db
```

Artinya tiap aplikasi pemanggil punya trunk, dialplan, dan database CDR sendiri.
Bukan konfigurasi global.

---

## 5. Field request

### `/autocall` (wajib + opsional)

```
wajib   : call_id, dst
opsional: trx_id, ticket_id, username, displayname, email, area,
          organization, nop_name, regional, initial_rc, severity_level,
          division, department, VVIPflag, reserved3
```

`reserved3` dipecah: 3 digit prefix + 3 digit number.

### `/vandalism` (beda: pakai `site_impact`)

```
wajib   : call_id, dst
lain    : site_impact  → dipecah 3 digit prefix + 3 digit number
```

### `/fme`

```
wajib   : call_id, dst
lain    : trx_id, ticket_id, area, nop_name, division, department, status
```

---

## 6. Detail teknis

| Aspek | Nilai |
|---|---|
| Runtime | Node.js + Express, `body-parser` |
| Port | **3001 (HTTPS)** |
| TLS | `secureProtocol: TLSv1_2_method` → **TLS 1.3 tidak bisa** |
| Auth | HTTP Basic Auth, dicek ke `auth_user` dengan bcrypt |
| Database | MySQL `localhost`, db `infrix` |
| Koneksi DB | dibuka & ditutup per request (tanpa pool) |
| URL log | `log_api.api_url` ditulis hardcoded ke salah satu IP internal |
| CDR awal | selalu `NO ANSWER`, penentu akhir ada di AGI |

---

## 7. Temuan yang perlu diperbaiki

Diurutkan dari paling serius.

### 7.1 Command injection di `/sip-status`

```js
exec(`asterisk -rx 'sip show peers' | grep '${req_sip.sip}'`)
```

`req_sip.sip` masuk ke shell tanpa escape. Payload seperti `'; id; '` atau
`$(...)` bisa dieksekusi. Autentikasi Basic Auth membatasi ke user terdaftar,
tetapi tetap berarti eksekusi perintah oleh user terautentikasi.

**Perbaikan:** buang `exec` + shell. Pakai `execFile` dengan argumen array,
lalu filter hasilnya di JavaScript, bukan lewat `grep`.

### 7.2 Path traversal di nama file `.call`

```js
`/var/spool/asterisk/outgoing/${req_username}-${req_dst}-${req_call_id}.call`
```

`req_call_id` berasal dari body, tanpa validasi. Nilai seperti `../../tmp/x`
bisa menulis file di luar direktori spool — dan Asterisk akan mengeksekusi file
itu sebagai call file.

**Perbaikan:** validasi `call_id` dengan pola ketat (alfanumerik + tanda hubung),
lalu `path.join` + cek bahwa hasilnya tetap di dalam direktori spool.

### 7.3 Kredensial database tertanam di source

Kredensial MySQL ditulis plaintext, muncul di 8 lokasi pada 2 file.
Siapa pun yang bisa membaca repo mendapat akses database `infrix`.

**Perbaikan:** pindah ke variabel lingkungan atau file konfigurasi terpisah
yang tidak masuk repo, lalu rotasi kredensial yang sudah terekspos.

### 7.4 Race condition pada cek duplikat `call_id`

Alur `SELECT call_id` lalu tulis file tidak atomik. Dua request paralel dengan
`call_id` sama bisa dua-duanya lolos pengecekan → **dua panggilan telepon** ke
nomor yang sama.

**Perbaikan:** jadikan `call_id` unique constraint di tabel CDR, andalkan
kegagalan INSERT sebagai penjaga, atau pakai `INSERT ... ON DUPLICATE KEY`
sebagai gate sebelum menulis file.

### 7.5 Tidak ada rate limit

Endpoint bisa dipanggil berulang tanpa batas → banjir robocall. Nomor tujuan
bisa di-spam.

**Perbaikan:** rate limit per `username` dan per `dst`, plus batas harian.

### 7.6 Validasi input lemah

- `call_id` & `dst` dicek hanya kosong/tidak
- `nop_name`, `initial_rc`, `severity_level`, `reserved3`, `site_impact`
  dipanggil `.replace()` / `.substring()` tanpa memastikan tipenya string
- Kirim angka → `TypeError` → respons 500, bukan pesan validasi

**Perbaikan:** skema validasi (Joi / Zod / express-validator) di pintu masuk.

### 7.7 Sisa kode

- Field kredensial dari `req.auth` diambil di setiap handler, tidak pernah dipakai
- Dua salinan implementasi vandalism
- Tidak ada connection pool — buka/tutup koneksi tiap request

### 7.8 Keterbatasan TLS

`secureProtocol: TLSv1_2_method` mengunci protokol. TLS 1.3 tidak akan
negosiasi. Kalau ada klien yang menuntut TLS 1.3, koneksi gagal.

---

## 8. Yang masih di luar repo (perlu konfirmasi)

| Hal | Status |
|---|---|
| Isi dialplan `ovrs01_dev` / `ovrs04_dev` / `ovrs05_dev` dan `${username}` | Di Asterisk, bukan di repo ini |
| Skrip AGI `start_agi` / `end_agi` | Di luar repo — ini yang menentukan status akhir CDR |
| Konfigurasi SBC & trunk | Di luar repo |
| Siapa yang memanggil endpoint ini (INAP / AURA / IWFM) | Perlu dicek di masing-masing aplikasi |
| Kenapa CDR awal selalu `NO ANSWER` | Perlu lihat AGI untuk tahu kapan status berubah |

---

## 9. Catatan operasional

- Endpoint sensitif: **port 3001 HTTPS**, Basic Auth wajib
- Semua request & respons dicatat ke `log_api` (bagus untuk audit)
- Tabel CDR terpisah per aplikasi (`cdr_db`), bukan satu tabel bersama
- `call_id` berfungsi sebagai idempotency key — tapi belum dijaga di level DB
