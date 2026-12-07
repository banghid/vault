# AUTOCALL — Dokumentasi Operasional (draft, berjalan)

**Status:** draft v0.1 — belum lengkap, sengaja dibuat bertahap
**Tujuan:** panduan untuk orang baru dan untuk dipakai saat lupa detail sistem
**Mulai dicatat:** 2026-12-06
**Sumber:** keterangan Tech Lead + pembacaan source code repo `NSOC-Automation/autocall`

Dokumen pendamping: `2026-12-06-autocall-arsitektur.md` (detail alur & temuan code).

---

## 1. Ringkasan singkat

Autocall menerima request HTTP dari aplikasi lain (INAP, AURA, IWFM, dan sistem
pemanggil lain), lalu memicu panggilan telepon otomatis ke nomor PIC melalui
Asterisk dan SBC. Suara yang didengar penerima adalah hasil text-to-speech,
bukan rekaman manual.

```
aplikasi pemanggil  →  autocall (API)  →  Asterisk (dialplan + AGI)  →  SBC  →  telepon PIC
```

---

## 2. Inventaris path deployment

| Komponen | Path | Keterangan |
|---|---|---|
| Aplikasi autocall | `/var/nodejs` | API utama, penerima request |
| Middleware | `/var/nodejs2` | Lapisan antara / service pendamping |
| Suara TTS (audio prompt) | `/var/lib/asterisk/sound/id/*tenant*` | Satu subfolder per tenant |
| Dialplan | `/etc/asterisk/extension_infrix.conf` | Definisi context & alur panggilan |

Catatan: penulisan path dialplan di sumber awal `extention_infrix.conf`.
Perlu dikonfirmasi mana yang benar saat akses ke server — jangan langsung
diasumsikan, karena salah satu akan gagal saat `reload`.

### Yang belum ada di inventaris

Belum tercatat, perlu dilengkapi:

- [ ] Path log aplikasi (stdout / file)
- [ ] Lokasi file konfigurasi koneksi database
- [ ] Lokasi skrip AGI (`start_agi`, `end_agi`)
- [ ] Lokasi file `.call` yang dipakai saat ini
      (source code memakai `/var/spool/asterisk/outgoing/`)
- [ ] Lokasi sertifikat TLS
- [ ] Mekanisme start/restart service (systemd unit / pm2 / supervisor)
- [ ] Path cadangan (backup) yang berlaku

---

## 3. Suara / audio (Text-to-Speech)

| Aspek | Nilai |
|---|---|
| Penyedia TTS | **ElevenLabs** |
| Nama suara | **Sara** |
| Format output | belum tercatat (perlu konfirmasi: wav / mp3 / slin, sample rate) |
| Lokasi simpan | `/var/lib/asterisk/sound/id/<tenant>/` |
| Penamaan file | belum tercatat |

### Pertanyaan terbuka — template mana yang statis, mana yang dinamis

**Status: BELUM DIJAWAB. Perlu ditanyakan ke pemilik sistem.**

Yang perlu dipastikan:

1. Daftar **template kalimat statis** — bagian yang sama untuk semua panggilan
   (mis. salam pembuka, penutup, instruksi). Ini bisa di-generate sekali lalu
   disimpan sebagai file audio tetap.
2. Daftar **template kalimat dinamis** — bagian yang berubah per panggilan
   (mis. nama site, kode tiket, root cause, durasi gangguan). Ini harus
   di-generate saat runtime atau dirakit dari potongan audio.
3. Cara penggabungan: apakah Asterisk memutar beberapa file berurutan,
   atau ada proses penyatuan audio sebelum diputar.
4. Apakah hasil TTS dinamis di-cache, dan berapa lama masa berlakunya.
5. Siapa yang berwenang mengubah teks template, dan lewat mekanisme apa.

Kotak isian untuk jawaban:

```
Template statis:
  - 

Template dinamis:
  - 

Cara penggabungan:


Cache TTL:


Pemilik teks template:

```

---

## 4. Database

| Database | Kegunaan | Dipakai oleh |
|---|---|---|
| `infrix` | Data PBX — autentikasi pemanggil, konfigurasi per-user, CDR, log API | Autocall / Asterisk |
| `integration_inap` | Integrasi data INAP | Middleware |
| `vandalism` | Data penanganan vandalism | Middleware |

Tabel penting di `infrix`:

| Tabel | Isi |
|---|---|
| `auth_user` | User pemanggil: `outbound_cid`, `trunk_name`, `prefix_out`, `start_agi`, `end_agi`, `cdr_db` |
| `log_api` | Riwayat request & respons API |
| `<cdr_db>` | Tabel CDR terpisah per aplikasi pemanggil |

Belum tercatat: struktur tabel `integration_inap` dan `vandalism`.

---

## 5. Dialplan

| Berkas | Isi |
|---|---|
| `/etc/asterisk/extension_infrix.conf` | Definisi context yang dipakai autocall |

Context yang dirujuk source code:

| Context | Dipakai endpoint |
|---|---|
| `${username}` (dinamis, per aplikasi) | `/infra/api/autocall` |
| `ovrs01_dev` | `/infra/api/vandalism` |
| `ovrs04_dev` | `/infra/api/fme` |
| `ovrs05_dev` | `/infra/api/autocall/enhancement` |

Belum tercatat: isi tiap context, nama trunk, urutan prioritas, penanganan
timeout, dan bagaimana AGI dipanggil.

---

## 6. Endpoint API (ringkas)

| Endpoint | Fungsi |
|---|---|
| `POST /infra/api/autocall` | Panggilan incident |
| `POST /infra/api/autocall/enhancement` | Panggilan enhancement + site counter |
| `POST /infra/api/vandalism` | Panggilan vandalism |
| `POST /infra/api/fme` | Panggilan FME |
| `POST /infra/api/sip-status` | Cek status peer SIP |

Port **3001 HTTPS**, autentikasi Basic Auth.

---

## 7. Runbook — tugas rutin

Bagian ini yang paling sering dicari saat lupa. Diisi bertahap.

### 7.1 Memeriksa apakah service hidup

```bash
# dari server autocall
ss -tlnp | grep 3001
curl -k -u <user>:<kredensial> https://127.0.0.1:3001/infra/api/sip-status \
  -H 'Content-Type: application/json' -d '{"sip":"<nama-peer>"}'
```

- [ ] Cara resmi cek status service (systemd? pm2?)
- [ ] Nama unit / proses yang benar

### 7.2 Melihat log

```bash
# lokasi log: BELUM TERCATAT
```

### 7.3 Cek status trunk / peer SIP di Asterisk

```bash
asterisk -rx 'sip show peers'
asterisk -rx 'sip show peer <nama-peer>'
```

### 7.4 Reload dialplan setelah mengubah `extension_infrix.conf`

```bash
asterisk -rx 'dialplan reload'
```

- [ ] Apakah reload aman dilakukan saat ada panggilan berjalan
- [ ] Perlu restart service setelah reload

### 7.5 Menambah tenant baru

Belum tercatat. Perlu diisi:

- [ ] Data apa saja yang harus dimasukkan ke `auth_user`
- [ ] Apakah perlu folder suara baru di `/var/lib/asterisk/sound/id/<tenant>/`
- [ ] Apakah perlu context baru di dialplan
- [ ] Apakah perlu tabel CDR baru
- [ ] Siapa yang menyiapkan audio TTS untuk tenant baru

### 7.6 Mengubah teks template TTS

Tergantung jawaban § 3 (statis vs dinamis). Belum bisa diisi.

- [ ] Prosedur generate audio
- [ ] Cara menaruh file ke folder tenant
- [ ] Cara verifikasi audio terpasang benar
- [ ] Cara rollback kalau audio baru bermasalah

### 7.7 Memeriksa panggilan yang gagal

```sql
-- riwayat request terakhir
SELECT calldate, username, api_name, api_request, api_response
FROM infrix.log_api
ORDER BY calldate DESC
LIMIT 20;

-- panggilan dengan status tertentu
SELECT call_id, dst, starttime, a_status
FROM <cdr_db>
WHERE starttime >= CURDATE()
ORDER BY starttime DESC
LIMIT 20;
```

- [ ] Daftar nilai `a_status` yang mungkin, dan artinya
- [ ] Siapa yang menangani kalau ada panggilan gagal berulang

---

## 8. Hal yang harus diperhatikan saat membuat / mengubah

Diambil dari pembacaan source code. Detail lengkap ada di
`2026-12-06-autocall-arsitektur.md` § 7.

Ringkas, untuk dipakai saat menulis perubahan baru:

1. **Jangan pernah menyusun perintah shell dari input pengguna.** Endpoint
   `sip-status` saat ini melakukannya — perlu diperbaiki, jangan ditiru.
2. **Validasi `call_id` sebelum dipakai sebagai nama file.** Saat ini belum.
3. **Jangan menanam kredensial database di source.** Saat ini tertanam.
4. **Cek duplikat `call_id` harus atomic.** Saat ini `SELECT` lalu tulis file,
   bisa lolos dua kali untuk request paralel.
5. **Pasang batas laju pemanggilan.** Tanpa batas, nomor PIC bisa di-spam.
6. **Setiap perubahan wajib tercatat di `log_api`** — itu satu-satunya jejak audit.

---

## 9. Catatan perubahan dokumen

| Tanggal | Perubahan |
|---|---|
| 2026-12-06 | Draft awal: path deployment, TTS ElevenLabs (Sara), daftar database, context dialplan, runbook kerangka |
