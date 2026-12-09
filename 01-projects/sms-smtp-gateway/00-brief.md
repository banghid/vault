# Brief: SMS & SMTP Gateway

| | |
|---|---|
| Slug | `sms-smtp-gateway` |
| Pemilik | Wahid (Tech Lead) |
| Target selesai | TBD — kandidat MVP 3–4 sprint |
| Ukuran (T-shirt) | **M** (1 service + queue + audit; tanpa UI dulu) |

## Problem

Setiap aplikasi internal yang butuh kirim SMS atau email harus mengurus integrasi
sendiri-sendiri: koordinasi vendor, pengadaan kredensial, buka akses firewall,
dan approval birokrasi per server. Prosesnya lambat dan berulang untuk tiap
aplikasi baru — padahal kebutuhan teknisnya identik.

Dampak: delivery aplikasi tertahan di urusan administratif, bukan di engineering.
Kredensial tersebar di banyak server, tidak ada satu titik audit siapa mengirim apa.

## User terdampak

| Peran | Kebutuhan |
|---|---|
| Developer aplikasi internal | Kirim SMS/email lewat satu endpoint, tanpa urus vendor |
| Tim platform / infra | Satu titik kontrol kredensial & firewall |
| Auditor / compliance | Riwayat pengiriman: siapa, ke siapa, isi, status |
| Vendor SMS / mail admin | Kredensial hanya dipegang gateway, bukan tiap app |

## Scope MVP 1.0

- REST API tunggal: `POST /v1/sms` dan `POST /v1/email`
- Auth per-aplikasi via API key (bukan LDAP) — satu key per client app
- Provider abstraction: minimal 1 provider SMS + 1 SMTP relay aktif, siap tambah provider ke-2
- Queue + retry: Redis sebagai antrean, retry dengan backoff, dead-letter setelah N percobaan
- Idempotency: client kirim `request_id`, pengiriman ganda tidak terjadi
- Delivery status: `queued` → `sent` → `delivered` / `failed`, bisa di-poll per `request_id`
- Audit log: siapa (app), kapan, tujuan, status, biaya bila ada
- Rate limit per API key
- Health & readiness endpoint untuk monitoring

## Non-goals (eksplisit)

- **Tidak ada UI web** di MVP. Konfigurasi via file + CLI admin.
- Tidak menerima SMS masuk (inbound) — outbound saja
- Tidak jadi mail server / mailbox; hanya relay
- Tidak mengelola template konten tingkat lanjut (versi, approval) — client kirim isi final
- Tidak multi-tenant billing
- Tidak ada portal self-service pendaftaran API key — onboarding manual oleh tim platform

## Metrik sukses

- Aplikasi baru bisa kirim SMS/email dalam **< 1 hari**, tanpa pengadaan kredensial baru
- 0 kredensial vendor tersebar di server aplikasi
- > 99% request punya status akhir tercatat (tidak ada yang hilang diam-diam)
- Semua pengiriman bisa ditelusuri balik ke aplikasi pengirim

## Constraint

- Environment: air-gapped / on-premise, **tanpa internet** di VM
- Integrasi: provider SMS (vendor existing, TBD) + SMTP relay internal (TBD)
- Auth: API key per aplikasi. **Identity gap**: app vendor/outsourced tidak punya akun LDAP/SIAD → key dikelola manual, rotasi terjadwal, scope per key
- Deploy: Docker Compose di belakang nginx. **Tanpa registry internal** (belum tersedia dari
  perusahaan): image dibangun di mesin build → `docker save` jadi satu `.tar.gz` → dikirim ke VM
  (scp/FTP) → `docker load` → `TAG=<tag> docker compose up -d` dengan file env production di VM
- Stack usulan: NestJS + Redis (queue) + **PostgreSQL** (audit), konsisten dengan stack tim

### Topologi deployment (terkonfirmasi 2026-12-08)

- **Satu VM saja.** App + Redis + worker berjalan di host yang sama.
- **PostgreSQL memakai instance existing milik tim**, bukan DB baru di VM. Gateway hanya
  memakai satu schema/database terpisah di instance itu.
- Konsekuensi: DB tidak ikut mati kalau VM mati, tapi app dan Redis tetap satu titik.
- Firewall: expose hanya port gateway; egress ke provider dibatasi per tujuan (DOCKER-USER)

### Konektivitas (terkonfirmasi 2026-12-08)

Service akan berjalan di **VM yang sudah terbukti bisa konek ke kedua kanal**:
API provider SMS dan SMTP relay `relay.telkomsel.co.id:25`. Artinya allowlist relay,
egress firewall, dan jalur jaringan sudah tervalidasi di VM tersebut — bukan asumsi lagi.

Yang tetap harus dicek saat implementasi (bukan blocker):
- Apakah relay port 25 menerima STARTTLS
- Alamat pengirim (sender) yang diizinkan relay

## Jawaban pertanyaan terbuka (2026-12-08)

| # | Pertanyaan | Jawaban |
|---|---|---|
| 1 | Provider SMS | **Satu provider**, berbentuk **API HTTP** |
| 2 | SMTP relay | Host `relay.telkomsel.co.id`, IP `10.38.37.73`, **port 25**, **tanpa autentikasi** (IP allowlist) |
| 3 | Client pertama | Tim internal sendiri — verifikasi identitas dengan kirim OTP via SMS atau email |
| 4 | Volume | Kecil: **~50 SMS/hari**, tidak rutin. Use case saat ini hanya OTP internal satu aplikasi |
| 5 | Prioritas antrean | **Ya — OTP didahulukan** |
| 6 | Attachment email di MVP | **Belum perlu** |
| 7 | Retensi audit log | **90 hari** di DB operasional, sisanya masuk arsip |

### Dampak jawaban terhadap scope

- **Prioritas antrean masuk MVP** (sebelumnya non-goal). Perlu 2 lane: `otp` (tinggi) dan `bulk` (normal).
- **Volume kecil** → sizing Redis/worker sederhana, rate limit longgar. Tidak perlu tuning throughput.
- **SMTP port 25 tanpa auth** → relay mengandalkan IP allowlist. Gateway harus punya IP statis dan
  koneksi hanya ke `10.38.37.73:25`. Tidak ada TLS di port 25 (STARTTLS opsional, perlu konfirmasi tim mail).
- **Tidak ada TLS/auth di SMTP** menaikkan risiko penyadapan di jalur internal → catat sebagai risiko,
  mitigasi: jalur VLAN internal + tidak mengirim isi sensitif selain OTP.

## Referensi

- Pola: API gateway + provider adapter + outbox queue
- Terkait: `01-projects/bot-pr-review/` (pola service internal + GitHub App auth)

## Catatan gate

- [ ] Scope disetujui user
- [ ] Jawaban 7 pertanyaan terbuka
- [ ] Konfirmasi provider SMS & SMTP relay
- [ ] Sign-off API contract sebelum sprint 1
