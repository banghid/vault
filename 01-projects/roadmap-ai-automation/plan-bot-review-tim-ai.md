# Plan: Bot PR Review + AI Project Team

| | |
|---|---|
| **Versi** | 0.2 (status per 2026-12-07) |
| **Owner** | Tech Lead, NSOC Automation |
| **Scope** | (1) Bot auto review PR GitHub; (2) Tim AI peran PM/SA/Dev/QA untuk project internal; (3) Second brain vault |
| **Environment** | VPS `aoservernic` untuk bot; tim AI jalan di sesi Hermes |
| **Status** | #1 SELESAI (live), #3 SELESAI, #2 belum mulai |

---

## 1. Ringkasan Tiga Inisiatif

| # | Inisiatif | Kompleksitas | Estimasi | Nilai | Status |
|---|---|---|---|---|---|
| 1 | Bot auto code review PR | Rendah | 1-2 hari | Waktu review berkurang, konsistensi check | SELESAI |
| 2 | Tim AI (PM/SA/Dev/QA) | Sedang-tinggi | 1-2 minggu (bertahap) | Brief -> artefak siap eksekusi, kurangi asimetri informasi | Belum mulai |
| 3 | Second brain (Obsidian vault + git) | Rendah | 1 hari | Memori jangka panjang bersama user dan Hermes, biaya 0 | SELESAI |

Urutan yang dipakai: #1 dulu (jalan sehari), #3 paralel, #2 bertahap per peran memakai vault sebagai sumber konteks.

---

## 2. Inisiatif 1 - Bot Auto Code Review PR

### 2.1 Alur (implementasi aktual)

```
cron Hermes tiap 15 menit (no_agent, script wrapper)
  -> GET /installation/repositories (access grant dari GitHub App)
  -> GET /repos/{repo}/pulls?state=open
  -> filter: requested_reviewers memuat REVIEWER, bukan draft, SHA belum pernah direview
  -> GET /repos/{repo}/pulls/{n} (Accept: vnd.github.v3.diff), potong 60.000 char
  -> POST 9router /v1/chat/completions (stream: false)
  -> POST /repos/{repo}/pulls/{n}/reviews (event: COMMENT)
  -> catat repo#pr -> headSha di state.json
```

### 2.2 Checklist review (system prompt)

- Bug nyata: null/undefined, off-by-one, race condition, resource leak
- Error handling: exception tertelan, transaksi tanpa rollback
- Security: SQL injection, kredensial hardcoded, auth bypass, input validation di trust boundary
- Query DB: full table scan, missing composite index, N+1
- Kinerja: loop di dalam query, payload besar
- Konvensi repo: struktur, naming, error format
- Test: perubahan logic tanpa test

Output: ringkasan 3-5 bullet + sebut file dan baris. Tidak menyarankan refactor yang tidak diminta.

### 2.3 Komponen (realisasi)

| Komponen | Implementasi |
|---|---|
| Trigger | Hermes cron `pr-review-bot`, `*/15 * * * *`, `no_agent`, deliver local |
| GitHub access | GitHub App `nsoc-pr-review-bot` (App ID 6092048, Installation 189887655), JWT -> access grant instalasi |
| Kunci App | `~/auto-code-review/*.private-key.pem`, chmod 600 |
| LLM | 9router `http://127.0.0.1:20128/v1`, combo `code-review` -> OpenCode Go, model ZDR 0 hari |
| Kredensial LLM | `~/.bot-keys/9router.env`, chmod 600 |
| State | `~/auto-code-review/state.json`, kunci `repo#pr` -> headSha |
| Idempotensi | SHA sama = dilewati. Push baru = review ulang |
| Rate limit | maks 3 PR per run |

### 2.4 Batasan penting

- Kebijakan data: kode keluar jaringan ke provider LLM. Model dipilih yang retensi 0 hari.
- Bot hanya komentar (`COMMENT`), tidak approve atau request-changes. Keputusan merge tetap manusia.
- PR draft dilewati.
- Diff di atas 60.000 karakter dipotong. Belum chunking per file.
- Respons LLM kosong = tidak posting, dicatat sebagai error.

### 2.5 Definition of Done

- [x] PR yang request review ke user dapat komentar review <= 15 menit
- [x] PR yang sudah direview tidak dikomentari ulang di SHA sama
- [x] Bot tidak pernah approve PR (hanya event COMMENT)
- [x] Log berjalan tersimpan (cron deliver local, `~/.hermes/cron/output/`)
- [x] Fail aman: error LLM/GitHub = tidak ada komentar terkirim
- [ ] Belum: dukung diff > 60.000 karakter (chunking per file)
- [ ] Belum: perluas App ke seluruh repo org

---

## 3. Inisiatif 2 - Tim AI (PM, SA, Senior Dev, QA)

### 3.1 Prinsip

1. Artefak, bukan chat. Setiap fase menghasilkan file di `01-projects/<slug>/`. Handoff = file.
2. Human gate. Tiap fase berhenti untuk sign-off user. Tidak ada fase lanjut otomatis.
3. Satu peran, satu tanggung jawab. PM tidak menulis kode. Dev tidak mengubah scope.
4. Scope freeze. PM agent menolak permintaan di luar brief; perubahan masuk backlog.

### 3.2 Struktur output per project

```
01-projects/<slug>/
  00-brief.md            # input dari user
  01-one-pager.md        # PM: problem, scope MVP, non-goals, metrik
  02-prd.md              # PM: user story, acceptance criteria
  03-arch.md             # SA: arsitektur, komponen, data flow
  04-ddl.md              # SA: skema DB, index
  05-api-spec.md         # SA: endpoint, request/response
  06-plan.md             # PM+Dev: task breakdown, t-shirt sizing
  07-impl-<task>.md      # Dev: diff/code + catatan
  08-test-plan.md        # QA: skenario (traceable ke acceptance criteria)
  09-test-report.md      # QA: hasil eksekusi
  10-signoff.md          # PM: checklist + status
```

### 3.3 Peran dan batasnya

| Peran | Input | Output | Dilarang |
|---|---|---|---|
| PM | brief | one-pager, PRD, task list, sign-off | menulis kode, mengubah arsitektur |
| SA | PRD | arsitektur, DDL, API spec, NFR | menulis kode produksi, menambah fitur |
| Senior Dev | arch + task | implementasi + self-test | mengubah scope, menambah dependency tanpa persetujuan |
| QA | PRD + acceptance criteria | test plan, test report | mengubah kode produksi |

### 3.4 Alur kerja

```
brief
  -> PM: 01, 02            [gate: user approve scope]
  -> SA: 03, 04, 05        [gate: user approve desain]
  -> Dev: 06, 07           [gate: PR per task, user review]
  -> QA: 08, 09            [gate: UAT 1-2 minggu]
  -> PM: 10 sign-off       [Go-Live]
```

Sesuai SDLC Gated Agile: waterfall di fase awal (scope + desain), sprint 2 minggu di implementasi, UAT ketat 1-2 minggu.

### 3.5 Mekanik eksekusi

- Satu orchestrator = sesi Hermes. Peran dijalankan via `delegate_task` (konteks terisolasi per peran, hanya ringkasan yang balik).
- Setiap subagent diberi: brief, artefak fase sebelumnya, batas peran, format output.
- Artefak ditulis ke file oleh orchestrator, bukan hanya dikembalikan sebagai teks.
- Gate = user bilang "lanjut" atau minta revisi. Status project di `01-projects/<slug>/status.md`.

### 3.6 Risiko dan mitigasi

| Risiko | Mitigasi |
|---|---|
| Agent menulis kode asal jalan | Acceptance criteria wajib dari PM; QA traceability matrix |
| Scope creep | PM agent menolak di luar brief; perubahan -> backlog |
| Artefak jadi template kosong | Wajib isi angka/metrik konkret, bukan placeholder |
| Halusinasi arsitektur | SA wajib rujuk constraint nyata (air-gapped, stack yang ada) |
| Biaya LLM besar | Per peran, ringkas artefak jadi <= 1 halaman handoff |
| Kode internal keluar jaringan | Model ZDR 0 hari, putuskan per project |

### 3.7 Definition of Done (fase 1 tim AI)

- [ ] Satu project pilot selesai sampai `10-signoff.md` dengan 4 peran aktif
- [ ] Tiap gate punya checklist yang user tanda tangan
- [ ] QA test plan traceable ke acceptance criteria PRD
- [ ] Tidak ada task dikerjakan tanpa ada di `06-plan.md`

---

## 4. Inisiatif 3 - Second Brain (Obsidian + Git + Hermes)

### Tujuan

Satu sumber catatan untuk user dan agent. Agent membaca konteks dari sini dan menulis ringkasan kembali, tanpa biaya langganan.

### Biaya

| Komponen | Biaya | Catatan |
|---|---|---|
| Obsidian app | 0 | Gratis untuk penggunaan pribadi |
| Plugin Obsidian Git | 0 | Open source |
| Repo git private | 0 | GitHub private |
| Obsidian Sync | tidak dipakai | Berbayar, tidak diperlukan |
| VPS / Hermes | sudah ada | Tidak ada biaya tambahan |

Catatan lisensi: penggunaan pribadi gratis. Kalau vault dipakai untuk kerja perusahaan, Obsidian meminta lisensi komersial.

### Arsitektur

```
Laptop (Obsidian + plugin Git)  <->  GitHub private  <->  VPS (Hermes)
```

Vault = folder Markdown + git. Tidak ada server baru.

### Struktur vault (aktual)

```
vault/
  AGENT.md              # aturan untuk Hermes
  00-inbox/             # catatan cepat
  01-projects/          # project aktif (bot-pr-review, roadmap-ai-automation, ...)
  02-areas/             # tanggung jawab berkelanjutan
  03-resources/         # referensi
  04-archive/           # selesai, read-only untuk agent
  finance/              # catatan keuangan
  agent/
    memory/
    notes/
```

### Aturan akses (anti-konflik)

| Folder | User | Hermes |
|---|---|---|
| `00-inbox/` | tulis | baca, pindahkan |
| `01-` s/d `03-` | tulis | baca |
| `finance/` | tulis | pindahkan dari inbox, baca |
| `04-archive/` | baca | tidak sentuh |
| `agent/` | baca | tulis |
| `AGENT.md` | tulis | baca |

### Alur sinkron (aktual)

1. Laptop: plugin Obsidian Git, auto commit-and-sync 10 menit, pull saat startup.
2. iPhone: kirim catatan ke Hermes Telegram, skill `vault-capture` menulis ke `00-inbox/` lalu commit + push.
3. VPS cron `vault-sync` tiap 60 menit: pull, proses inbox (routing ke 01-03 atau `finance/`), tulis ringkasan ke `agent/notes/`, commit, push.
4. VPS cron `vault-sync-summary` harian 20:00 WIB: satu ringkasan aktivitas 24 jam ke Telegram.

Catatan: frekuensi 30 menit dipertimbangkan lalu ditolak. Job routing = job LLM, mayoritas run "inbox kosong" = kuota LLM terbuang.

### Keamanan

- Repo private. Deploy key SSH read-write khusus repo ini.
- Pre-commit hook menolak commit yang memuat pola kredensial (kata sandi, kunci privat, kode akses).
- Jangan simpan kredensial atau isi `.env` di vault.
- Hook bisa false positive saat dokumentasi menyebut nama pola. Solusi: tulis ulang kalimat, jangan melemahkan hook.

### Definition of Done

- [x] Vault dibuat, `AGENT.md` ada, push ke remote private berhasil
- [x] Laptop dan VPS bisa pull dan push tanpa konflik
- [x] Hermes memindahkan satu catatan dari `00-inbox/` dan menulis ringkasan ke `agent/notes/`
- [x] Pre-commit hook menolak satu commit uji berisi pola kredensial
- [x] Riwayat git bersih dari kredensial

---

## 5. Roadmap

| Fase | Isi | Output | Status |
|---|---|---|---|
| **Minggu 1** | Bot PR review: App, cron, prompt, state | Live, review PR #65 terkirim | SELESAI |
| **Minggu 2** | Tim AI fase dokumen: PM + SA | One-pager, PRD, arsitektur untuk 1 project nyata | Berikutnya |
| **Minggu 3** | Tambah Dev + QA, gate manual | Implementasi 1 modul kecil end-to-end | Belum |
| **Minggu 4** | Evaluasi: akurasi review, kualitas artefak, biaya | Keputusan lanjut/setop per peran | Belum |

---

## 6. Keputusan yang Sudah Diambil

| # | Pertanyaan | Jawaban |
|---|---|---|
| 1 | Git host | GitHub cloud, org NSOC-Automation |
| 2 | Model LLM | Cloud via 9router, OpenCode Go, model ZDR 0 hari |
| 3 | Lokasi bot | VPS `aoservernic` |
| 4 | Auth GitHub | GitHub App (bukan PAT) |
| 5 | Repo pilot | `fbb-automation` |
| 6 | Remote vault | GitHub private |
| 7 | Catatan pribadi di VPS | Boleh, folder `finance/` di vault yang sama |
| 8 | Jumlah vault | Satu vault, pisah folder |
| 9 | Trigger bot | PR request review ke user (lead dev) |
| 10 | Jadwal bot | 15 menit |

### Keputusan Inisiatif 2 (sudah diambil 2026-12-07)

| # | Pertanyaan | Keputusan | Alasan |
|---|---|---|---|
| 1 | Bentuk tim AI | **Satu agent multi-peran** via `delegate_task` | Isolasi konteks sama dengan profile terpisah, tanpa biaya 4x system prompt/memory/cron. Handoff lewat file, jadi memori per peran tidak perlu persist |
| 2 | Trigger | **Brief di vault kanonik**, Telegram hanya cara cepat mengisi brief | Gate butuh artefak yang bisa dibaca ulang dan ditandatangani; chat tidak bisa |
| 3 | Output | **Vault kanonik**, GitHub Issue hanya handoff task ke programmer | Programmer hidup di GitHub; Issue hasil ekspor dari `06-plan.md`, bukan sumber kebenaran |

Konsekuensi: App `nsoc-pr-review-bot` perlu tambahan permission `issues: write` kalau Issue mau dibuat otomatis. Tanpa itu, issue dibuat manual oleh user.

---

## 7. Di Luar Scope (Fase 1)

- Auto-merge PR
- Agent deploy ke server tanpa approval manusia
- Agent menulis langsung ke DB produksi
- Self-improving agent tanpa gate
- Integrasi Jira/Confluence otomatis
- Obsidian Sync berbayar
- Plugin Obsidian pihak ketiga selain Git
