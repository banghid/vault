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
- Tidak ada prioritas antrean di MVP (satu antrean FIFO per channel).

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
| A1 | Provider SMS punya HTTP API (bukan hanya SMPP) | Perlu adaptor SMPP, +1 sprint |
| A2 | SMTP relay internal menerima auth user-pass + TLS di port 587 | Perlu kerja sama tim mail, risiko jadwal |
| A3 | Client pertama: 1 aplikasi pilot (asumsi: aplikasi notifikasi internal) | Pilot bergeser, UAT ikut geser |
| A4 | Volume: 5.000 SMS/hari, 20.000 email/hari, puncak 3x rata-rata | Sizing Redis/worker dan rate limit berubah |
| A5 | ≤ 10 aplikasi client di 6 bulan pertama | Perlu batch provisioning, tetap manual |
| A6 | Tidak perlu prioritas antrean di MVP (OTP dan massal satu jalur) | OTP bisa telat saat blast; mitigasi: rate limit + backlog prioritas |
| A7 | Tidak perlu attachment email di MVP | Client dengan attachment tetap integrasi sendiri |
| A8 | Retensi audit log 90 hari di DB operasional, 1 tahun agregat | Perlu ClickHouse lebih awal |
| A9 | Idempotency window 24 jam per `request_id` | Perlu tabel tambahan / pembersihan |
| A10 | Vendor/outsourced tidak punya akun corp (identity gap) → dapat API key dari tim platform, tanpa LDAP/SIAD | Perlu prosedur approval manual + catatan pemilik key |

## 7. Risiko

| Risiko | Prob. | Dampak | Mitigasi |
|---|---|---|---|
| Provider SMS tidak punya HTTP API atau API tidak terdokumentasi | M | Tinggi (scope +1 sprint) | Konfirmasi A1 di Sprint 0 sebelum desain final |
| Detail SMTP relay (host/auth/TLS) belum ada | T | Tinggi (blocker Sprint 1) | Kejar jawaban minggu 1; fallback: mode IP allowlist tanpa auth |
| Identity gap: pemilik API key vendor tidak terikat identitas corp | T | Sedang (audit lemah) | Wajib isi nama PIC + unit di metadata key; review kuartalan |
| Rate limit salah set → penolakan palsu saat puncak | S | Sedang | Mulai longgar (10 rps), ukur, baru ketatkan |
| Air-gapped: dependency/library baru tidak tersedia di mirror lokal | S | Sedang (jadwal) | Pilih stack yang sudah ada di repo internal; cek mirror Sprint 0 |
| Redis dipakai bersama beban lain → antrean tidak stabil | R | Tinggi (kehilangan pesan) | Instance/DB Redis terpisah untuk gateway |
| Isi pesan sensitif (OTP) tersimpan penuh di audit log | S | Tinggi (compliance) | Redaksi isi OTP di audit, simpan hash/panjang saja |
| Tidak ada monitoring konsumen DLQ → pesan mati tanpa ada yang tahu | T | Sedang | Endpoint health melaporkan jumlah DLQ; alarm > 10 |

Legenda: T = tinggi, S = sedang, R = rendah.

---
