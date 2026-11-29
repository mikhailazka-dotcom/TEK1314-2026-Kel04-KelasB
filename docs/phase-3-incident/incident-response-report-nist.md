# FINAL INCIDENT RESPONSE REPORT (STANDAR NIST SP 800-61r2) — FASE 3

**Mata Kuliah:** TEK1314 Keamanan Siber — Kelas B  
**Kelompok:** 4  
**Skenario:** *Simulated SOC Engagement — Pengamanan Infrastruktur Backend SMILE (Smart Soil Monitoring System)*  
**Periode Insiden Simulasi:** 27–29 November 2026  
**Disusun oleh:** Blue Team (Radinal Avram Utama), Lead Analyst (Azaria Nur Febriasari), Red Team (Zahra Fadhail Amalia, Mikhail Rafi Azka)

---

## Bab I: Ringkasan Eksekutif

### 1.1 Deskripsi Infrastruktur
Untuk mensimulasikan pengamanan sistem IoT **SMILE (*Smart Soil Monitoring System*)** tanpa mengganggu sistem produksi mitra (GravFarm Indonesia), Kelompok 4 membangun laboratorium SOC terisolasi pada segmen jaringan `192.168.4.0/24` yang terdiri atas tiga mesin virtual:

1. **Target Node (`smile-backend` — `192.168.4.5`):** Ubuntu Server 22.04 LTS yang menjalankan Nginx reverse proxy (`80/443`, HTTPS + HSTS + *rate limiting* `/api/v1/`), Flask REST API (`127.0.0.1:5000` dengan validasi header `X-API-KEY`), PostgreSQL (`127.0.0.1:5432`), OpenSSH (`22/tcp`, *key-based only*), dan firewall UFW.
2. **Attacker Node (`kali` — `192.168.4.100`):** Kali Linux yang digunakan Red Team untuk mensimulasikan ancaman eksternal secara terkontrol.
3. **Monitoring Node (`seconion` — `192.168.4.200`):** Security Onion yang menjalankan sensor IDS (**Sguil** / Snort-Suricata via antarmuka SPAN *promiscuous*) dan manajemen log terpusat (**Kibana/Logstash** via `syslog-ng` dari target).

### 1.2 Ringkasan Insiden yang Disimulasikan
Sepanjang 27–29 November 2026, terjadi rangkaian tiga aktivitas ancaman simulasi dari alamat IP `192.168.4.100` terhadap server backend `192.168.4.5`:
1. **Insiden 1 — Network Reconnaissance (S1):** Pemindaian penuh 65.535 port TCP, top-20 port UDP, serta enumerasi layanan/NSE HTTP menggunakan `Nmap 7.99`.
2. **Insiden 2 — SSH Brute-Force Attempt (S2):** Percobaan tebakan kredensial SSH terhadap akun `smileadmin` pada port `22/tcp` menggunakan `Hydra v9.7`.
3. **Insiden 3 — API Key Spoofing & Request Flooding (S3):** Percobaan akses tidak sah ke endpoint REST API `/api/v1/` menggunakan kunci palsu (`FAKE-API-KEY-12345`) dilanjutkan dengan lonjakan 20 request cepat menggunakan `cURL 8.20.0`.

**Dampak Bisnis / Operasional:** **Nihil (0% kompromi data maupun *downtime* permanen).** Seluruh serangan berhasil digagalkan oleh kontrol pertahanan berlapis (*defense in depth*) yang diterapkan pada Fase 1, dan seluruh aktivitas berhasil dideteksi serta dikorelasikan oleh Blue Team melalui Security Onion.

---

## Bab II: Fase Deteksi & Analisis (*Detection & Analysis*)

### 2.1 Metode Deteksi
Blue Team menggabungkan dua lapisan visibilitas di Security Onion (`192.168.4.200`):
1. **Network Security Monitoring (NSM — Sguil 0.9.0):** Menangkap trafik jaringan secara pasif melalui antarmuka SPAN untuk mendeteksi pola pemindaian jaringan (`S1`) dan koneksi SSH berulang (`S2`) berbasis *signature* IDS.
2. **Host-Based Log Forwarding (syslog-ng → Logstash → Kibana Discover):** Mengirimkan log `/var/log/nginx/access.log` dan `/var/log/nginx/error.log` dari `192.168.4.5` ke Security Onion untuk mendeteksi serangan pada lapisan HTTPS terenkripsi (`S3`), yang tidak dapat diinspeksi payload-nya secara langsung di lapisan jaringan.

### 2.2 Analisis Log SIEM & Dashboard Monitoring

#### A. Insiden S1 — Network Reconnaissance (Sguil + Nginx Access Log)
* **Temuan Sguil (29 Nov 2026, `08:20:18`):** Terdeteksi 5 alert berturut-turut dari sumber `192.168.4.100` ke target `192.168.4.5` pada protokol UDP (`17`):
  * `5.1698` — Port `1900`: `ET DOS Possible SSDP Amplification Scan`
  * `5.1699` — Port `161`: `GPL SNMP public access udp`
  * `5.1700` — Port `69`: `ET TFTP Outbound TFTP Read Request`
  * `5.1701` — Port `49152`: `ET P2P Vuze BT UDP Connection`
  * `5.1702` — Port `53`: `GPL DNS named version attempt`
* **Temuan Nginx Access Log (29 Nov 2026, `01:18:57 UTC`):** Tercatat permintaan `GET /HNAP1` dan `GET /evox/about` dari `192.168.4.100` dengan *User-Agent* `Mozilla/5.0 (compatible; Nmap Scripting Engine; https://nmap.org/book/nse.html)` yang mengonfirmasi fase enumerasi layanan otomatis.

![Bukti Sguil S1](../blueteam/evidence/s1-recon-detection/s1-sguil-scan-alert.png)

#### B. Insiden S2 — SSH Brute-Force Attempt (Sguil)
* **Temuan Sguil (27 Nov 2026, `01:30:23`):** Terdeteksi alert berprioritas tinggi (`Event ID: 5.1654`, `192.168.4.100:54176 → 192.168.4.5:22`, TCP):
  * **Rule:** `alert tcp $EXTERNAL_NET any -> $HOME_NET 22 (msg:"ET SCAN LibSSH Based Frequent SSH Connections Likely BruteForce Attack"; flow:established,to_server; content:"SSH-"; ...)`
* **Korelasi Sisi Attacker (28 Nov 2026, `20:44:10`):** Eksekusi `hydra -l smileadmin -P passwords.txt -t 1 -f -V ssh://192.168.4.5` langsung ditolak oleh server (`does not support password authentication (method reply 4)`), sehingga tidak ada satu pun sesi login tidak sah yang tercipta.

![Bukti Sguil S2](../blueteam/evidence/s2-ssh-detection/s2-ssh-bruteforce-alert.png)

#### C. Insiden S3 — API Key Spoofing & Request Burst (Nginx Log + Kibana Discover)
* **Temuan Nginx Access Log (29 Nov 2026, `01:56–01:59 UTC`):**
  * `01:56:41 UTC`: `192.168.4.100` mengakses `/attack-demo.html`.
  * `01:57:43 UTC`: `GET /api/v1/` dari Firefox dengan kunci palsu `FAKE-API-KEY-12345` → dibalas **`HTTP 401`** (58 bytes).
  * `01:59:50 UTC`: Lonjakan 20 request dalam 1 detik menggunakan `curl/8.20.0` ke `GET /api/v1/` → 12 request pertama dibalas **`401`**, request ke-13 s.d. ke-19 dibalas **`429 Too Many Requests`** (162 bytes), dan request ke-20 kembali **`401`** setelah *token bucket* pulih.
* **Temuan Kibana Discover (29 Nov 2026, `08:59:51 WIB`):** Log `syslog-ng` dari `HOST: 192.168.4.5` terindeks penuh, menampilkan error log Nginx:
  ```text
  2026/11/29 01:59:50 [error] 1420#1420: *49 limiting requests, excess: 10.020 by zone "api_limit", client: 192.168.4.100, server: _, request: "GET /api/v1/ HTTP/1.1", host: "192.168.4.5"
  ```

![Bukti Kibana S3](../blueteam/evidence/s3-api-monitoring/s3-kibana-nginx-detection.png)

![Bukti Nginx Access Log S3](../blueteam/evidence/s3-api-monitoring/s3-nginx-access-log.png)

### 2.3 Analisis Paket (*Deep Packet Inspection* / Payload)
1. **Payload SSH Brute-Force (Sguil Packet Data):**
   * Paket TCP dari `192.168.4.100:54176` ke `192.168.4.5:22` (flags `ACK + PSH`, length `75 bytes`, TTL `64`) membawa payload heksadesimal `53 53 48 2D 32 2E 30 2D 6C 69 62 73 73 68 5F 30 2E 31 32 2E 30 0D 0A` yang terdekode menjadi **`SSH-2.0-libssh_0.12.0`**.
   * Banner `libssh` (bukan klien OpenSSH standar) merupakan indikator kuat penggunaan alat otomasi brute-force seperti **THC-Hydra**.
2. **Payload API & Rate Limiting (Lapisan Aplikasi / HTTPS):**
   * Karena trafik ke `192.168.4.5:443` terenkripsi TLS, inspeksi payload dilakukan di sisi *reverse proxy* Nginx (`access.log` dan `error.log`) setelah terminasi TLS, memperlihatkan pola *burst* `curl/8.20.0` dan pelampauan kapasitas `excess: 10.020–10.370` pada zona `api_limit`.

### 2.4 Kategori Insiden & Kronologi (*Timeline*)

| Waktu | Sumber → Tujuan | Kategori Insiden (NIST / MITRE ATT&CK) | Indikator Utama | Severity |
|---|---|---|---|---|
| 27 Nov 2026 `01:30:23` | `192.168.4.100 → 192.168.4.5:22` | **Unauthorized Access Attempt** (`T1110` Brute Force) | Sguil `5.1654` (`LibSSH BruteForce`), payload `SSH-2.0-libssh_0.12.0` | **High** |
| 29 Nov 2026 `01:17–01:18 UTC` (`08:17–08:20 WIB`) | `192.168.4.100 → 192.168.4.5` | **Reconnaissance / Scanning** (`T1046` Network Service Discovery) | Nmap full TCP/UDP, Sguil `5.1698`–`5.1702`, Nginx NSE probe `/HNAP1` | **Medium** |
| 29 Nov 2026 `01:44 UTC` (`28 Nov 20:44 -0500`) | `192.168.4.100 → 192.168.4.5:22` | **Unauthorized Access Attempt** (`T1110.001` Password Guessing) | Hydra `smileadmin` ditolak (`does not support password authentication`) | **High** |
| 29 Nov 2026 `01:57:43 UTC` (`08:57 WIB`) | `192.168.4.100 → 192.168.4.5:443` | **Unauthorized API Access** (`T1078` Valid Accounts / Spoofing) | `GET /api/v1/` dengan `FAKE-API-KEY-12345` → `HTTP 401` | **Medium** |
| 29 Nov 2026 `01:59:50 UTC` (`08:59 WIB`) | `192.168.4.100 → 192.168.4.5:443` | **Availability / Request Flood** (`T1499` Endpoint DoS) | 20× `curl` burst → 7× `HTTP 429`, Kibana error `limiting requests` | **Medium** |

---

## Bab III: Fase Penahanan, Pembersihan & Pemulihan (*Containment, Eradication, & Recovery*)

### 3.1 Penahanan (*Containment*)
* **Penahanan Otomatis (Preventif Aktif):**
  * **UFW (`default deny incoming`):** Menahan 65.531 port TCP dan seluruh akses eksternal ke Flask (`5000`) serta PostgreSQL (`5432`).
  * **OpenSSH (`PasswordAuthentication no`, `PermitRootLogin no`):** Memutus upaya brute-force Hydra di tahap negosiasi metode autentikasi sebelum percobaan password dapat diproses.
  * **Nginx (`limit_req zone=api_limit rate=5r/s burst=10 nodelay`):** Menahan lonjakan trafik API dengan mengembalikan `HTTP 429 Too Many Requests` sehingga beban tidak diteruskan ke proses backend Flask/PostgreSQL.
  * **Validasi `X-API-KEY`:** Menolak seluruh permintaan telemetri tanpa kunci sah dengan `HTTP 401 Unauthorized`.
* **Penahanan Lanjutan (Rekomendasi Operasional Insiden):** Bila alamat IP sumber (`192.168.4.100`) berasal dari aktor ancaman nyata, Blue Team segera memblokir IP sumber pada firewall (`sudo ufw insert 1 deny from <IP_Attacker> to any`) tanpa menghapus log/bukti forensik.

### 3.2 Pembersihan (*Eradication*)
* **Verifikasi Integritas Sistem:** Pemeriksaan `sshd -T`, `ss -lntp`, `ufw status verbose`, dan log Nginx mengonfirmasi:
  * Tidak ada akun tidak dikenal, tidak ada proses mencurigakan, tidak ada sesi SSH tidak sah yang berhasil masuk, dan tidak ada perubahan data di PostgreSQL.
  * Akar masalah yang sebelumnya ada pada kondisi *baseline* (password auth SSH aktif, file `.env` berizin `644`, versi Nginx terbuka, tanpa rate limit, dan tanpa HTTPS redirect) telah dihilangkan melalui 8 kontrol hardening [`hardening_checklist.md`](../blueteam/hardening_checklist.md).
* **Tindakan Pembersihan Residual:** Menghapus rule UFW port `1883/tcp` yang tidak terpakai dan menghapus halaman `/attack-demo.html` sebelum migrasi konfigurasi ke lingkungan produksi.

### 3.3 Pemulihan (*Recovery*)
* **Verifikasi Ketersediaan Layanan:**
  * Setelah uji burst `S3` selesai, Request ke-20 langsung kembali diproses normal oleh backend (`HTTP 401` sesuai status autentikasi, tidak lagi `429`), membuktikan *token bucket* Nginx pulih otomatis tanpa menyebabkan *denial of service* berkepanjangan.
  * Layanan HTTPS (`https://192.168.4.5`), Flask (`127.0.0.1:5000`), dan PostgreSQL (`127.0.0.1:5432`) terkonfirmasi tetap aktif dan sehat (`HTTP 200 OK` pada root web dengan header HSTS `max-age=300`).
  * Pemantauan berkelanjutan melalui Security Onion (Sguil + Kibana) tetap aktif untuk mendeteksi potensi serangan berulang.

---

## Bab IV: Aktivitas Pasca Insiden (*Post-Incident Activity*)

### 4.1 *Lesson Learned* (Pembelajaran Utama)
1. **Hardening proaktif memangkas dampak insiden hingga nol:** Menonaktifkan `PasswordAuthentication` membuat serangan brute-force Hydra berhenti seketika di lapisan negosiasi SSH, jauh lebih kuat dibanding sekadar mengandalkan panjang password.
2. **Enkripsi HTTPS menuntut kombinasi NSM + Host Log:** Setelah HTTP dialihkan ke HTTPS (`443`), sensor jaringan (Sguil) tidak dapat membaca URI/API key di dalam payload terenkripsi. Pengiriman log Nginx melalui `syslog-ng` ke **Kibana** terbukti menjadi kunci visibilitas serangan S3.
3. **Isolasi *bind address* (`127.0.0.1`) + firewall bekerja saling melengkapi:** Mengikat Flask (`5000`) dan PostgreSQL (`5432`) pada `localhost` sekaligus memblokirnya di UFW memastikan lapisan aplikasi dan database tidak dapat dijangkau langsung meski terjadi kesalahan aturan firewall.
4. **Sinkronisasi zona waktu (*NTP/Timezone*) sangat penting:** Ditemukan perbedaan tampilan zona waktu antar node saat investigasi (Kali menggunakan `-0500`, Nginx `UTC/+0000`, Kibana `WIB/+0700`). Menyeragamkan NTP & timezone (`UTC`) di semua node akan sangat mempercepat korelasi *timeline* forensik.

### 4.2 Rekomendasi Hardening untuk Sistem SMILE Produksi
Rekomendasi berikut disusun agar dapat diterapkan pada backend **SMILE** asli (VPS + Supabase PostgreSQL + ESP32-S3) setelah melalui validasi *staging* bersama pembimbing proyek IoT:

| Prioritas | Rekomendasi Teknis | Tujuan / Risiko yang Ditutup |
|---|---|---|
| **P0 (Segera)** | Terapkan **SSH key-only + `PermitRootLogin no` + `ufw limit` khusus IP admin + `fail2ban`** pada VPS SMILE | Menghilangkan risiko brute-force & memblokir otomatis IP penyerang berulang (`VA-07`). |
| **P0 (Segera)** | Pastikan **Row-Level Security (RLS)** Supabase & rotasi berkala **`X-API-KEY`** per node ESP32-S3 | Mencegah *API key spoofing* & akses lintas-lahan (*unauthorized read/write*). |
| **P1 (Tinggi)** | Gunakan **sertifikat TLS resmi (Let's Encrypt)**, tingkatkan **HSTS (`max-age=31536000; includeSubDomains`)**, dan tambahkan *security headers* (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`) | Menutup peringatan sertifikat *self-signed* dan memperkuat perlindungan transport (`VA-08`). |
| **P1 (Tinggi)** | Hapus rule firewall port yang tidak digunakan (`1883/tcp`) & halaman uji (`/attack-demo.html`) | Meminimalkan *attack surface* (`VA-06`, `VA-09`). |
| **P2 (Menengah)** | Pasang **WAF (ModSecurity / Cloudflare)** dan *rate limiting* berbasis API key/akun | Mengatasi keterbatasan *rate limit* per-IP dan menyaring payload eksploitasi web (`VA-09`). |
| **P2 (Menengah)** | Seragamkan **NTP (UTC)** & retensi log terpusat (SIEM) serta uji *backup/restore* berkala | Memastikan akurasi korelasi forensik dan ketahanan pemulihan pasca-insiden. |
