
# BASELINE REPORT — FASE 1 (HARDENING REVIEW)

**Mata Kuliah:** TEK1314 Keamanan Siber Kelas B  
**Kelompok:** 4  
**Skenario:** Pengujian Keamanan Sistem Monitoring Tanah Berbasis IoT  
**Minggu:** 5–7  
**Tanggal Laporan:** 27 September 2026

## Anggota

| Nama | NIM | Peran |
|---|---|---|
| Azaria Nur Febriasari | J0404241041 | Lead |
| Zahra Fadhail Amalia | J0404241046 | Red Team |
| Radinal Avram Utama | J0404241161 | Blue Team |
| Mikhail Rafi Azka | J0404241168 | Red Team |

---

## 1. Identitas Infrastruktur

| Node | Hostname | IP Address | OS |
|---|---|---|---|
| IoT Monitoring Server (Target) | smile-backend | 192.168.4.5 | Ubuntu Server 22.04 |
| Attacker Node | Kali Linux | 192.168.4.100 | Kali Linux |
| Monitoring Node | Security Onion | 192.168.4.200 | Security Onion |

**Network Segment:** `192.168.4.0/24`

---

## 2. Network Hardening

**Firewall yang digunakan:** UFW (Uncomplicated Firewall).

**Rule yang diterapkan:**

- Status firewall aktif.
- Default incoming traffic: deny.
- Default outgoing traffic: allow.
- Mengizinkan akses TCP port 22 (SSH), 80 (HTTP), 443 (HTTPS), dan 1883 (MQTT) hanya dari jaringan `192.168.4.0/24` melalui interface `ens37` dan alamat tujuan `192.168.4.5`.
- Menolak akses masuk TCP port 5432 (PostgreSQL) dari seluruh alamat IPv4 dan IPv6.
- PostgreSQL dikonfigurasi agar hanya listen pada alamat localhost (`127.0.0.1`).

**Bukti konfigurasi:**

Pemeriksaan status firewall dilakukan menggunakan:

```bash
sudo ufw status verbose
```

**Hasil:**

UFW berada dalam kondisi aktif dengan kebijakan default deny incoming dan allow outgoing. Akses ke layanan server dibatasi berdasarkan alamat jaringan dan port yang telah ditentukan.

Port PostgreSQL 5432 ditolak melalui aturan firewall untuk IPv4 dan IPv6. Selain itu, PostgreSQL hanya listen pada alamat localhost sehingga tidak menerima koneksi database secara langsung dari jaringan eksternal.

**Bukti visual konfigurasi firewall:**

![UFW Firewall Configuration](assets/02-ufw-status.png)

---

## 3. System Hardening

**Layanan yang dinonaktifkan:**

Belum terdapat dokumentasi yang memastikan layanan tertentu dinonaktifkan secara khusus. Pengamanan difokuskan pada pembatasan akses SSH dan layanan database.

**Pengaturan user:**

- Akun administrator server menggunakan user non-root `smileadmin`.
- Login root melalui SSH dinonaktifkan (`PermitRootLogin no`).
- Autentikasi SSH menggunakan password dinonaktifkan (`PasswordAuthentication no`).
- Autentikasi menggunakan public key diaktifkan.
- Akses administratif dilakukan menggunakan mekanisme sudo.

**Patch/update keamanan:**

Informasi tanggal update terakhir dan daftar paket yang diperbarui belum terdokumentasi dalam bukti proyek.

**Pengamanan tambahan:**

- Kredensial aplikasi disimpan dalam file `.env`.
- Permission file `.env` dibatasi menjadi `600`.
- Database yang digunakan adalah PostgreSQL.
- PostgreSQL berjalan pada port 5432.
- PostgreSQL hanya listen pada alamat `127.0.0.1:5432`.
- Service PostgreSQL telah diperiksa dan proses database terkonfirmasi berjalan.
- Akses web menggunakan HTTPS.
- Header HTTP Strict Transport Security (HSTS) telah diterapkan.

**Bukti pemeriksaan PostgreSQL:**

```bash
sudo ss -lntp | grep 5432
sudo systemctl status postgresql
```

**Hasil pemeriksaan:**

PostgreSQL terdeteksi berjalan dan menggunakan port 5432. Proses database listen pada alamat `127.0.0.1`, sehingga akses database dibatasi pada koneksi lokal.

**Bukti konfigurasi SSH:**

![SSH Hardening](assets/08-ssh-hardening.png)

**Bukti PostgreSQL hanya listen pada localhost:**

![PostgreSQL Localhost](assets/07-postgresql-localhost.png)

---

## 4. Verifikasi Port & Layanan

Pengujian dilakukan menggunakan Nmap dari mesin Kali Linux dengan alamat IP `192.168.4.100` menuju server target `192.168.4.5`. Pengujian bertujuan untuk mengidentifikasi port yang terbuka, tertutup, atau dibatasi oleh firewall.

### 4.1 Hasil Pemindaian Port

| Port | Protokol | Layanan | Status | Keterangan |
|------|----------|---------|--------|------------|
| 21 | TCP | FTP | Filtered | Akses dibatasi oleh firewall atau tidak mendapat respons |
| 22 | TCP | SSH | Open | Digunakan untuk administrasi server |
| 23 | TCP | Telnet | Filtered | Akses dibatasi oleh firewall atau tidak mendapat respons |
| 80 | TCP | HTTP | Open | Mengarahkan koneksi ke HTTPS |
| 443 | TCP | HTTPS | Open | Digunakan untuk akses web terenkripsi |
| 1883 | TCP | MQTT | Closed | Tidak ada layanan yang menerima koneksi pada port ini |
| 5000 | TCP | Flask API | Filtered | Tidak dapat diakses langsung dari jaringan eksternal |
| 5432 | TCP | PostgreSQL | Filtered | Akses jaringan dibatasi; database hanya listen pada localhost |

### 4.2 Verifikasi Flask API dan PostgreSQL

Pemeriksaan pada server Ubuntu menggunakan perintah `ss` menunjukkan bahwa Flask API berjalan pada alamat `127.0.0.1:5000`. PostgreSQL juga dikonfigurasi agar hanya mendengarkan koneksi lokal pada `127.0.0.1:5432`.

Dengan konfigurasi tersebut, kedua layanan tidak dapat diakses secara langsung dari jaringan eksternal. Akses ke Flask API dilakukan melalui Nginx sebagai reverse proxy.

### 4.3 Analisis Hasil

Berdasarkan hasil pemindaian dan pemeriksaan layanan:

1. Port SSH (22), HTTP (80), dan HTTPS (443) tersedia untuk kebutuhan administrasi dan akses aplikasi.
2. Port FTP (21) dan Telnet (23) berstatus filtered sehingga tidak dapat diakses dari jaringan pengujian.
3. Port MQTT (1883) berstatus closed karena tidak ada layanan yang menerima koneksi pada port tersebut.
4. Flask API (5000) dan PostgreSQL (5432) tidak terekspos langsung ke jaringan eksternal karena hanya mendengarkan koneksi localhost.
5. Pembatasan akses layanan internal membantu mengurangi attack surface server.

### Bukti Pemindaian TCP

![Nmap Full TCP Scan](assets/03-nmap-full-tcp.png)

![Nmap Filtered Ports](assets/05-nmap-filtered-ports.png)

### Bukti Pemindaian UDP

![Nmap UDP Scan](assets/04-nmap-udp.png)

**Kesimpulan:** Konfigurasi layanan server telah membatasi akses jaringan terhadap layanan internal dan layanan yang tidak diperlukan. Hanya layanan yang dibutuhkan, seperti SSH dan akses web melalui HTTP/HTTPS, yang dapat dijangkau dari jaringan pengujian.

---

## 5. Bukti Logging (Security Onion) Aktivitas Minggu ke-5

**Kriteria:**

Security Onion digunakan sebagai sistem monitoring untuk mengamati lalu lintas jaringan pada lingkungan pengujian.

**Skenario pengujian:**

Pengamatan komunikasi jaringan antara:

- Attacker Node: `192.168.4.100`
- IoT Monitoring Server: `192.168.4.5`
- Monitoring Node: `192.168.4.200`

**Hasil monitoring:**

- Security Onion digunakan untuk memantau lalu lintas jaringan antara mesin attacker dan target.
- Aktivitas network scanning dari Kali Linux menghasilkan beberapa alert pada Sguil.
- Aktivitas komunikasi jaringan juga diamati melalui packet capture.
- Alert yang muncul berkaitan dengan signature aktivitas pemindaian jaringan.

**Bukti visual:**

Screenshot monitoring Security Onion dilampirkan pada direktori evidence.

`assets/security-onion-icmp-log.png`

**Catatan:**

Bukti khusus pengujian ping ICMP perlu dilampirkan jika tersedia. Alert hasil Nmap tidak dapat dianggap sebagai bukti ping ICMP karena keduanya merupakan aktivitas pengujian yang berbeda.

---

## 6. Ringkasan Kesiapan Milestone 1

| Kriteria Penilaian | Status |
|---|---|
| Kelengkapan Repo (struktur folder & README) | Selesai |
| Kesiapan Infrastruktur (VM running, IP & hostname benar) | Selesai |
| Firewall aktif | Selesai |
| Security Onion merekam traffic | Selesai |

---

## 7. Kesimpulan

Berdasarkan hasil pemeriksaan, lingkungan pengujian PBL telah memiliki infrastruktur yang terdiri dari Ubuntu Server sebagai target, Kali Linux sebagai attacker, dan Security Onion sebagai sistem monitoring.

Hasil pemindaian jaringan mengidentifikasi layanan SSH, HTTP, dan HTTPS yang tersedia pada server. Pengamanan jaringan dilakukan menggunakan UFW dengan kebijakan pembatasan akses masuk.

Pengamanan sistem juga mencakup pembatasan autentikasi SSH, perlindungan kredensial aplikasi, pembatasan akses database PostgreSQL, serta penerapan HTTPS dan HSTS.

Hasil pemeriksaan PostgreSQL menunjukkan bahwa database berjalan pada port 5432 dan hanya listen pada alamat localhost (`127.0.0.1`).

Security Onion digunakan untuk memantau aktivitas jaringan dan mengamati alert yang muncul selama pengujian.

Hasil Fase 1 ini menjadi dasar untuk tahapan pengujian kerentanan dan evaluasi keamanan pada fase berikutnya.
