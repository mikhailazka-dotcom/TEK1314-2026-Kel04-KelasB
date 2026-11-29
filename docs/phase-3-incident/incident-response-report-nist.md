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

1. **Target Node (`smile-backend` — `192.168.4.5`):** Ubuntu Server 22.04 LTS yang menjalankan Nginx reverse proxy (`80/443`, HTTPS + HSTS + *rate limiting* `/api/v1/`), Flask REST API (`127.0.0.1:5000` dengan validasi header `X-API-KEY`), PostgreSQL (`127.0.0.1:5432`), OpenSSH (`22/tcp`, *key-based only* + `fail2ban`), dan firewall UFW.
2. **Attacker Node (`kali` — `192.168.4.100`):** Kali Linux yang digunakan Red Team untuk mensimulasikan ancaman eksternal secara terkontrol.
3. **Monitoring Node (`seconion` — `192.168.4.200`):** Security Onion yang menjalankan sensor NIDS (**Sguil** / Snort-Suricata via antarmuka SPAN *promiscuous*) dan manajemen log terpusat (**Kibana/Logstash** via `syslog-ng` dari target).

### 1.2 Ringkasan Insiden yang Disimulasikan
Sepanjang 27–29 November 2026, terjadi rangkaian tiga aktivitas ancaman simulasi dari alamat IP `192.168.4.100` terhadap server backend `192.168.4.5`:
1. **Insiden 1 — Network Reconnaissance (S1):** Pemindaian penuh 65.535 port TCP, top-20 port UDP, serta enumerasi layanan/NSE HTTP menggunakan `Nmap 7.99`.
2. **Insiden 2 — SSH Brute-Force Attempt & Configuration Override Discovery (S2):** Percobaan tebakan kredensial SSH terhadap akun `smileadmin` (`22/tcp`) menggunakan `Hydra v9.7`. Pada percobaan awal, serangan sempat berhasil mencapai tahap pengujian password akibat file *override* `/etc/ssh/sshd_config.d/50-cloud-init.conf` yang masih mengaktifkan `PasswordAuthentication yes` meski `/etc/ssh/sshd_config` sudah diubah ke `no`. Setelah remediasi dua lapis (`50-cloud-init.conf` + `fail2ban`), serangan ulang gagal total sejak negosiasi protokol.
3. **Insiden 3 — API Key Spoofing & Request Flooding (S3):** Percobaan akses tidak sah ke endpoint REST API `/api/v1/` menggunakan kunci palsu (`FAKE-API-KEY-12345`) dilanjutkan dengan lonjakan 20 request cepat menggunakan `cURL 8.20.0`.

**Dampak Operasional Akhir:** Seluruh insiden berhasil ditangani dalam siklus *Purple Team Loop* tanpa kebocoran data produksi maupun *downtime* permanen. Celah konfigurasi `50-cloud-init.conf` berhasil ditutup tuntas, `fail2ban` terbukti mem-banned IP penyerang secara otomatis pada uji cadangan, dan *gap* visibilitas HIDS (OSSEC/Wazuh) berhasil diidentifikasi untuk rencana tindak lanjut.

---

## Bab II: Fase Deteksi & Analisis (*Detection & Analysis*)

### 2.1 Metode Deteksi
Blue Team menggabungkan dua lapisan visibilitas di Security Onion (`192.168.4.200`) serta verifikasi langsung di Target Node:
1. **Network Security Monitoring (NSM — Sguil 0.9.0):** Menangkap trafik jaringan secara pasif melalui antarmuka SPAN untuk mendeteksi pola pemindaian jaringan (`S1`) dan koneksi SSH berulang (`S2`) berbasis *signature* NIDS.
2. **Host-Based Log Forwarding (syslog-ng → Logstash → Kibana Discover):** Mengirimkan log `/var/log/nginx/access.log` dan `/var/log/nginx/error.log` dari `192.168.4.5` ke Security Onion untuk mendeteksi serangan pada lapisan HTTPS terenkripsi (`S3`).
3. **Audit Konfigurasi Efektif Host (`sshd -T` & `agent_control -l`):** Memeriksa konfigurasi aktif daemon SSH secara langsung di target serta memverifikasi cakupan agent HIDS di Security Onion.

### 2.2 Analisis Log SIEM & Dashboard Monitoring

#### A. Insiden S1 — Network Reconnaissance (Sguil + Nginx Access Log)
* **Temuan Sguil (29 Nov 2026, `08:20:18`):** Terdeteksi 5 alert berturut-turut dari sumber `192.168.4.100` ke target `192.168.4.5` pada protokol UDP (`17`):
  * `5.1698` — Port `1900`: `ET DOS Possible SSDP Amplification Scan`
  * `5.1699` — Port `161`: `GPL SNMP public access udp`
  * `5.1700` — Port `69`: `ET TFTP Outbound TFTP Read Request`
  * `5.1701` — Port `49152`: `ET P2P Vuze BT UDP Connection`
  * `5.1702` — Port `53`: `GPL DNS named version attempt`
* **Temuan Nginx Access Log (29 Nov 2026, `01:18:57 UTC`):** Tercatat permintaan `GET /HNAP1` dan `GET /evox/about` dari `192.168.4.100` dengan *User-Agent* `Mozilla/5.0 (compatible; Nmap Scripting Engine; https://nmap.org/book/nse.html)`.

![Bukti Sguil S1](../blueteam/evidence/s1-recon-detection/s1-sguil-scan-alert.png)

#### B. Insiden S2 — SSH Brute-Force Attempt & Deteksi Override Config (Sguil + `sshd -T`)
* **Temuan Sguil (27 Nov 2026, `01:30:23`):** Terdeteksi alert berprioritas tinggi (`Event ID: 5.1654`, `192.168.4.100:54176 → 192.168.4.5:22`, TCP):
  * **Rule:** `alert tcp $EXTERNAL_NET any -> $HOME_NET 22 (msg:"ET SCAN LibSSH Based Frequent SSH Connections Likely BruteForce Attack"; flow:established,to_server; content:"SSH-"; ...)`
* **Temuan Audit Konfigurasi Target (`sshd -T`):** Saat melakukan investigasi pasca-serangan awal, perintah `sudo sshd -T | grep -i passwordauthentication` menampilkan **`passwordauthentication yes`**, bertentangan dengan isi `/etc/ssh/sshd_config` yang sudah diubah ke `no`. Penelusuran mengungkap file `/etc/ssh/sshd_config.d/50-cloud-init.conf` (bawaan `cloud-init`) dibaca lebih dulu dan menimpa kebijakan utama.
* **Temuan Gap Deteksi HIDS (`agent_control -l`):** Setelah mitigasi diterapkan, percobaan tunggal Hydra yang langsung ditolak di tahap negosiasi protokol tidak memicu *threshold* NIDS. Pemeriksaan `sudo /var/ossec/bin/agent_control -l` di Security Onion mengungkap hanya 1 agent aktif (`SecOnion` sendiri) — **Target Node belum terpasang agent OSSEC/Wazuh**.

![Bukti Sguil S2](../blueteam/evidence/s2-ssh-detection/s2-ssh-bruteforce-alert.png)

#### C. Insiden S3 — API Key Spoofing & Request Burst (Nginx Log + Kibana Discover)
* **Temuan Nginx Access Log (29 Nov 2026, `01:56–01:59 UTC`):**
  * `01:56:41 UTC`: `192.168.4.100` mengakses `/attack-demo.html`.
  * `01:57:43 UTC`: `GET /api/v1/` dari Firefox dengan kunci palsu `FAKE-API-KEY-12345` → dibalas **`HTTP 401`** (58 bytes).
  * `01:59:50 UTC`: Lonjakan 20 request dalam 1 detik menggunakan `curl/8.20.0` ke `GET /api/v1/` → 12 request pertama dibalas **`401`**, request ke-13 s.d. ke-19 dibalas **`429 Too Many Requests`** (162 bytes), dan request ke-20 kembali **`401`**.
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
   * Karena trafik ke `192.168.4.5:443` terenkripsi TLS, inspeksi dilakukan di sisi *reverse proxy* Nginx (`access.log` dan `error.log`) setelah terminasi TLS, memperlihatkan pola *burst* `curl/8.20.0` dan pelampauan kapasitas `excess: 10.020–10.370` pada zona `api_limit`.

### 2.4 Kategori Insiden & Kronologi (*Timeline*)

| Waktu | Sumber → Tujuan | Kategori Insiden (NIST / MITRE ATT&CK) | Indikator Utama | Severity |
|---|---|---|---|---|
| 27 Nov 2026 `01:30:23` | `192.168.4.100 → 192.168.4.5:22` | **Unauthorized Access Attempt** (`T1110` Brute Force) | Sguil `5.1654` (`LibSSH BruteForce`), payload `SSH-2.0-libssh_0.12.0`; `sshd -T` ungkap override `50-cloud-init.conf` | **High** |
| 28 Nov 2026 `20:44 -0500` (`29 Nov 01:44 UTC`) | `192.168.4.100 → 192.168.4.5:22` | **Re-test Verification (S2)** | Pasca-mitigasi (`50-cloud-init.conf` + `fail2ban`): Hydra gagal instan (`does not support password authentication`) | **Informational (Blocked)** |
| 29 Nov 2026 `01:17–01:18 UTC` (`08:17–08:20 WIB`) | `192.168.4.100 → 192.168.4.5` | **Reconnaissance / Scanning** (`T1046` Network Service Discovery) | Nmap full TCP/UDP, Sguil `5.1698`–`5.1702`, Nginx NSE probe `/HNAP1` | **Medium** |
| 29 Nov 2026 `01:57:43 UTC` (`08:57 WIB`) | `192.168.4.100 → 192.168.4.5:443` | **Unauthorized API Access** (`T1078` Valid Accounts / Spoofing) | `GET /api/v1/` dengan `FAKE-API-KEY-12345` → `HTTP 401` | **Medium** |
| 29 Nov 2026 `01:59:50 UTC` (`08:59 WIB`) | `192.168.4.100 → 192.168.4.5:443` | **Availability / Request Flood** (`T1499` Endpoint DoS) | 20× `curl` burst → 7× `HTTP 429`, Kibana error `limiting requests` | **Medium** |

---

## Bab III: Fase Penahanan, Pembersihan & Pemulihan (*Containment, Eradication, & Recovery*)

### 3.1 Penahanan (*Containment*)
* **Penahanan Insiden SSH (S2) — 2 Lapis:**
  1. Memblokir metode autentikasi password secara efektif di level protokol OpenSSH (`PasswordAuthentication no` & `PermitRootLogin no`) sehingga upaya brute-force terhenti sebelum evaluasi kredensial.
  2. Mengaktifkan **`fail2ban`** (jail `sshd`) untuk melakukan pemblokiran otomatis (*auto-ban*) terhadap alamat IP sumber apabila terjadi percobaan login gagal berulang.
* **Penahanan Insiden Jaringan & API (S1 & S3):**
  1. **UFW (`default deny incoming`):** Menahan 65.531 port TCP dan seluruh akses eksternal ke Flask (`5000`) serta PostgreSQL (`5432`).
  2. **Nginx (`limit_req zone=api_limit rate=5r/s burst=10 nodelay`):** Menahan lonjakan trafik API dengan `HTTP 429 Too Many Requests` agar beban tidak meneruskan ke Flask/PostgreSQL.
  3. **Validasi `X-API-KEY`:** Menolak permintaan telemetri tidak sah dengan `HTTP 401 Unauthorized`.

### 3.2 Pembersihan (*Eradication*)
* **Menutup Akar Masalah SSH:** Mengedit `/etc/ssh/sshd_config.d/50-cloud-init.conf` dari `PasswordAuthentication yes` menjadi `no`, melakukan reload layanan SSH, dan memverifikasi konfigurasi efektif melalui `sudo sshd -T | grep -i passwordauthentication` (`no`).
* **Verifikasi Integritas & Hardening Lainnya:**
  * Memastikan 8 kontrol hardening [`hardening_checklist.md`](../blueteam/hardening_checklist.md) aktif (`chmod 600 .env`, `server_tokens off`, HTTPS `301` + HSTS, isolasi `127.0.0.1:5000` & `127.0.0.1:5432`).
  * Tidak ditemukan akun asing, backdoor, maupun perubahan data tidak sah di PostgreSQL.
* **Pembersihan Residual:** Menghapus rule UFW `1883/tcp` yang tidak digunakan dan menghapus halaman uji `/attack-demo.html` sebelum migrasi ke sistem produksi.

### 3.3 Pemulihan (*Recovery*)
* **Verifikasi Uji Ulang S2 (SSH + `fail2ban`):**
  * Serangan ulang Hydra (`28 Nov 2026 20:44:10`) **gagal total** dengan error `does not support password authentication (method reply 4)`.
  * Pada uji cadangan (mensimulasikan *human error* dengan mengaktifkan sementara `PasswordAuthentication yes`), **`fail2ban` terbukti aktif mem-banned IP Attacker** (`sudo fail2ban-client status sshd`).
* **Verifikasi Pemulihan S3 (API & Web):**
  * Setelah burst 20 request selesai, Request ke-20 langsung kembali dilayani normal oleh backend (`HTTP 401`, tidak lagi `429`), membuktikan *token bucket* Nginx pulih otomatis tanpa *downtime*.
  * Layanan HTTPS (`https://192.168.4.5`), Flask (`127.0.0.1:5000`), dan PostgreSQL (`127.0.0.1:5432`) terkonfirmasi aktif dan sehat.

---

## Bab IV: Aktivitas Pasca Insiden (*Post-Incident Activity*)

### 4.1 *Lesson Learned* (Pembelajaran Utama)
1. **Selalu verifikasi konfigurasi *efektif*, bukan sekadar membaca file utama:** Satu baris *override* pada `/etc/ssh/sshd_config.d/50-cloud-init.conf` cukup untuk membatalkan hardening di `/etc/ssh/sshd_config`. SOP hardening SSH wajib mencantumkan verifikasi `sudo sshd -T`.
2. **Pertahanan berlapis (*Defense in Depth*) menyelamatkan dari *human error*:** Pemasangan `fail2ban` terbukti krusial sebagai jaring pengaman apabila konfigurasi utama tidak sengaja terbuka kembali.
3. **Kombinasi NSM + Host Log + HIDS wajib untuk visibilitas penuh:** Pengiriman log Nginx via `syslog-ng` ke **Kibana** menutup *blind spot* enkripsi HTTPS pada S3, sementara pemeriksaan `agent_control -l` mengungkap perlunya pemasangan agent **OSSEC/Wazuh** di Target Node agar *host-level alerts* dan *File Integrity Monitoring* (FIM) terpantau terpusat.
4. **Sinkronisasi NTP/Timezone (`UTC`) di seluruh node:** Perbedaan zona waktu antar node (Kali `-0500`, Nginx `UTC`, Kibana `WIB`) menyulitkan korelasi *timeline*; menyeragamkan NTP ke `UTC` akan mempercepat investigasi forensik.

### 4.2 Rekomendasi Hardening untuk Sistem SMILE Produksi
Rekomendasi berikut disusun untuk diterapkan pada backend **SMILE** asli (VPS + Supabase PostgreSQL + ESP32-S3) setelah validasi di lingkungan *staging* bersama pembimbing proyek IoT:

| Prioritas | Rekomendasi Teknis | Tujuan / Risiko yang Ditutup |
|---|---|---|
| **P0 (Segera)** | Audit seluruh direktori `/etc/ssh/sshd_config.d/` via `sshd -T`, pertahankan **`fail2ban`**, dan persempit **UFW port 22 (`ufw limit`)** khusus IP admin | Menutup risiko *config override* (`VA-01`) dan mempersempit akses SSH (`VA-07`). |
| **P0 (Segera)** | Pasang agent **OSSEC/Wazuh** (HIDS + FIM) pada Target/VPS SMILE | Menutup *visibility gap* host-level logging & mendeteksi perubahan file konfigurasi (`VA-10`). |
| **P0 (Segera)** | Pastikan **Row-Level Security (RLS)** Supabase & rotasi berkala **`X-API-KEY`** per node ESP32-S3 | Mencegah *API key spoofing* & akses lintas-lahan (*unauthorized read/write*). |
| **P1 (Tinggi)** | Gunakan **sertifikat TLS resmi (Let's Encrypt)**, tingkatkan **HSTS (`max-age=31536000; includeSubDomains`)**, dan tambahkan *security headers* (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`) | Menutup peringatan sertifikat *self-signed* dan memperkuat perlindungan transport (`VA-08`). |
| **P1 (Tinggi)** | Hapus rule firewall port yang tidak digunakan (`1883/tcp`) & halaman uji (`/attack-demo.html`) | Meminimalkan *attack surface* (`VA-06`, `VA-09`). |
| **P2 (Menengah)** | Pasang **WAF (ModSecurity / Cloudflare)**, *rate limiting* berbasis API key/akun, dan seragamkan **NTP (UTC)** | Mengatasi keterbatasan *rate limit* per-IP (`VA-09`) dan memastikan akurasi *timeline* forensik. |
