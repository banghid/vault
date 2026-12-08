# Status: SMS & SMTP Gateway

| | |
|---|---|
| Slug | `sms-smtp-gateway` |
| Ukuran | M |
| Fase sekarang | PM (berjalan) |
| Gate | menunggu artefak PM |

## Fase

| Fase | Artefak | Status | Gate |
|---|---|---|---|
| Brief | `00-brief.md` | selesai | — |
| PM | `01-one-pager.md`, `02-prd.md` | selesai | **menunggu user** |
| SA | `03-arch.md`, `04-ddl.md`, `05-api-spec.md` | belum | — |
| Dev | `06-plan.md` | belum | — |
| QA | `08-test-plan.md` | belum | — |
| Sign-off | `10-signoff.md` | belum | — |

## Blocker

7 pertanyaan terbuka di `00-brief.md` belum dijawab. PM memakai `asumsi:` sementara.
Yang paling menentukan bentuk API: provider SMS (Q1), SMTP relay (Q2), volume (Q4).

## Riwayat

- 2026-12-08: brief ditulis, commit `686e564`
- 2026-12-08: fase PM dijalankan
