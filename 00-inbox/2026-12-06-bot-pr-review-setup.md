# Bot PR Review: catatan setup

- Bentuk: GitHub App nsoc-pr-review-bot, org NSOC Automation
- Permission: Pull requests read/write, Contents read, Metadata read, webhook OFF
- Install: Only select repositories, mulai dari repo pilot
- Bot jalan: VPS aoservernic (cron polling)
- LLM: cloud, pakai model ZDR
- Scope review: PR yang request review ke saya (atau assignee, belum dipastikan)
- Rencana lengkap: PLAN_Bot_Review_dan_Tim_AI.md

## Besok pagi, kirim ke Hermes:
- App ID
- Installation ID
- Nama repo pilot
- Path .pem di VPS (folder kunci khusus bot, chmod 600)
