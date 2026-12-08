# Status: SMS & SMTP Gateway

| | |
|---|---|
| Slug | `sms-smtp-gateway` |
| Ukuran | M |
| Fase sekarang | SA (berjalan) |
| Gate | menunggu artefak SA |

## Fase

| Fase | Artefak | Status | Gate |
|---|---|---|---|
| Brief | `00-brief.md` | selesai | — |
| PM | `01-one-pager.md`, `02-prd.md` | selesai (revisi 2) | **menunggu approve** |
| SA | `03-arch.md`, `04-ddl.md`, `05-api-spec.md` | berjalan | menunggu user |
| Dev | `06-plan.md` | belum | — |
| QA | `08-test-plan.md` | belum | — |
| Sign-off | `10-signoff.md` | belum | — |

## Blocker

**Tidak ada blocker.** Semua pertanyaan brief terjawab dan konektivitas sudah terbukti:
service akan jalan di VM yang sudah tervalidasi konek ke API provider SMS dan
SMTP relay `relay.telkomsel.co.id:25`.

Item non-blocker yang dicek saat implementasi:
- C1: apakah relay port 25 menerima STARTTLS
- C2: alamat pengirim (sender) yang diizinkan relay
- C3: endpoint + kredensial API provider SMS

## Riwayat

- 2026-12-08: brief ditulis, commit `686e564`
- 2026-12-08: fase PM dijalankan
- 2026-12-08: revisi PM setelah 7 pertanyaan dijawab. Perubahan: prioritas antrean OTP masuk MVP (US-16), volume dikoreksi jadi ~50 SMS/hari, SMTP relay jadi port 25 tanpa auth
- 2026-12-08: revisi 2 — blocker jaringan ditutup (VM sudah proven konek ke 2 kanal). R9 & A11 ditutup. Gate PM bersih, siap approve
- 2026-12-08: **gate PM di-approve user.** Fase SA dimulai. Constraint baru: 1 VM saja, PostgreSQL pakai instance existing tim
