# One-Pager — SMS & SMTP Gateway

| Field | Isi |
|---|---|
| Produk | SMS & SMTP Gateway (internal, air-gapped) |
| Fase | PM — One-Pager |
| Target rilis | MVP 1.0, 2 sprint (4 minggu) + UAT 1 minggu |
| Pemilik | Tim Platform/Infra |
| Status | Draft, menunggu gate PM |

## 1. Problem

Setiap aplikasi internal yang butuh kirim SMS atau email mengurus integrasi sendiri: koordinasi vendor, pengadaan kredensial, buka akses firewall, dan approval birokrasi per server. Kebutuhan teknisnya identik, tapi prosesnya diulang tiap aplikasi baru.

Akibatnya:
- Delivery aplikasi tertahan di urusan administratif, bukan engineering.
- Kredensial vendor tersebar di banyak server aplikasi.
- Tidak ada satu titik audit: siapa mengirim apa, ke siapa, kapan, berhasil atau tidak.

## 2. Dampak bisnis

| Dampak | Besaran | Sumber |
|---|---|---|
| Waktu onboarding aplikasi baru ke SMS/email | turun dari asumsi: 2–4 minggu (pengadaan + firewall + approval) jadi < 1 hari | asumsi: dari pengalaman tim, belum diukur |
| Jumlah server pemegang kredensial vendor | turun dari asumsi: 1 set per aplikasi (5–10 aplikasi = 5–10 set) jadi 1 titik | asumsi: jumlah aplikasi pemakai belum didata |
| Insiden "SMS/email tidak terkirim tanpa jejak" | tereliminasi untuk request yang masuk gateway (target 0 silent loss) | brief |
| Waktu audit pengiriman | dari asumsi: minta log manual ke tiap app (1–2 hari) jadi query 1 endpoint | asumsi |
| Biaya engineering berulang | asumsi: 3–5 hari-dev per aplikasi untuk integrasi ulang; hilang setelah gateway dipakai | asumsi |

Catatan: semua angka di atas belum divalidasi. Perlu data volume dan jumlah aplikasi dari tim platform (lihat Asumsi A4, A5).

## 3. Scope MVP 1.0

| # | Fitur | Batasan MVP |
|---|---|---|
| 1 | REST API tunggal | `POST /v1/sms`, `POST /v1/email` |
| 2 | Auth per aplikasi | API key, 1 key per client app (bukan LDAP) |
| 3 | Provider abstraction | 1 provider SMS + 1 SMTP relay aktif; jalur tambah provider ke-2 disiapkan |
| 4 | Queue + retry | Redis sebagai antrean, retry backoff, dead-letter setelah 3 percobaan |
| 5 | Idempotency | client kirim `request_id`, pengiriman ganda tidak terjadi |
| 6 | Delivery status | `queued → sent → delivered / failed`, poll per `request_id` |
| 7 | Audit log | app pengirim, waktu, tujuan, status, biaya bila tersedia |
| 8 | Rate limit | per API key (asumsi: 10 req/detik, burst 50) |
| 9 | Health & readiness | 2 endpoint untuk monitoring infra |
| 10 | Admin via CLI | provisioning/revoke API key, lihat & replay isi dead-letter |

Estimasi: Sprint 1 = API + auth + queue + provider adapter; Sprint 2 = idempotency, status, audit, rate limit, CLI admin, hardening. UAT 1 minggu dengan 1 aplikasi pilot.

## 4. Non-goals (eksplisit)

- TIDAK ada UI web di MVP. Konfigurasi via file + CLI admin.
- Tidak menerima SMS masuk (inbound). Outbound saja.
- Tidak jadi mail server/mailbox. Hanya relay.
- Tidak mengelola template konten tingkat lanjut (versi, approval). Client kirim isi final.
- Tidak ada multi-tenant billing.
- Tidak ada portal self-service pendaftaran API key. Onboarding manual oleh tim platform.
- Tidak ada webhook callback ke client (client poll status).
- ~~Tidak ada prioritas antrean~~ **DIBATALKAN**: prioritas antrean masuk MVP (2 lane: `otp`, `bulk`).
- Tidak ada failover otomatis antar provider SMS (hanya 1 provider terpasang).
- Tidak ada enkripsi payload email di luar jalur internal (relay port 25 tanpa auth/TLS).

## 5. Metrik sukses

| Metrik | Target | Cara ukur |
|---|---|---|
| Waktu aplikasi baru bisa kirim | < 1 hari kerja sejak request | catat waktu issue key → first successful send |
| Kredensial vendor di server aplikasi | 0 | audit konfigurasi server aplikasi |
| Request punya status akhir tercatat | > 99% | (total request − masih `queued` > 24 jam) / total request |
| Pengiriman dapat ditelusuri ke app pengirim | 100% | audit log wajib berisi `app_id` |
| Duplikat akibat retry client | 0 | hitung baris audit dengan `request_id` sama |
| Uptime endpoint API (jam kerja) | ≥ 99,5% | probe health/readiness |

## 6. Asumsi

| Kode | Asumsi | Dampak bila salah |
|---|---|---|
| A1 | ~~Provider SMS punya HTTP API~~ **TERKONFIRMASI**: 1 provider, API HTTP | Tidak ada risiko adaptor SMPP |
| A2 | ~~SMTP relay user-pass + TLS 587~~ **TERKONFIRMASI**: `relay.telkomsel.co.id` (`10.38.37.73`), port **25**, **tanpa auth** (IP allowlist) | Tidak ada TLS/STARTTLS di port 25 — lihat R8 |
| A3 | ~~Client pertama aplikasi notifikasi~~ **TERKONFIRMASI**: tim internal sendiri, use case OTP (SMS/email) | — |
| A4 | ~~5.000 SMS + 20.000 email/hari~~ **TERKONFIRMASI kecil**: ~50 SMS/hari, tidak rutin, email lebih sedikit | Sizing sederhana; rate limit longgar |
| A5 | ≤ 10 aplikasi client di 6 bulan pertama | Perlu batch provisioning, tetap manual |
| A6 | ~~Tidak perlu prioritas antrean~~ **BERUBAH**: **prioritas antrean masuk MVP** — 2 lane `otp` (tinggi) dan `bulk` (normal) | Menambah 1 task di Sprint 2 |
| A7 | Tidak perlu attachment email di MVP (**terkonfirmasi**) | Client dengan attachment tetap integrasi sendiri |
| A8 | Retensi audit log **90 hari** di DB operasional (**terkonfirmasi**), sisanya arsip | Arsip bisa ClickHouse atau dump terjadwal |
| A9 | Idempotency window 24 jam per `request_id` | Perlu tabel tambahan / pembersihan |
| A10 | Vendor/outsourced tidak punya akun corp (identity gap) → dapat API key dari tim platform, tanpa LDAP/SIAD | Perlu prosedur approval manual + catatan pemilik key |
| A11 | ~~Gateway punya IP internal statis yang diizinkan relay SMTP~~ **TERKONFIRMASI**: service jalan di VM yang sudah proven konek ke API SMS & SMTP relay | Tidak ada risiko allowlist |
| A12 | STARTTLS tidak tersedia/ tidak diwajibkan di port 25 | Isi email lewat jalur tanpa enkripsi — lihat R8 |

## 7. Risiko

| Risiko | Prob. | Dampak | Mitigasi |
|---|---|---|---|
| ~~Provider SMS tidak punya HTTP API~~ **TERTUTUP**: 1 provider, API HTTP | — | — | Tidak ada aksi lanjutan |
| ~~Detail SMTP relay belum ada~~ **TERTUTUP**: `10.38.37.73:25`, tanpa auth | — | — | Konfirmasi IP gateway terdaftar di allowlist relay (A11) |
| R8: SMTP port 25 tanpa auth & tanpa TLS — isi email (termasuk OTP) lewat jalur tanpa enkripsi | S | Tinggi (kebocoran OTP) | Jatah VLAN internal khusus; minta STARTTLS bila tim mail mengizinkan; OTP email pendek & sekali pakai |
| ~~R9: IP gateway tidak terdaftar di allowlist relay~~ **TERTUTUP**: VM sudah terbukti konek ke kedua kanal | — | — | Uji kirim 1 email sebagai smoke test, bukan blocker |
| Identity gap: pemilik API key vendor tidak terikat identitas corp | T | Sedang (audit lemah) | Wajib isi nama PIC + unit di metadata key; review kuartalan |
| Rate limit salah set → penolakan palsu saat puncak | S | Sedang | Mulai longgar (10 rps), ukur, baru ketatkan |
| Air-gapped + belum ada registry: dependency baru & image hanya bisa dibuat di mesin berinternet | S | Sedang (jadwal) | Pilih stack yang sudah ada; rilis via tar; build hanya di mesin build — pastikan aksesnya Sprint 0 |
| Redis dipakai bersama beban lain → antrean tidak stabil | R | Tinggi (kehilangan pesan) | Instance/DB Redis terpisah untuk gateway |
| Isi pesan sensitif (OTP) tersimpan penuh di audit log | S | Tinggi (compliance) | Redaksi isi OTP di audit, simpan hash/panjang saja |
| Tidak ada monitoring konsumen DLQ → pesan mati tanpa ada yang tahu | T | Sedang | Endpoint health melaporkan jumlah DLQ; alarm > 10 |

Legenda: T = tinggi, S = sedang, R = rendah.

---
