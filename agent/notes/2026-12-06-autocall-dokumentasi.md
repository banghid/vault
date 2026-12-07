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

### Prinsip: template mengikuti usecase, bukan satu naskah global

**Ini jawaban atas pertanyaan sebelumnya.** Tidak ada satu template yang berlaku
untuk semua panggilan. Setiap usecase autocall punya naskah sendiri, dan
komposisi statis/dinamisnya berbeda per usecase.

Artinya: daftar template **tidak bisa** dibuat sekali untuk semua. Yang benar
adalah matriks usecase × template.

### Matriks usecase → template

Tabel ini yang perlu diisi. Satu baris per usecase.

| Usecase / endpoint | Naskah | Bagian statis | Bagian dinamis | Lokasi audio |
|---|---|---|---|---|
| `/autocall` (incident) | | | | |
| `/autocall/enhancement` | | | | |
| `/vandalism` | | | | |
| `/fme` | | | | |

Catatan: `VVIPflag` di `/autocall` menghasilkan 6 kategori (`CRITICAL`, `USO`,
`GTR`, `VIP`, `GTR_VIP`, `IWFM`). Kalau naskahnya berbeda per kategori, tabel
di atas perlu dipecah lagi per flag.

### Pertanyaan per usecase

Untuk **setiap** usecase, jawab lima hal ini secara terpisah:

1. Naskah lengkap yang diucapkan (satu contoh utuh, dari awal sampai akhir)
2. Bagian mana yang tetap untuk semua panggilan pada usecase itu
3. Bagian mana yang berubah, dan field sumbernya dari request API mana
4. Cara merakit: putar beberapa file berurutan, atau satukan dulu jadi satu file
5. Siapa pemilik naskah usecase itu, dan lewat mekanisme apa perubahan dilakukan

### Yang tetap berlaku lintas usecase

Meski naskah beda-beda, empat hal ini sama untuk semua:

| Aspek | Nilai |
|---|---|
| Mesin TTS | ElevenLabs, suara **Sara** |
| Format audio | harus konsisten dengan yang sudah ada di folder tenant |
| Lokasi simpan | `/var/lib/asterisk/sound/id/<tenant>/` |
| Pemilik folder | user `asterisk`, permission `755` |

Kalau salah satu usecase memakai format audio berbeda dari yang lain, itu
temuan — dan perlu dicatat sebagai pengecualian, bukan aturan.

### Kotak isian

```
Usecase: /autocall (incident)
  Naskah utuh       : 
  Statis            : 
  Dinamis + sumber  : 
  Cara merakit      : 
  Pemilik naskah    : 

Usecase: /autocall/enhancement
  Naskah utuh       : 
  Statis            : 
  Dinamis + sumber  : 
  Cara merakit      : 
  Pemilik naskah    : 

Usecase: /vandalism
  Naskah utuh       : 
  Statis            : 
  Dinamis + sumber  : 
  Cara merakit      : 
  Pemilik naskah    : 

Usecase: /fme
  Naskah utuh       : 
  Statis            : 
  Dinamis + sumber  : 
  Cara merakit      : 
  Pemilik naskah    : 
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
