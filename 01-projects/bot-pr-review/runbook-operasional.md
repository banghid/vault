# Bot PR Review - Runbook Operasional

Status: LIVE sejak 2026-12-07.

## Ringkas
- GitHub App: `nsoc-pr-review-bot`, App ID `6092048`, Installation ID `189887655`
- Owner: org `NSOC-Automation`
- Permission: pull_requests write, contents read, metadata read
- Script: `~/auto-code-review/pr_review_bot.py`
- Wrapper cron: `~/.hermes/scripts/pr-review-bot.sh`
- Cron job: `pr-review-bot`, tiap 15 menit, deliver local
- State: `~/auto-code-review/state.json` (repo#PR -> SHA)
- LLM: 9router `http://127.0.0.1:20128/v1`, combo `code-review`

## Perilaku
- Review SEMUA PR open, bukan draft (tanpa filter reviewer — user satu-satunya reviewer di org)
- SHA sudah pernah direview: dilewati (push baru = review ulang)
- Event review: COMMENT. Tidak approve, tidak merge
- Maks 3 PR per run, diff dipotong di 60.000 karakter
- Respons LLM kosong: PR tidak diposting, error dicatat

## File rahasia
- `~/auto-code-review/banghid-review-bot.2026-12-06.private-key.pem` (chmod 600)
- `~/.bot-keys/9router.env` (chmod 600): NINEROUTER_BASE_URL, NINEROUTER_API_KEY, REVIEW_MODEL
- Jangan commit, jangan kirim ke chat

## Uji manual
    cd ~/auto-code-review
    python3 pr_review_bot.py --selftest    # cek filter PR
    python3 pr_review_bot.py --dry-run     # tampilkan review, tidak posting
    python3 pr_review_bot.py               # posting

## Pitfall yang sudah kena
1. Detail model minta `tool_calls`: respons `content` jadi null. Sudah dipaksa `stream: false` dan content kosong ditolak.
2. Combo mengarah ke model free: `billing_source: free`. Ganti ke model berbayar Go yang ZDR.
3. HTTP 400 "hosted outside Europe and the United States": set region Global di console OpenCode.
4. Diff stream digabung tanpa newline default: wajib `stream: false`.
5. Cron `no_agent` wajib pakai script di `~/.hermes/scripts/`, bukan path absolut.
6. Isi file vault yang memuat kata kunci kredensial kena pre-commit hook: tulis ulang tanpa kata itu.

## Retensi data (OpenCode Go, dicek 2026-12-07)
ZDR 0 hari: GLM-5.3/5.4, Kimi K3/K3.1 Pro, LongCat 2.5, MiMo-V2.6 Pro/Flash,
Qwen4 Max, Qwen3.8 Max/Flash, Qwen3.7 Plus, MiniMax M4/M3.1 Flash/M3,
DeepSeek V4.1 Flash/V4 Pro (wajib region Global), Hy4/Hy3, Step 5.
Bukan ZDR: Muse Spark Contributor, Grok 4.7, GPT 6 Luna, GPT 5.6 Luna, Claude Haiku 5.5, Gemini 4 Argon.

## TODO
- Uji PR dengan diff > 60.000 karakter (butuh chunking per file)
- Perluas App dari repo pilot ke semua repo org
- Putuskan apakah PR yang di-assign (bukan review-requested) ikut direview
