
# LOGBOOK PBL CYBERSECURITY
## Kelompok 04 - Kelas B

Logbook ini berisi catatan perkembangan pengerjaan Project Based Learning (PBL) Cybersecurity, mulai dari persiapan lingkungan lab, konfigurasi keamanan, simulasi serangan, hingga monitoring dan dokumentasi hasil pengujian.

---

## 1. Persiapan Lingkungan Lab

**Aktivitas:**
- Menyiapkan lingkungan virtualisasi untuk kebutuhan praktikum cybersecurity.
- Menyiapkan mesin Ubuntu Server sebagai target.
- Menyiapkan Kali Linux sebagai mesin attacker.
- Menyiapkan Security Onion sebagai sistem monitoring.
- Mengatur alamat IP dan konektivitas antar mesin.
- Memastikan layanan web backend dapat diakses.

**Hasil:**
- Lingkungan lab berhasil disiapkan.
- Komunikasi antar mesin dapat dilakukan.
- Web backend dapat diakses melalui HTTPS.

---

## 2. Reconnaissance dan Network Scanning

**Aktivitas:**
- Melakukan pemindaian jaringan menggunakan Nmap dari Kali Linux.
- Melakukan TCP SYN scan dan service detection.
- Melakukan pemindaian UDP pada beberapa port.
- Mengidentifikasi layanan yang tersedia pada server target.
- Mengamati alert hasil pemindaian melalui Security Onion.

**Hasil:**
- Ditemukan layanan SSH (22), HTTP (80), dan HTTPS (443).
- Port MQTT (1883) terdeteksi tertutup pada hasil pemindaian.
- Sebagian besar port TCP lainnya berstatus filtered.
- Hasil pemindaian UDP menunjukkan status open|filtered, sehingga belum dapat dipastikan bahwa layanan UDP tersebut terbuka.
- Security Onion menampilkan beberapa alert yang berkaitan dengan aktivitas pemindaian.

---

## 3. Server Hardening

**Aktivitas:**
- Melakukan pengamanan akses SSH.
- Menonaktifkan login root melalui SSH.
- Menonaktifkan autentikasi SSH menggunakan password.
- Memastikan autentikasi menggunakan public key.
- Mengaktifkan dan mengatur firewall UFW.
- Membatasi akses PostgreSQL agar hanya menerima koneksi lokal.
- Mengamankan permission file `.env`.
- Mengatur redirect HTTP ke HTTPS dan header HSTS.

**Hasil:**
- Akses SSH diperketat.
- Firewall aktif dengan aturan akses yang telah ditentukan.
- PostgreSQL hanya listen pada alamat localhost.
- File `.env` menggunakan permission 600.
- HTTPS dan header HSTS berhasil diterapkan.

---

## 4. SSH Brute Force Testing

**Aktivitas:**
- Menyiapkan simulasi pengujian SSH menggunakan Hydra.
- Melakukan pengujian autentikasi password terhadap server target.
- Memeriksa konfigurasi SSH dan log autentikasi server.

**Hasil:**
- Hydra berhasil menjangkau layanan SSH pada port 22.
- Pengujian password tidak dapat dilanjutkan karena server tidak mendukung password authentication.
- Kondisi tersebut menunjukkan bahwa konfigurasi SSH telah membatasi metode autentikasi password.

**Catatan:**
Pengujian ini tidak menghasilkan percobaan password yang berhasil dilakukan oleh Hydra karena autentikasi password dinonaktifkan.

---

## 5. API Security Testing

**Aktivitas:**
- Mengakses fitur API Security Testing pada web backend.
- Melakukan simulasi API Key Spoofing menggunakan API key palsu.
- Menguji endpoint `/api/v1/`.
- Melakukan pengujian rate limiting menggunakan beberapa request berulang.
- Memeriksa respons HTTP dari server.

**Hasil:**
- API key palsu mendapatkan respons HTTP 401 Unauthorized.
- Nginx berhasil membatasi request berulang dan menghasilkan respons HTTP 429 Too Many Requests.
- Pengujian menunjukkan bahwa validasi API key dan mekanisme rate limiting berjalan.

---

## 6. Blue Team Monitoring

**Aktivitas:**
- Memantau aktivitas jaringan melalui Security Onion.
- Memeriksa alert yang muncul selama reconnaissance.
- Memeriksa Nginx access log dan error log.
- Melakukan pencarian log Nginx melalui Kibana.
- Mengamati aktivitas request dari mesin Kali Linux ke server Ubuntu.

**Hasil:**
- Aktivitas pemindaian jaringan menghasilkan beberapa alert pada Security Onion.
- Nginx mencatat request API dari alamat IP attacker.
- Log menunjukkan respons HTTP 401 dan 429.
- Error log Nginx mencatat aktivitas pembatasan request akibat rate limiting.
- Log Nginx berhasil ditemukan melalui Kibana.

---

## 7. Dokumentasi dan Pengumpulan Bukti

**Aktivitas:**
- Mengambil screenshot hasil pengujian Red Team.
- Mengambil screenshot hasil monitoring Blue Team.
- Mengunggah bukti pengujian ke repository GitHub.
- Mengelompokkan bukti berdasarkan skenario pengujian.
- Menyusun dokumentasi hasil hardening dan pengujian.

**Hasil:**
- Dokumentasi S1 Reconnaissance telah disiapkan.
- Dokumentasi S3 API Security Testing telah disiapkan.
- Dokumentasi S2 SSH telah disiapkan.
- Bukti monitoring S1, S2, dan S3 telah dikumpulkan.

---

## 8. Progres dan Pekerjaan Selanjutnya

**Progres saat ini:**
- [x] Persiapan lingkungan lab.
- [x] Reconnaissance dan network scanning.
- [x] Server hardening.
- [x] Pengujian API Key Spoofing.
- [x] Pengujian Nginx Rate Limiting.
- [x] Monitoring log API melalui Kibana.
- [ ] Melengkapi dokumentasi seluruh skenario.
- [ ] Menyelesaikan Purple Team Log.
- [ ] Menyelesaikan laporan baseline dan vulnerability assessment.
- [ ] Menyusun laporan incident response.
- [ ] Menyiapkan slide presentasi final.
- [ ] Menyiapkan video demonstrasi proyek.

---

**Catatan:** Logbook ini akan diperbarui seiring perkembangan pengerjaan proyek dan penambahan bukti pengujian.
