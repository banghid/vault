# Status: SMS & SMTP Gateway

| | |
|---|---|
| Slug | `sms-smtp-gateway` |
| Ukuran | M |
| Fase sekarang | PM (revisi 1 selesai) |
| Gate | **menunggu approve user** |

## Fase

| Fase | Artefak | Status | Gate |
|---|---|---|---|
| Brief | `00-brief.md` | selesai | — |
| PM | `01-one-pager.md`, `02-prd.md` | selesai (revisi 1) | **menunggu user** |
| SA | `03-arch.md`, `04-ddl.md`, `05-api-spec.md` | belum | — |
| Dev | `06-plan.md` | belum | — |
| QA | `08-test-plan.md` | belum | — |
| Sign-off | `10-signoff.md` | belum | — |

## Blocker

Tidak ada blocker PM. Tujuh pertanyaan brief sudah dijawab 2026-12-08.

Blocker yang pindah ke Sprint 0 (desain):
- D1: IP gateway harus terdaftar di allowlist relay SMTP
- D2: konfirmasi STARTTLS di port 25
- D3: endpoint + kredensial API provider SMS
- D4: alamat pengirim yang diizinkan relay

## Riwayat

- 2026-12-08: brief ditulis, commit `686e564`
- 2026-12-08: fase PM dijalankan
- 2026-12-08: revisi PM setelah 7 pertanyaan dijawab. Perubahan: prioritas antrean OTP masuk MVP (US-16), volume dikoreksi jadi ~50 SMS/hari, SMTP relay jadi port 25 tanpa auth
