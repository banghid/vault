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
- Deploy: Docker Compose di belakang nginx, CI via Jenkins/Drone atau Ansible-over-SSH
- Stack usulan: NestJS + Redis (queue) + MariaDB (audit), konsisten dengan stack tim
- Firewall: expose hanya port gateway; egress ke provider dibatasi per tujuan (DOCKER-USER)

## Pertanyaan terbuka

1. Provider SMS yang dipakai sekarang apa? Satu atau lebih? Ada API HTTP-nya?
2. SMTP relay internal: host mana, auth-nya apa (IP allowlist / user-pass / TLS)?
3. Client pertama yang akan memakai siapa? (menentukan bentuk API & volume)
4. Perkiraan volume: SMS/hari, email/hari?
5. Perlu prioritas antrean (mis. OTP didahulukan dari notifikasi massal)?
6. Apakah perlu attachment untuk email di MVP?
7. Retensi audit log berapa lama? (kebijakan compliance)

## Referensi

- Pola: API gateway + provider adapter + outbox queue
- Terkait: `01-projects/bot-pr-review/` (pola service internal + GitHub App auth)

## Catatan gate

- [ ] Scope disetujui user
- [ ] Jawaban 7 pertanyaan terbuka
- [ ] Konfirmasi provider SMS & SMTP relay
- [ ] Sign-off API contract sebelum sprint 1
