# Runbook: Setup GitHub App untuk Bot PR Review

Owner: Tech Lead. Target: org NSOC Automation. Hanya owner org atau yang punya izin membuat App.

## 1. Buat App
URL: https://github.com/organizations/<ORG>/settings/apps/new

- GitHub App name: nsoc-pr-review-bot
- Homepage URL: https://banghid.dev
- Webhook: Active OFF (bot polling, tanpa webhook)

## 2. Permission (Repository)

| Permission | Level |
|---|---|
| Pull requests | Read and write |
| Contents | Read-only |
| Metadata | Read-only (otomatis) |

Semua permission lain: No access. Organization permission: none.

Where can this app be installed: Only on this account.

## 3. Generate private key
App settings, Private keys, Generate a private key.
File .pem terunduh. Simpan, jangan kirim isinya ke chat.

## 4. Install ke org
App settings, Install App, pilih org NSOC Automation.
Only select repositories, pilih repo pilot dulu.
Perluas ke semua repo setelah pilot lolos.

## 5. Catat tiga nilai

| Nilai | Dari mana |
|---|---|
| App ID | halaman App, angka di About |
| Installation ID | URL setelah install: .../settings/installations/<ID> |
| Path .pem | lokasi file di VPS |

Taruh .pem di VPS, di folder kunci khusus bot:

    mkdir -p ~/.bot-keys && chmod 700 ~/.bot-keys
    mv <file>.pem ~/.bot-keys/ && chmod 600 ~/.bot-keys/*.pem

## 6. Kirim ke Hermes
- App ID
- Installation ID
- Nama repo pilot
- Path .pem di VPS

Jangan kirim isi .pem, dan jangan commit file .pem ke vault.

## Catatan
- Review request vs assignee: GitHub tidak punya "assigned to me" untuk review. Bot pakai review-requested. Assignee perlu dikonfirmasi.
- Bot hanya komentar. Tidak approve, tidak merge.
