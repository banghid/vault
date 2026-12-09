# PRD — SMS & SMTP Gateway MVP 1.0

| Field | Isi |
|---|---|
| Versi dokumen | 1.0 (draft) |
| Fase | PM — PRD (input untuk SA) |
| Sumber | `00-brief.md` (kanonik) |
| Rentang | 2 sprint × 2 minggu + UAT 1 minggu |
| Di luar dokumen ini | Semua item di bagian Backlog |

## 1. Tujuan produk

Satu pintu pengiriman SMS dan email untuk aplikasi internal: satu endpoint, satu tempat kredensial vendor, satu riwayat audit. Aplikasi baru tidak lagi mengurus vendor, firewall, atau pengadaan kredensial.

## 2. Persona

| Persona | Kebutuhan utama |
|---|---|
| Developer aplikasi internal | Kirim SMS/email lewat satu endpoint, tanpa urus vendor |
| Tim platform/infra | Satu titik kontrol kredensial & firewall |
| Auditor/compliance | Riwayat: siapa, ke siapa, isi, status |
| Admin vendor SMS/mail | Kredensial hanya di gateway, bukan di tiap app |
| Vendor/outsourced developer | Tetap bisa kirim walau tanpa akun corp (identity gap) — dapat API key dari tim platform |

## 3. Ruang lingkup & definisi

**Status pengiriman (kanonik):**

| Status | Arti | Terminal? |
|---|---|---|
| `queued` | diterima gateway, menunggu worker | tidak |
| `sent` | diterima provider/relay, menunggu konfirmasi | tidak |
| `delivered` | provider/relay konfirmasi terkirim | ya |
| `failed` | gagal permanen (4xx provider, alamat invalid) | ya |
| `dead_letter` | habis 3 percobaan, dipindah ke DLQ | ya (bisa di-replay admin) |

**Kanal:** `sms` dan `email`. **Auth:** API key per client app, 1 key = 1 app. **Idempotency:** `request_id` dari client, unik per app, berlaku 24 jam.

**Parameter operasional MVP (asumsi, perlu konfirmasi):**

| Parameter | Nilai MVP |
|---|---|
| Retry | 3 percobaan, backoff 30 detik → 2 menit → 10 menit |
| Timeout panggilan provider | 10 detik |
| Rate limit per API key | 10 req/detik, burst 50 |
| Retensi audit log | 90 hari (DB operasional) |
| Ukuran body pesan | SMS ≤ 1.600 karakter; email ≤ 1 MB |
| Batas penerima per request | 1 (satu tujuan per request) |

## 4. User stories

Format: **Sebagai X, saya ingin Y, agar Z.** Prioritas MoSCoW. Semua story di bawah adalah **Must** kecuali ditandai lain.

### US-01 — Kirim SMS lewat satu endpoint
**Must.** Sebagai developer aplikasi internal, saya ingin mengirim SMS lewat `POST /v1/sms` dengan nomor tujuan dan isi pesan, agar saya tidak perlu integrasi ke vendor SMS.

AC:
- Given API key valid dan body berisi `to`, `message`, `request_id`, When saya POST ke `/v1/sms`, Then respons 202 dengan `request_id` dan status `queued`.
- Given nomor tujuan bukan format E.164 valid, When saya POST, Then respons 400 dengan kode error `INVALID_DESTINATION` dan tidak ada pesan masuk antrean.
- Given isi pesan > 1.600 karakter, When saya POST, Then respons 400 dengan kode `MESSAGE_TOO_LONG`.
- Given provider SMS sedang down, When saya POST, Then respons tetap 202 (`queued`) dan pengiriman dicoba ulang sesuai kebijakan retry.

### US-02 — Kirim email lewat satu endpoint
**Must.** Sebagai developer aplikasi internal, saya ingin mengirim email lewat `POST /v1/email` dengan tujuan, subjek, dan body, agar saya tidak perlu tahu detail SMTP relay internal.

AC:
- Given API key valid dan body berisi `to`, `subject`, `body`, `request_id`, When saya POST ke `/v1/email`, Then respons 202 dengan `request_id` dan status `queued`.
- Given alamat tujuan tidak valid secara sintaks, When saya POST, Then respons 400 `INVALID_DESTINATION`.
- Given body HTML dikirim, When diproses, Then email terkirim dengan content-type HTML (plain text juga didukung).
- Given relay menolak permanen (5xx setelah retry habis atau 4xx permanen), When worker selesai, Then status jadi `failed` dengan `error_code` dari relay.

### US-03 — Auth per aplikasi via API key
**Must.** Sebagai anggota tim platform, saya ingin tiap aplikasi punya API key sendiri, agar satu aplikasi tidak bisa memakai jatah atau identitas aplikasi lain dan kredensial vendor tetap hanya di gateway.

AC:
- Given request tanpa header API key, When dipanggil, Then respons 401 `UNAUTHENTICATED`.
- Given API key tidak dikenal atau sudah di-revoke, When dipanggil, Then respons 401 `INVALID_KEY`.
- Given API key valid, When dipanggil, Then audit log mencatat `app_id` pemilik key.
- Given key milik app A dipakai, When audit ditulis, Then `app_id` = A, bukan nilai yang dikirim di body.

### US-04 — Idempotency via `request_id`
**Must.** Sebagai developer, saya ingin mengirim ulang request dengan `request_id` sama tanpa takut pesan dobel, agar retry di sisi client aman.

AC:
- Given `request_id` X sudah pernah diterima app A dengan body identik, When saya POST lagi, Then respons 200 dengan status yang sama, bukan 202 baru, dan tidak ada pesan kedua di antrean.
- Given `request_id` X dipakai lagi dengan isi berbeda (tujuan/isi beda), When saya POST, Then respons 409 `IDEMPOTENCY_CONFLICT`.
- Given `request_id` sama dikirim oleh app berbeda, When diproses, Then dianggap request baru (scope unik = app + `request_id`).
- Given `request_id` sudah lebih dari 24 jam, When dipakai lagi, Then dianggap request baru (window habis).

### US-05 — Cek status pengiriman
**Must.** Sebagai developer, saya ingin polling status per `request_id`, agar saya bisa menampilkan hasil ke user aplikasi dan menangani kegagalan.

AC:
- Given request `request_id` X milik app saya, When saya GET status, Then respons 200 berisi status saat ini, `channel`, `to` (tersamarkan sebagian), `attempts`, `updated_at`.
- Given X masih diproses, When saya GET, Then status `queued` atau `sent`.
- Given X sudah final, When saya GET, Then status `delivered`, `failed`, atau `dead_letter` dan tidak berubah lagi.
- Given X milik app lain, When saya GET, Then respons 404 (bukan 403), agar keberadaan request tidak bocor.

### US-06 — Retry otomatis + dead-letter
**Must.** Sebagai anggota tim platform, saya ingin kegagalan sementara dicoba ulang otomatis dan kegagalan permanen dipisah ke dead-letter, agar tidak ada pesan hilang diam-diam dan tidak ada retry tak terbatas.

AC:
- Given provider membalas error sementara (timeout/5xx/429), When percobaan gagal, Then pesan dijadwalkan ulang dengan backoff 30 detik, 2 menit, 10 menit.
- Given sudah 3 percobaan gagal, When percobaan terakhir gagal, Then status `dead_letter`, `attempts` = 3, dan pesan masuk daftar DLQ.
- Given error permanen (4xx provider, nomor/alamat invalid), When terdeteksi, Then langsung `failed` tanpa retry.
- Given proses worker mati saat pesan sedang diproses, When worker hidup lagi, Then pesan kembali ke antrean dan tidak hilang (minimal sekali proses; duplikasi dicegah di sisi provider bila mendukung, selain itu dicatat).

### US-07 — Audit log pengiriman
**Must.** Sebagai auditor/compliance, saya ingin riwayat pengiriman berisi siapa, kapan, ke siapa, isi, status, dan biaya, agar saya bisa menelusuri dan merekonstruksi pengiriman.

AC:
- Given satu request selesai diproses, When saya lihat audit, Then tersedia `app_id`, `request_id`, `channel`, `to`, `status_akhir`, `attempts`, `created_at`, `updated_at`.
- Given provider memberi informasi biaya, When pengiriman selesai, Then `cost` dan `currency` terisi; bila tidak ada, kolom bernilai kosong (bukan 0).
- Given pesan berisi OTP, When ditulis ke audit, Then isi pesan diredaksi dan hanya disimpan panjang + hash.
- Given audit log berumur > 90 hari, When job retensi jalan, Then baris lama dipindah/dihapus sesuai kebijakan (asumsi: agregat harian disimpan 1 tahun).

### US-08 — Rate limit per API key
**Must.** Sebagai anggota tim platform, saya ingin membatasi laju request per API key, agar satu aplikasi tidak menghabiskan kuota provider atau membanjiri antrean.

AC:
- Given app A mengirim 10 req/detik, When masih dalam batas, Then semua diterima 202.
- Given app A melewati batas, When request ke-51 dalam burst, Then respons 429 `RATE_LIMITED` dengan header `Retry-After`.
- Given app A kena 429, When app B mengirim, Then app B tidak terpengaruh (limit terisolasi per key).
- Given request kena 429, When dihitung, Then request itu tidak masuk antrean dan tidak muncul di audit sebagai terkirim.

### US-09 — Health & readiness
**Must.** Sebagai anggota tim infra, saya ingin endpoint health dan readiness, agar monitoring bisa membedakan "proses hidup" dan "siap menerima trafik".

AC:
- Given proses hidup, When GET health, Then 200 dengan status komponen (Redis, DB, provider adapter) tanpa membocorkan detail sensitif.
- Given Redis atau DB tidak terjangkau, When GET readiness, Then 503.
- Given dependensi normal, When GET readiness, Then 200 dalam < 500 ms.
- Given jumlah item DLQ > 10, When GET health, Then field `dlq_count` mencerminkan angka sebenarnya (dipakai alarm).

### US-10 — Provider abstraction
**Must.** Sebagai anggota tim platform, saya ingin provider SMS dan SMTP relay diakses lewat antarmuka seragam yang dipilih dari config, agar menambah provider ke-2 tidak mengubah API publik atau kode bisnis.

AC:
- Given config menunjuk provider SMS A, When SMS dikirim, Then request keluar ke A dan status dipetakan ke status kanonik gateway.
- Given config menunjuk SMTP relay, When email dikirim, Then relay menerima sesuai konfigurasi (host, port, auth, TLS).
- Given provider baru ditambahkan di config, When gateway restart, Then API publik tidak berubah dan tidak ada perubahan pada client.
- Given kredensial provider hanya ada di file config gateway, When dicek di server aplikasi client, Then tidak ditemukan kredensial provider.

### US-11 — Provisioning API key via CLI admin
**Should.** Sebagai anggota tim platform, saya ingin membuat, mencabut, dan melihat API key lewat CLI di server gateway, agar onboarding aplikasi baru cepat tanpa UI web dan tanpa akses DB langsung.

AC:
- Given saya jalankan perintah buat key dengan `app_id` + nama PIC, When selesai, Then key ditampilkan **sekali** dan hanya hash yang tersimpan.
- Given key di-revoke, When app memakainya, Then respons 401 `INVALID_KEY` mulai request berikutnya.
- Given saya minta daftar key, When dijalankan, Then tampil `app_id`, PIC, tanggal dibuat, status, tanpa menampilkan key.
- Given saya minta isi DLQ, When dijalankan, Then tampil ringkasan pesan mati; opsi replay memindahkan pesan kembali ke antrean dan tercatat di audit.

### US-12 — Konfigurasi via file
**Should.** Sebagai anggota tim infra, saya ingin mengatur provider, limit, dan parameter retry lewat file config, agar perubahan bisa di-deploy lewat pipeline internal tanpa ubah kode.

AC:
- Given file config tidak valid, When gateway start, Then proses gagal start dengan pesan jelas (fail fast), bukan jalan dengan nilai default diam-diam.
- Given nilai rate limit diubah di config, When gateway restart, Then limit baru berlaku.
- Given config berisi kredensial, When dibaca, Then nilai sensitif tidak muncul di log.

### US-13 — Redaksi isi pesan di log aplikasi
**Should.** Sebagai auditor, saya ingin log aplikasi gateway tidak memuat isi pesan penuh, agar data sensitif tidak bocor lewat akses log.

AC:
- Given pesan OTP dikirim, When log ditulis, Then isi pesan tidak muncul di log (hanya `request_id`, `app_id`, status).
- Given error provider, When dicatat, Then respons provider disimpan setelah disaring dari kredensial.

### US-14 — Kirim banyak tujuan dalam satu request
**Could.** Sebagai developer, saya ingin mengirim ke beberapa tujuan sekaligus, agar tidak perlu loop di sisi client.
Catatan: **tidak dikerjakan di MVP** kecuali sisa kapasitas Sprint 2. Lihat Backlog.

### US-15 — Webhook status ke client
**Could.** Sebagai developer, saya ingin menerima callback saat status final, agar tidak perlu polling.
Catatan: **tidak dikerjakan di MVP.** Lihat Backlog.

### US-16 — Prioritas antrean OTP
**Must.** Sebagai developer aplikasi OTP, saya ingin pesan OTP diproses lebih dulu daripada pesan non-OTP, agar kode verifikasi tidak tertahan di belakang antrean lain.

AC:
- Given antrean berisi 100 pesan `bulk` dan 1 pesan `otp`, When worker mengambil pekerjaan berikutnya, Then pesan `otp` diproses lebih dulu.
- Given request menyertakan `priority: "otp"`, When diterima, Then respons 202 dan pesan masuk lane `otp`.
- Given request tanpa field `priority`, When diterima, Then pesan masuk lane `bulk` (default).
- Given lane `otp` kosong, When worker selesai, Then worker mengambil dari lane `bulk` tanpa idle.
- Given pesan `otp` gagal setelah semua retry, When masuk dead-letter, Then tercatat dengan `priority=otp` agar mudah ditelusuri.

## 5. Won't (MVP ini)

- UI web (dashboard, form, manajemen key).
- SMS inbound.
- Mail server/mailbox, penerimaan email.
- Template konten berversi + approval.
- Multi-tenant billing.
- Portal self-service pendaftaran API key.
- ~~Prioritas antrean (OTP didahulukan)~~ **PINDAH KE MUST** — lihat US-16.
- Attachment email.
- Webhook callback.
- Multi-provider aktif bersamaan / failover otomatis.
- Enkripsi payload email di luar jalur internal (relay port 25 tanpa auth/TLS).

## 6. Kebutuhan non-fungsional (ringkas, tanpa desain)

| Aspek | Target MVP |
|---|---|
| Ketersediaan API | ≥ 99,5% jam kerja |
| Latensi terima request | p95 < 300 ms (hanya enqueue, bukan kirim) |
| Throughput | ~50 SMS/hari + email lebih sedikit (terkonfirmasi). Kapasitas desain 10 req/detik sudah jauh memadai |
| Kehilangan pesan | 0 untuk request yang sudah dijawab 202 (dijaga DLQ + retry) |
| Retensi audit | 90 hari operasional |
| Keamanan | TLS internal, key disimpan sebagai hash, isi pesan diredaksi di log |
| Deploy | Build image di mesin build, `docker save` .tar → transfer SSH/FTP → `docker load` + compose di VM. Tanpa registry internal, VM tanpa internet |
| Ketergantungan eksternal | 1 provider SMS (API HTTP) + SMTP relay `relay.telkomsel.co.id` (`10.38.37.73:25`, tanpa auth) |

## 7. Ketergantungan (sudah terjawab 2026-12-08)

| # | Pertanyaan | Jawaban |
|---|---|---|
| 1 | Provider SMS: siapa, berapa, ada HTTP API? | 1 provider, API HTTP |
| 2 | SMTP relay: host, auth, TLS? | `relay.telkomsel.co.id` / `10.38.37.73`, port 25, tanpa auth (IP allowlist) |
| 3 | Client pertama? | Tim internal sendiri, use case OTP via SMS/email |
| 4 | Volume SMS/email per hari? | ~50 SMS/hari, tidak rutin; email lebih sedikit |
| 5 | Perlu prioritas antrean? | **Ya, OTP didahulukan** → US-16 |
| 6 | Attachment email di MVP? | Tidak |
| 7 | Retensi audit log? | 90 hari operasional, sisanya arsip |

### Ketergantungan Sprint 0

**Tidak ada blocker jaringan.** Service akan berjalan di VM yang sudah terbukti bisa
konek ke API provider SMS maupun SMTP relay `10.38.37.73:25` — allowlist relay dan
egress firewall sudah tervalidasi di VM tersebut.

Sisa item yang dicek saat implementasi (bukan blocker gate):

| # | Item | Kapan dicek |
|---|---|---|
| C1 | Apakah relay port 25 menerima STARTTLS | Saat menyiapkan transport email |
| C2 | Alamat pengirim (sender) yang diizinkan relay | Saat uji kirim pertama |
| C3 | Endpoint + kredensial API provider SMS | Saat menyiapkan adapter SMS |

## 8. Rencana sprint (indikatif)

| Sprint | Isi | Keluaran |
|---|---|---|
| Sprint 0 (3–5 hari, gated design) | Konfirmasi A1–A8, desain disetujui, akses mesin build + registry npm dicek | Scope freeze |
| Sprint 1 | US-01, US-02, US-03, US-06, US-10, US-09 | SMS & email terkirim end-to-end |
| Sprint 2 | US-04, US-05, US-07, US-08, US-11, US-12, US-13 | Siap UAT |
| UAT (1 minggu) | 1 aplikasi pilot, verifikasi 6 metrik sukses | Sign-off |

---

## Backlog (bukan bagian PRD, tidak dikerjakan di MVP)

Diurutkan kasar berdasarkan nilai/effort. Masuk backlog resmi setelah MVP live.

| # | Item | Alasan ditunda |
|---|---|---|
| B1 | Webhook callback status ke client | Polling cukup untuk MVP |
| ~~B2~~ | ~~Prioritas antrean~~ **DIPINDAH KE MVP (US-16)** | User konfirmasi OTP harus didahulukan |
| B3 | Attachment email | Kebutuhan belum ada; risiko ukuran/scan |
| B4 | Bulk request (banyak tujuan per call) | Client bisa loop; hindari kompleksitas parsial-fail |
| B5 | Provider SMS ke-2 + failover otomatis | Butuh data keandalan provider pertama |
| B6 | UI web dashboard (DLQ, key, statistik) | CLI cukup untuk ≤ 10 app |
| B7 | Portal self-service API key | Onboarding manual masih murah |
| B8 | Template konten + versi + approval | Client kirim isi final di MVP |
| B9 | Arsip audit ke ClickHouse + dashboard analitik | Retensi 90 hari cukup di PostgreSQL |
| B10 | SMS inbound | Outbound saja sesuai brief |
| B11 | Multi-tenant billing & recharge kuota | Bukan kebutuhan internal saat ini |
| B12 | Jadwal kirim (scheduled send) | Tidak diminta |
| B13 | Retry policy per app / per kanal | Satu kebijakan cukup di MVP |
| B14 | Rotasi API key otomatis (multi-key per app) | Revoke + buat baru sudah memadai |
