# Status: SMS & SMTP Gateway

| | |
|---|---|
| Slug | `sms-smtp-gateway` |
| Ukuran | M |
| Fase sekarang | Dev (selesai) |
| Gate | **menunggu approve user** |

## Fase

| Fase | Artefak | Status | Gate |
|---|---|---|---|
| Brief | `00-brief.md` | selesai | — |
| PM | `01-one-pager.md`, `02-prd.md` | selesai (revisi 2) | **approved** |
| SA | `03-arch.md`, `04-ddl.md`, `05-api-spec.md` | selesai | **approved** |
| Dev | `06-plan.md` | selesai | **menunggu approve** |
| QA | `08-test-plan.md` | belum | — |
| Sign-off | `10-signoff.md` | belum | — |

## Blocker

**Tidak ada blocker.** Konektivitas sudah terbukti di VM target.

Item non-blocker yang dicek saat implementasi:
- C1: apakah relay port 25 menerima STARTTLS
- C2: alamat pengirim (sender) yang diizinkan relay
- C3: endpoint + kredensial API provider SMS

## Keputusan terbuka dari SA (butuh jawaban user)

| # | Keputusan | Rekomendasi SA |
|---|---|---|
| ~~S1~~ | ~~Reuse Redis existing~~ **DIPUTUSKAN**: container Redis kedua | `fbb-redis` milik aplikasi lain, `maxmemory-policy` level instance |
| ~~S2~~ | ~~Arsip agregat harian~~ **DIPUTUSKAN**: perlu arsip | Tabel `audit_daily` diisi job purge sebelum DELETE |
| ~~S3~~ | ~~Pepper untuk hash API key~~ **DIPUTUSKAN**: pakai pepper (`GW_KEY_PEPPER`) | Hash = SHA-256(pepper ‖ key), pepper hanya di env, tidak di DB |
| ~~S4~~ | ~~Grant schema `gw`~~ **DIPUTUSKAN**: user punya akses root, create DB + user khusus sendiri | User khusus grant hanya di schema `gw` |

## Riwayat

- 2026-12-08: brief ditulis, commit `686e564`
- 2026-12-08: fase PM dijalankan
- 2026-12-08: revisi PM setelah 7 pertanyaan dijawab. Perubahan: prioritas antrean OTP masuk MVP (US-16), volume dikoreksi jadi ~50 SMS/hari, SMTP relay jadi port 25 tanpa auth
- 2026-12-08: revisi 2 — blocker jaringan ditutup (VM sudah proven konek ke 2 kanal). R9 & A11 ditutup. Gate PM bersih, siap approve
- 2026-12-08: **gate PM di-approve user.** Fase SA dimulai. Constraint baru: 1 VM saja, PostgreSQL pakai instance existing tim
- 2026-12-08: fase SA selesai. 3 dokumen: arsitektur (351 L), DDL (354 L), API spec (409 L). Redis list + BLMPOP, bukan broker. Rekonsiliasi Postgres→Redis menutup celah pesan hilang
- 2026-12-08: **gate SA di-approve user.** S1 Redis terpisah, S2 audit_daily wajib, S3 pepper dipakai, S4 user root siap create DB. Fase SA ditutup, lanjut Dev
