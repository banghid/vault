# Status: SMS & SMTP Gateway

| | |
|---|---|
| Slug | `sms-smtp-gateway` |
| Ukuran | M |
| Fase sekarang | SA (selesai) |
| Gate | **menunggu approve user** |

## Fase

| Fase | Artefak | Status | Gate |
|---|---|---|---|
| Brief | `00-brief.md` | selesai | — |
| PM | `01-one-pager.md`, `02-prd.md` | selesai (revisi 2) | **approved** |
| SA | `03-arch.md`, `04-ddl.md`, `05-api-spec.md` | selesai | **menunggu approve** |
| Dev | `06-plan.md` | belum | — |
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
| S1 | Reuse Redis existing atau container Redis kedua | **Container kedua** — `maxmemory-policy` level instance, tidak bisa per-pemakai. `allkeys-lru` bisa membuang item antrean |
| S2 | Arsip agregat harian sebelum purge 90 hari | Butuh keputusan compliance |
| S3 | Peppered hash untuk API key (`GW_KEY_PEPPER`) | Disetujui atau pakai SHA-256 biasa |
| S4 | Grant schema `gw` di PostgreSQL existing | Butuh koordinasi tim DB |

## Riwayat

- 2026-12-08: brief ditulis, commit `686e564`
- 2026-12-08: fase PM dijalankan
- 2026-12-08: revisi PM setelah 7 pertanyaan dijawab. Perubahan: prioritas antrean OTP masuk MVP (US-16), volume dikoreksi jadi ~50 SMS/hari, SMTP relay jadi port 25 tanpa auth
- 2026-12-08: revisi 2 — blocker jaringan ditutup (VM sudah proven konek ke 2 kanal). R9 & A11 ditutup. Gate PM bersih, siap approve
- 2026-12-08: **gate PM di-approve user.** Fase SA dimulai. Constraint baru: 1 VM saja, PostgreSQL pakai instance existing tim
- 2026-12-08: fase SA selesai. 3 dokumen: arsitektur (351 L), DDL (354 L), API spec (409 L). Redis list + BLMPOP, bukan broker. Rekonsiliasi Postgres→Redis menutup celah pesan hilang
