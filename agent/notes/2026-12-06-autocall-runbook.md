# AUTOCALL — Runbook Operasional

**Status:** draft v0.1 — sebagian langkah masih perlu diverifikasi di server
**Untuk:** operator NSOC Automation, dan untuk diri sendiri saat lupa
**Pendamping:** `2026-12-06-autocall-dokumentasi.md` (inventaris & konteks),
`2026-12-06-autocall-arsitektur.md` (alur code & temuan)

**Cara pakai dokumen ini:** setiap blok kode bisa langsung dijalankan. Bagian
bertanda `[VERIFIKASI]` belum dikonfirmasi di server — jalankan perintah
penemuan di § 0 dulu, lalu ganti isinya dengan hasil sebenarnya.

---

## 0. Penemuan awal — jalankan sekali, catat hasilnya

Kalau baru pegang server ini, jalankan blok ini. Hasilnya mengisi semua
`[VERIFIKASI]` di bawah.

```bash
# 1. service apa yang jalan
systemctl list-units --type=service --state=running | grep -iE 'node|asterisk|autocall'
pm2 list 2>/dev/null

# 2. proses node & port
ss -tlnp | grep -E '3001|3000'
ps -ef | grep -i '[n]ode'

# 3. lokasi direktori
ls -la /var/nodejs /var/nodejs2 2>&1 | head -40

# 4. nama file dialplan yang sebenarnya
ls -la /etc/asterisk/ | grep -iE 'infrix|extension'

# 5. folder audio per tenant
ls -la /var/lib/asterisk/sound/id/

# 6. konfigurasi DB (cari file env / config, jangan cetak isinya ke chat)
ls -la /var/nodejs/.env /var/nodejs2/.env 2>/dev/null
ls -la /var/nodejs/config* /var/nodejs2/config* 2>/dev/null

# 7. skrip AGI
ls -la /var/lib/asterisk/agi-bin/ 2>/dev/null

# 8. sertifikat TLS
ls -la /var/nodejs/*.crt /var/nodejs/*.key 2>/dev/null

# 9. versi
node -v; asterisk -V
```

Catat hasilnya di § 10 (lembar isian) supaya tidak perlu mengulang.

---

## 1. Cek apakah service hidup

### 1.1 Port listen

```bash
ss -tlnp | grep 3001
```

Harus muncul proses node mendengarkan `:3001`. Kalau kosong → service mati.

### 1.2 Proses

```bash
ps -ef | grep -i '[n]ode'
```

`[n]ode` dengan kurung siku mencegah `grep` memunculkan dirinya sendiri.

### 1.3 Lewat systemd `[VERIFIKASI]`

```bash
systemctl status autocall --no-pager
# nama unit belum dipastikan; cari dulu:
systemctl list-units --all | grep -i node
```

### 1.4 Lewat pm2 `[VERIFIKASI]`

```bash
pm2 list
pm2 describe <nama-proses>
```

### 1.5 Uji endpoint dari dalam server

```bash
# ganti <user> dan kredensial dengan yang berlaku; jangan tulis di chat
curl -k -u '<user>:<kredensial>' \
  -H 'Content-Type: application/json' \
  -d '{"sip":"<nama-peer>"}' \
  https://127.0.0.1:3001/infra/api/sip-status
```

- `-k` hanya untuk uji lokal dengan sertifikat internal
- Respons wajar: `{"sip":"...","status":"OK"}`

**Jangan pakai endpoint `/autocall` untuk uji hidup** — itu benar-benar
menelpon orang.

---

## 2. Melihat log

### 2.1 Kalau pakai systemd

```bash
journalctl -u <nama-unit> -n 100 --no-pager
journalctl -u <nama-unit> -f          # ikuti realtime
journalctl -u <nama-unit> --since '1 hour ago' --no-pager
```

### 2.2 Kalau pakai pm2

```bash
pm2 logs <nama-proses> --lines 100
pm2 logs <nama-proses> --err         # hanya error
```

### 2.3 Kalau log ditulis ke file `[VERIFIKASI]`

```bash
ls -la /var/nodejs/*.log /var/log/autocall* 2>/dev/null
tail -f /var/nodejs/*.log
```

### 2.4 Log audit dari database (paling andal)

Log aplikasi bisa hilang saat restart. Tabel `log_api` menyimpan semua request.

```sql
-- request terakhir
SELECT calldate, username, api_name,
       LEFT(api_request, 200)  AS request,
       LEFT(api_response, 200) AS response
FROM infrix.log_api
ORDER BY calldate DESC
LIMIT 20;
```

```sql
-- hanya yang gagal
SELECT calldate, username, api_name, api_response
FROM infrix.log_api
WHERE api_response LIKE '%failed%'
ORDER BY calldate DESC
LIMIT 50;
```

```sql
-- pemakaian per aplikasi hari ini
SELECT username, api_name, COUNT(*) AS jumlah
FROM infrix.log_api
WHERE calldate >= CURDATE()
GROUP BY username, api_name
ORDER BY jumlah DESC;
```

---

## 3. Cek Asterisk

### 3.1 Service

```bash
systemctl status asterisk --no-pager
asterisk -rx 'core show uptime'
```

### 3.2 Peer SIP / trunk

```bash
# semua peer
asterisk -rx 'sip show peers'

# satu peer
asterisk -rx 'sip show peer <nama-peer>'

# ringkas, hanya yang bermasalah
asterisk -rx 'sip show peers' | grep -viE 'OK|Unmonitored'
```

Arti status yang umum:

| Status | Arti | Tindakan |
|---|---|---|
| `OK` | peer terdaftar & bisa dihubungi | — |
| `UNREACHABLE` | host hidup tapi tidak merespons SIP | cek jaringan ke SBC |
| `UNKNOWN` | belum pernah dihubungi | normal kalau baru reload |
| `LAGGED` | respons lambat | cek beban / jaringan |
| `UNMONITORED` | tidak dipantau (biasanya trunk statis) | normal |

### 3.3 Channel yang sedang aktif

```bash
asterisk -rx 'core show channels'
asterisk -rx 'core show channels verbose'
```

### 3.4 Panggilan yang sedang berjalan

```bash
asterisk -rx 'sip show channels'
```

---

## 4. Melacak satu panggilan

Ini yang paling sering dibutuhkan saat ada laporan "PIC tidak ditelpon".

### 4.1 Cari berdasarkan `call_id`

```sql
SELECT call_id, trx_id, username, starttime, ticket_id, dst,
       a_status, flag_type
FROM infrix.<cdr_db>
WHERE call_id = '<call_id>';
```

`<cdr_db>` berbeda per aplikasi — ambil dari `auth_user`:

```sql
SELECT username, cdr_db, trunk_name, prefix_out
FROM infrix.auth_user
WHERE username = '<username>';
```

### 4.2 Kalau `call_id` tidak ditemukan

Berarti request tidak pernah sampai, atau ditolak lebih awal:

```sql
SELECT calldate, username, api_request, api_response
FROM infrix.log_api
WHERE api_request LIKE '%<call_id>%'
ORDER BY calldate DESC
LIMIT 5;
```

Kemungkinan hasil:

| Temuan | Arti |
|---|---|
| Tidak ada di `log_api` | request tidak sampai ke server — cek jaringan / firewall pengirim |
| Ada di `log_api`, `failed` | ditolak: kredensial salah, `call_id` duplikat, atau parameter kurang |
| Ada di `log_api` sukses, tidak ada di CDR | file `.call` gagal ditulis — cek permission direktori spool |
| Ada di CDR, `a_status = NO ANSWER` | panggilan keluar tapi tidak dijawab — cek trunk & nomor tujuan |

### 4.3 Pantau panggilan realtime

```bash
# ikuti kejadian Asterisk
asterisk -rx 'core set verbose 3'
asterisk -rx 'core set debug 0'

# lihat log Asterisk
tail -f /var/log/asterisk/full
```

Kembalikan ke normal setelah selesai:

```bash
asterisk -rx 'core set verbose 0'
```

**Jangan biarkan verbose 3 menyala** — log cepat membengkak dan bisa memenuhi disk.

---

## 5. Reload dialplan

### 5.1 Setelah mengubah file dialplan

```bash
# 1. cek sintaks dulu, jangan langsung reload
asterisk -rx 'dialplan reload'
```

Kalau ada error sintaks, Asterisk menolak dan tetap memakai dialplan lama —
aman, tapi perubahan tidak berlaku.

### 5.2 Verifikasi context terpasang

```bash
# context yang dipakai autocall
asterisk -rx 'dialplan show ovrs01_dev'
asterisk -rx 'dialplan show ovrs04_dev'
asterisk -rx 'dialplan show ovrs05_dev'

# context dinamis per aplikasi
asterisk -rx 'dialplan show <username>'
```

### 5.3 Verifikasi ekstensi tertentu

```bash
asterisk -rx 'dialplan show 20004<nomor>@from-ovrs'
```

### 5.4 Apakah reload aman saat ada panggilan berjalan

`dialplan reload` **tidak** memutus panggilan yang sedang berjalan. Panggilan
aktif menyelesaikan dialplan versi lama. Panggilan baru memakai versi baru.

Yang **berbahaya** adalah `core restart now` atau `module reload` saat ada
panggilan — itu memutus semua.

**Aturan:** reload dialplan boleh kapan saja. Restart Asterisk jangan, kecuali
darurat.

### 5.5 Kalau reload tidak berefek

```bash
# pastikan file yang diubah memang yang dibaca
asterisk -rx 'dialplan show' | head -20
grep -n 'infrix' /etc/asterisk/extensions.conf
```

Sering kejadian: file yang diedit tidak di-`#include` dari `extensions.conf`.

---

## 6. Restart service

### 6.1 Kalau pakai systemd

```bash
systemctl restart <nama-unit>
systemctl status <nama-unit> --no-pager
```

### 6.2 Kalau pakai pm2

```bash
pm2 restart <nama-proses>
pm2 logs <nama-proses> --lines 50
```

### 6.3 Sebelum restart — cek panggilan aktif

```bash
asterisk -rx 'core show channels' | tail -3
```

Kalau ada panggilan aktif dan kamu me-restart Asterisk, panggilan terputus.
Restart aplikasi node **tidak** memutus panggilan yang sudah berjalan (karena
panggilan ditangani Asterisk), tapi request baru akan gagal selama downtime.

### 6.4 Setelah restart — verifikasi

```bash
ss -tlnp | grep 3001
tail -20 <log-file>
```

Cari pesan `HTTPS Server is running on port 3001`.

---

## 7. Menambah tenant / aplikasi pemanggil baru

### 7.1 Yang harus disiapkan

| # | Item | Di mana |
|---|---|---|
| 1 | Baris di `auth_user` | DB `infrix` |
| 2 | Tabel CDR baru | DB `infrix` |
| 3 | Context dialplan | `/etc/asterisk/<file dialplan>` |
| 4 | Folder audio tenant | `/var/lib/asterisk/sound/id/<tenant>/` |
| 5 | Trunk & `outbound_cid` | konfigurasi Asterisk |

### 7.2 Isi baris `auth_user`

Kolom yang wajib benar:

```
username        nama aplikasi pemanggil (juga jadi nama Context di dialplan)
kredensial      hash bcrypt, bukan teks biasa
outbound_cid    nomor yang tampil sebagai pemanggil
trunk_name      trunk yang dipakai keluar
prefix_out      awalan nomor keluar
start_agi       skrip AGI awal
end_agi         skrip AGI akhir
cdr_db          nama tabel CDR untuk aplikasi ini
```

Buat hash bcrypt (jangan simpan teks biasa):

```bash
node -e "console.log(require('bcryptjs').hashSync(process.argv[1], 10))" '<kredensial>'
```

### 7.3 Buat tabel CDR

Struktur mengikuti tabel CDR yang sudah ada. Ambil contoh:

```sql
SHOW CREATE TABLE infrix.<cdr_db_yang_sudah_ada>;
```

Lalu buat salinan dengan nama baru. **Pastikan `call_id` diberi unique index** —
ini yang mencegah panggilan ganda:

```sql
ALTER TABLE infrix.<cdr_db_baru>
  ADD UNIQUE KEY uk_call_id (call_id);
```

> Catatan: tabel lama kemungkinan belum punya unique index ini. Lihat
> `2026-12-06-autocall-arsitektur.md` § 7.4 soal risiko panggilan ganda.

### 7.4 Tambah context dialplan

Context name **harus sama persis** dengan `username` di `auth_user`, karena
source code menulis `Context: ${req_username}`.

Setelah menambah:

```bash
asterisk -rx 'dialplan reload'
asterisk -rx 'dialplan show <username>'
```

### 7.5 Folder audio

```bash
mkdir -p /var/lib/asterisk/sound/id/<tenant>
chown asterisk:asterisk /var/lib/asterisk/sound/id/<tenant>
chmod 755 /var/lib/asterisk/sound/id/<tenant>
```

### 7.6 Uji

```bash
# 1. cek context terpasang
asterisk -rx 'dialplan show <username>'

# 2. kirim satu request uji ke nomor internal sendiri
curl -k -u '<user>:<kredensial>' \
  -H 'Content-Type: application/json' \
  -d '{"call_id":"TEST-001","dst":"<nomor-internal-kamu>"}' \
  https://127.0.0.1:3001/infra/api/autocall

# 3. cek CDR
#    SELECT * FROM infrix.<cdr_db> WHERE call_id='TEST-001';
```

---

## 8. Mengubah audio / template suara

**Prinsip: naskah berbeda per usecase.** Tidak ada satu template untuk semua
panggilan. Sebelum mengubah apa pun, pastikan dulu kamu sedang mengubah
usecase yang mana — `incident`, `enhancement`, `vandalism`, atau `fme`.

Naskah tiap usecase bisa beda panjang, beda struktur, dan beda cara perakitannya.
Detail per usecase: § 3 dokumen pendamping (`2026-12-06-autocall-dokumentasi.md`).

### 8.1 Langkah 0 — identifikasi usecase & tenant dulu

```bash
# tenant mana saja yang ada
ls -la /var/lib/asterisk/sound/id/

# isi satu tenant, lihat pola penamaan
ls -la /var/lib/asterisk/sound/id/<tenant>/ | head -40

# cek format audio yang berlaku di tenant itu
file /var/lib/asterisk/sound/id/<tenant>/*.wav | head -5
```

Dari hasil ini kamu tahu: apakah naskahnya dipecah jadi banyak file kecil
(statis + potongan), atau satu file panjang per usecase.

**Jangan menebak format.** Samakan dengan file yang sudah ada di tenant yang sama.
Kalau usecase lain memakai format berbeda, itu pengecualian yang harus dicatat.

### 8.2 Kalau audio statis (satu file, tidak berubah)

```bash
T=/var/lib/asterisk/sound/id/<tenant>
F=<nama-file>

# 1. backup dulu — wajib
cp "$T/$F" "$T/$F.bak-$(date +%F)"

# 2. taruh file baru (timpa)
#    owner & permission harus sama dengan file lama
chown asterisk:asterisk "$T/$F"
chmod 644 "$T/$F"

# 3. verifikasi terpasang & bisa dibaca
ls -la "$T/$F"
asterisk -rx 'core show sounds' | grep <tenant>
```

Tidak perlu reload Asterisk — file audio dibaca saat diputar.

### 8.3 Kalau audio dirakit dari potongan

Yang perlu diverifikasi sebelum mengubah:

```bash
# potongan mana yang dipakai usecase ini → ada di dialplan
asterisk -rx 'dialplan show ovrs01_dev' | grep -i play
asterisk -rx 'dialplan show ovrs04_dev' | grep -i play
asterisk -rx 'dialplan show ovrs05_dev' | grep -i play
```

Urutan `Playback()` / `Background()` di dialplan menentukan urutan potongan.
Kalau mengubah isi satu potongan, semua usecase yang memakai potongan itu ikut
berubah — **cek dulu siapa saja pemakainya**:

```bash
grep -rn '<nama-file>' /etc/asterisk/
```

### 8.4 Kalau audio di-generate saat runtime (TTS dinamis)

Belum bisa diisi — perlu konfirmasi dulu apakah modelnya:

- generate ke file lalu putar, atau
- rakit dari potongan statis (nama site, digit angka, kode tiket), atau
- stream langsung ke channel

Kalau hasil TTS disimpan sementara, wajib diketahui: lokasi cache, masa berlaku,
dan apa yang terjadi kalau cache penuh. Perlu ditanyakan ke pemilik sistem.

### 8.5 Verifikasi audio terpasang

```bash
# daftar sound yang dikenali Asterisk
asterisk -rx 'core show sounds' | grep <tenant>

# uji putar ke extension internal sendiri (jangan ke nomor PIC)
# dari CLI Asterisk:
#   channel originate Local/<ext-internal>@<context> application Playback <file>
```

### 8.6 Rollback

```bash
T=/var/lib/asterisk/sound/id/<tenant>
F=<nama-file>

ls -la "$T/$F".bak-*          # lihat backup yang ada
cp "$T/$F.bak-<tanggal>" "$T/$F"
chown asterisk:asterisk "$T/$F"
chmod 644 "$T/$F"
```

Tidak perlu reload.

### 8.7 Yang wajib dicatat setiap kali mengubah audio

| Hal | Kenapa |
|---|---|
| Usecase yang terdampak | satu file bisa dipakai beberapa usecase |
| Tenant yang terdampak | folder terpisah per tenant |
| Nama backup | untuk rollback |
| Tanggal perubahan | jejak audit |
| Siapa yang meminta perubahan | kalau naskah salah, jelas asalnya |

---

## 9. Pemeliharaan berkala

### 9.1 Harian

```bash
# panggilan hari ini, per status
SELECT a_status, COUNT(*) FROM infrix.<cdr_db>
WHERE starttime >= CURDATE() GROUP BY a_status;

# request gagal hari ini
SELECT COUNT(*) FROM infrix.log_api
WHERE calldate >= CURDATE() AND api_response LIKE '%failed%';
```

### 9.2 Mingguan

```sql
-- tren 7 hari
SELECT DATE(starttime) AS tgl, a_status, COUNT(*) AS jumlah
FROM infrix.<cdr_db>
WHERE starttime >= CURDATE() - INTERVAL 7 DAY
GROUP BY tgl, a_status ORDER BY tgl DESC;
```

```bash
# ukuran log & disk
du -sh /var/log/asterisk/ 2>/dev/null
df -h /
```

### 9.3 Bulanan

- [ ] Arsipkan / pangkas `log_api` (tentukan retensi yang disepakati)
- [ ] Cek masa berlaku sertifikat TLS
- [ ] Cek pertumbuhan tabel CDR
- [ ] Review daftar `auth_user` — hapus aplikasi yang sudah tidak dipakai

```bash
# masa berlaku sertifikat
openssl x509 -enddate -noout -in /var/nodejs/*.crt 2>/dev/null
```

### 9.4 Pangkas log (hati-hati)

```sql
-- hitung dulu, jangan langsung hapus
SELECT COUNT(*) FROM infrix.log_api WHERE calldate < CURDATE() - INTERVAL 90 DAY;
```

Simpan ke file dulu sebelum menghapus. Jangan pernah `DELETE` tanpa `WHERE`.

---

## 10. Lembar isian — hasil penemuan § 0

Isi setelah menjalankan § 0. Ini yang membuat runbook ini berguna.

```
Nama service (systemd / pm2) : 
Port autocall                : 
Path aplikasi                : 
Path middleware              : 
File dialplan (nama pasti)   : 
Path skrip AGI               : 
Path log aplikasi            : 
Path sertifikat TLS          : 
Versi node                   : 
Versi Asterisk               : 
Hostname server              : 
```

---

## 11. Kontak & eskalasi

```
Pemilik sistem autocall  : 
PIC middleware           : 
PIC Asterisk / PBX       : 
PIC jaringan / SBC       : 
PIC database             : 
Jalur eskalasi darurat   : 
```

---

## 12. Catatan perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-06 | Draft awal runbook: penemuan, cek service, log, Asterisk, lacak panggilan, reload dialplan, restart, tenant baru, audio, pemeliharaan |
