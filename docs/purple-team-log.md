# Purple Team Log — Kelompok 4 (Kelas B)

**Mata Kuliah:** TEK1314 Keamanan Siber  
**Skenario:** *Simulated SOC Engagement — Pengamanan Backend SMILE* (`192.168.4.5`)  
**Alur 5 Tahap (sesuai Panduan Pertemuan 9 Bagian X):**  
`1. Serang (Baseline)` → `2. Deteksi` → `3. Analisis` → `4. Respons (Mitigasi)` → `5. Verifikasi`

**Alur kerja:** Red menjalankan serangan, Blue mencatat deteksi & analisis *root cause*, Blue menerapkan mitigasi, lalu Red mengulangi serangan yang sama untuk verifikasi. Seluruh bukti tersimpan di [`docs/redteam/evidence/`](redteam/evidence/) dan [`docs/blueteam/evidence/`](blueteam/evidence/).

> **Catatan urutan:** Untuk S1 dan S3, hardening dasar diterapkan pada Fase 1 (25 Okt 2026) lalu diverifikasi ulang pada Fase 2 (28–29 Nov 2026). Khusus **S2 (Brute-Force SSH)**, ditemukan celah *configuration override* nyata di `/etc/ssh/sshd_config.d/50-cloud-init.conf` yang membuat serangan Red Team sempat berhasil menembus meski Blue Team mengira SSH sudah di-hardening — siklus 5 tahapnya tertutup penuh dengan perbaikan override + pemasangan `fail2ban`.

---

## Ringkasan Status Purple Team Loop

| Skenario | Kategori | 1. Serang | 2. Deteksi | 3. Analisis | 4. Respons | 5. Verifikasi | Status Siklus |
|---|---|---|---|---|---|---|---|
| **S1 — Reconnaissance** | Reconnaissance | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ Tertutup |
| **S2 — SSH Brute-Force** | Exploitation / Akses | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ Tertutup |
| **S3 — API Key Spoofing & Rate Limiting** | Web / API & Availability | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ Tertutup |

---

## S1 — Reconnaissance (Port & Service Scanning)

* **Kategori:** Reconnaissance  
* **Tools Red Team:** `nmap` (TCP SYN full scan `-sS -sV -O -p- -T4`, UDP top-20 `-sU`, NSE HTTP scripts)  
* **Target:** `192.168.4.5` (`smile-backend`) dari `192.168.4.100` (`kali`)  
* **PIC:** Zahra Fadhail Amalia (Red Team) & Radinal Avram Utama (Blue Team)

| Tahap | Pelaksana | Waktu | Aktivitas & Hasil | Bukti |
|---|---|---|---|---|
| **1. Serang (Baseline)** | Red Team (Zahra) | 25 Okt 2026 (baseline) & 28–29 Nov 2026 | Sebelum hardening, Nginx membocorkan versi `nginx/1.24.0 (Ubuntu)` di header HTTP dan aturan UFW belum lengkap. Pada fase serangan, Red Team menjalankan `sudo nmap -sS -sV -O -p- -T4 192.168.4.5`, `sudo nmap -sU --top-ports 20 192.168.4.5`, dan `sudo nmap -sS -sV -p 21,23,5000 192.168.4.5`. | [S1 Nmap TCP](redteam/evidence/s1-recon/s1-nmap-tcp.png) · [S1 Nmap UDP](redteam/evidence/s1-recon/s1-nmap-udp.png) · [Sembunyikan Versi Before](blueteam/evidence/Sembunyikan%20versi%20nginx%20Before.jpeg) |
| **2. Deteksi** | Blue Team (Radinal) | 29 Nov 2026, `08:20:18` (Sguil) & `19:42–19:45 WIB` (Squert/Kibana) | 1) Security Onion **Squert** & **Kibana NIDS Alert Summary** menangkap alert `ET SCAN Nmap Scripting Engine` (`2009358`), `Possible Nmap User-Agent` (`2024364`), `Potential SSH Scan` (`13×`), serta VNC/MSSQL/Oracle Scan dari `192.168.4.100 → 192.168.4.5`.<br>2) **Sguil** memicu 5 alert pemindaian UDP (`5.1698`–`5.1702`: SSDP `1900`, SNMP `161`, TFTP `69`, Vuze `49152`, DNS `53`). Nginx `access.log` mencatat probe NSE (`GET /HNAP1`, `GET /evox/about`). | [S1 Sguil Scan Alert](blueteam/evidence/s1-recon-detection/s1-sguil-scan-alert.png) · [Nginx Access Log](blueteam/evidence/s3-api-monitoring/s3-nginx-access-log.png) · [Video Demo S1](final/Video%20Demo%20PBL%20Siber_Kelompok%204_B.mp4) |
| **3. Analisis** | Red + Blue | 29 Nov 2026 | Pemindaian agresif (`-T4`) pada 65.535 port TCP dan 20 port UDP terdeteksi oleh IDS Security Onion. Audit `sudo ufw status numbered` mengungkap **Rule `[1]` masih membuka port `22/tcp` untuk seluruh subnet `192.168.4.0/24`**, sehingga penyerang dapat memetakan banner `OpenSSH 9.6p1` pada port 22. | — |
| **4. Respons (Mitigasi)** | Blue Team (Radinal) | 25 Okt 2026 & 29 Nov 2026 | 1) **Hardening dasar (Fase 1):** **B1** (UFW `default deny incoming`), **B2** (`server_tokens off`), **C1** (bind Flask `127.0.0.1:5000` & PostgreSQL `127.0.0.1:5432` + `ufw deny 5432/tcp`).<br>2) **Mitigasi terarah S1 (29 Nov 2026):** Menyisipkan rule UFW **prioritas nomor `[1]`** pada `ens37` (`sudo ufw insert 1 deny in on ens37 from 192.168.4.100 to 192.168.4.5 port 22 proto tcp`) agar akses SSH dari IP penyerang diblokir sementara layanan web `80/443` tetap berjalan. | [Firewall Status After](blueteam/evidence/Firewall%20Status%20After.jpeg) · [Sembunyikan Versi After](blueteam/evidence/Sembunyikan%20versi%20nginx%20After.jpeg) · [Video Demo S1](final/Video%20Demo%20PBL%20Siber_Kelompok%204_B.mp4) |
| **5. Verifikasi** | Red + Blue | 28–29 Nov 2026 | Scan ulang `sudo nmap -sS -sV -p 22,80,443 192.168.4.5` membuktikan **port `22/tcp` berubah dari `open` (`OpenSSH 9.6p1`) menjadi `filtered` tanpa bocoran versi**, sedangkan **port `80` & `443` tetap `open`** (`Server: nginx` tanpa versi) dan 65.531 port lain `filtered`. Alert `ET SCAN` tetap terekam di Squert/Kibana. | [Nmap Full TCP](phase-1-baseline/assets/03-nmap-full-tcp.png) · [Nmap Filtered Ports](phase-1-baseline/assets/05-nmap-filtered-ports.png) · [Video Demo S1](final/Video%20Demo%20PBL%20Siber_Kelompok%204_B.mp4) |

---

## S2 — Brute-Force SSH

* **Kategori:** Exploitation / Akses Tidak Sah  
* **Tools Red Team:** `Hydra v9.7` (`hydra -l smileadmin -P passwords.txt ... ssh://192.168.4.5`)  
* **Target:** `192.168.4.5:22` (`OpenSSH 9.6p1 Ubuntu 3ubuntu13.20`)  
* **PIC:** Mikhail Rafi Azka (Red Team) & Radinal Avram Utama (Blue Team)

**Konteks khusus skenario ini:** Blue Team sempat mengira hardening SSH sudah selesai karena sudah mengubah `PasswordAuthentication no` pada `/etc/ssh/sshd_config`, tetapi ternyata file *override* `/etc/ssh/sshd_config.d/50-cloud-init.conf` (bawaan `cloud-init`) masih berisi `PasswordAuthentication yes`. Karena OpenSSH membaca direktori `sshd_config.d/` lebih dulu, setting **efektif** di server tetap `yes` walaupun file utama tampak sudah `no`. Red Team memanfaatkan celah tersembunyi ini.

| Tahap | Pelaksana | Waktu | Aktivitas & Hasil | Bukti |
|---|---|---|---|---|
| **1. Serang (Baseline)** | Red Team (Mikhail) | 27 Nov 2026 | Hydra SSH dengan wordlist kustom (`passwords.txt`, 5 kandidat password) terhadap akun `smileadmin` di `192.168.4.5:22`, dijalankan setelah Blue Team *mengira* hardening sudah selesai. **Hasil: Berhasil mengirim percobaan password** karena setting efektif masih `yes` akibat *override* di `50-cloud-init.conf`. | [SSH Auth Before (`passwordauthentication yes`)](blueteam/evidence/SSH%20Auth%20Before.jpeg) · Video Demo S2 |
| **2. Deteksi** | Blue Team (Radinal) | 27 Nov 2026, `01:30:23` | 1) Security Onion **Sguil** memicu alert berprioritas tinggi (`Event ID: 5.1654`, `192.168.4.100:54176 → 192.168.4.5:22`): **`ET SCAN LibSSH Based Frequent SSH Connections Likely BruteForce Attack`**, dengan payload DPI **`SSH-2.0-libssh_0.12.0`**.<br>2) *Cross-check* setting efektif di target dengan `sudo sshd -T \| grep -i passwordauthentication` mengungkap hasil masih **`yes`** (bertentangan dengan dugaan awal Blue Team). | [S2 Sguil SSH Brute-Force Alert](blueteam/evidence/s2-ssh-detection/s2-ssh-bruteforce-alert.png) · [SSH Auth Before](blueteam/evidence/SSH%20Auth%20Before.jpeg) |
| **3. Analisis** | Red + Blue | 27–28 Nov 2026 | **Klasifikasi Insiden:** *Unauthorized Access Attempt*. **Root Cause:** *human error* pada urutan prioritas konfigurasi OpenSSH — Blue Team hanya mengedit `/etc/ssh/sshd_config` tanpa memeriksa file *override* di `/etc/ssh/sshd_config.d/50-cloud-init.conf`, serta belum adanya lapisan pertahanan kedua (`fail2ban`). | — |
| **4. Respons (Mitigasi)** | Blue Team (Radinal) | 28 Nov 2026 | Mitigasi diterapkan dalam **2 lapis (*defense in depth*)**:<br>**(a) Perbaikan utama:** Mengubah `/etc/ssh/sshd_config.d/50-cloud-init.conf` menjadi `PasswordAuthentication no` & `PermitRootLogin no`, lalu memverifikasi setting efektif lewat `sudo sshd -T` hingga terkonfirmasi `no` di kedua file.<br>**(b) Lapisan kedua:** Memasang dan mengaktifkan **`fail2ban`** (jail `sshd`, diverifikasi via `sudo fail2ban-client status sshd`) agar apabila *human error* serupa terulang, IP penyerang tetap otomatis ter-banned setelah beberapa percobaan gagal. | [SSH Auth After (`passwordauthentication no`)](blueteam/evidence/SSH%20Auth%20After.jpeg) · [Root Login After (`permitrootlogin no`)](blueteam/evidence/Root%20Login%20After.jpeg) · [Verifikasi sshd -T](phase-1-baseline/assets/08-ssh-hardening.png) · Video Demo S2 |
| **5. Verifikasi** | Red + Blue | 28 Nov 2026, `20:44:10` | **(a) Serangan ulang:** Menjalankan ulang `hydra -l smileadmin -P passwords.txt -t 1 -f -V ssh://192.168.4.5` → **gagal total (0% berhasil)** sejak tahap negosiasi sebelum satu password pun dicoba: `[ERROR] target ssh://192.168.4.5:22/ does not support password authentication (method reply 4)`.<br>**(b) Uji cadangan `fail2ban`:** Mengaktifkan sementara `PasswordAuthentication yes` untuk mensimulasikan *human error* terulang, menjalankan Hydra, dan membuktikan **`fail2ban` otomatis mem-banned IP Attacker** (`fail2ban-client status sshd`).<br>**(c) Temuan *Detection Gap* (HIDS):** Percobaan tunggal yang gagal di negosiasi tidak memicu threshold NIDS; pemeriksaan `sudo /var/ossec/bin/agent_control -l` di Security Onion menunjukkan hanya 1 agent terdaftar (`SecOnion` sendiri) — **Target Node belum terpasang agent OSSEC/Wazuh**. | [S2 Hydra Ditolak](redteam/evidence/s2-ssh-bruteforce/s2-hydra-ssh.png) · [Video Demo S2](final/Video%20Demo%20PBL%20Siber_Kelompok%204_B.mp4) |

**Pelajaran S2:** Satu baris konfigurasi *override* (`50-cloud-init.conf`) dapat membatalkan seluruh hardening SSH — SOP wajib selalu memverifikasi konfigurasi **efektif** dengan `sshd -T`, bukan hanya membaca file config manual. `fail2ban` terbukti efektif sebagai pertahanan berlapis saat kontrol utama gagal akibat *human error*. Rekomendasi lanjutan: pasang agent **OSSEC/Wazuh** di Target Node untuk menutup *visibility gap* HIDS.

---

## S3 — Validasi API Key & Rate Limiting

* **Kategori:** Web / API & Availability (terkontrol)  
* **Tools Red Team:** **Burp Suite Repeater**, Browser (`https://192.168.4.5/attack-demo.html`), `cURL 8.20.0` (`for i in {1..20}`), **Wireshark** (`eth2`)  
* **Target:** `https://192.168.4.5/api/v1/` (Nginx reverse proxy → Flask API `127.0.0.1:5000`)  
* **PIC:** Zahra Fadhail Amalia (Red Team) & Radinal Avram Utama (Blue Team)

| Tahap | Pelaksana | Waktu | Aktivitas & Hasil | Bukti |
|---|---|---|---|---|
| **1. Serang (Baseline)** | Red Team (Zahra) | 25 Okt 2026 (baseline) & 29 Nov 2026 | Sebelum hardening, Nginx belum memiliki `limit_req_zone` pada `/api/v1/` dan HTTP berjalan tanpa enkripsi (`200 OK` di port `80`). Pada pengujian S3: (a) Red Team memanipulasi header `X-Api-Key` menjadi `API_KEY_ATTACKER` lewat **Burp Suite Repeater** (dan `FAKE-API-KEY-12345` via `/attack-demo.html`); (b) Red Team mengirim burst 20 request cepat menggunakan `curl -k -s ... https://192.168.4.5/api/v1/`. | [Nginx Rate Limit Before](blueteam/evidence/Nginx%20Rate%20Limiting%20Before.jpeg) · [S3 API Key Spoofing](redteam/evidence/s3-api-security/s3-api-key-spoofing.png) · [Video Demo S3](final/Video%20Demo%20PBL%20Siber_Kelompok%204_B.mp4) |
| **2. Deteksi** | Blue Team (Radinal) | 29 Nov 2026 | 1) Nginx `access.log` & `error.log` mencatat respons `401`, `429`, dan pelanggaran rate limit (`limiting requests, excess: 10.020–10.830 by zone "api_limit", client: 192.168.4.100`).<br>2) **Kibana** (Security Onion, via `syslog-ng` dari `192.168.4.5`) memantau log terpusat (`1.287` log) termasuk error `api_limit`.<br>3) **Wireshark** (`eth2`, filter `ip.addr == 192.168.4.100 && ip.addr == 192.168.4.5`) memverifikasi seluruh trafik port `443` berjalan dalam enkripsi **`TLSv1.3`** (`Application Data` tidak terbaca plaintext). | [S3 Nginx Access Log](blueteam/evidence/s3-api-monitoring/s3-nginx-access-log.png) · [S3 Kibana Detection](blueteam/evidence/s3-api-monitoring/s3-kibana-nginx-detection.png) · [Video Demo S3](final/Video%20Demo%20PBL%20Siber_Kelompok%204_B.mp4) |
| **3. Analisis** | Red + Blue | 29 Nov 2026 | Endpoint REST API IoT merupakan jalur utama pengiriman telemetri sensor; tanpa validasi `X-API-KEY` dan *rate limiting*, penyerang dapat menyuntikkan data sensor palsu (*data poisoning*) atau membanjiri backend Flask/PostgreSQL (*resource exhaustion*). Hasil Wireshark membuktikan enkripsi `TLSv1.3` melindungi kunci API di jaringan, sekaligus menegaskan pentingnya `syslog-ng` ke Kibana agar serangan di balik HTTPS tetap terdeteksi. | — |
| **4. Respons (Mitigasi)** | Blue Team (Radinal) | 25 Okt 2026 | Menerapkan **B3** (`limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;` + `limit_req zone=api_limit burst=10 nodelay; limit_req_status 429;`), **C3** (HTTP→HTTPS `301` + HSTS `max-age=300`), validasi `X-API-KEY` di backend Flask, dan penyimpanan kredensial di `.env` (`chmod 600`). | [Nginx Rate Limit After](blueteam/evidence/Nginx%20Rate%20Limiting%20After.jpeg) · [Redirect HTTPS & HSTS](blueteam/evidence/redirect%20http%20ke%20httpss%20After.jpeg) · [File .env After](blueteam/evidence/Mengamankan%20kredensial%20database%20via%20file.env%20After.jpeg) |
| **5. Verifikasi** | Red + Blue | 29 Nov 2026 | 1) Manipulasi `X-Api-Key: API_KEY_ATTACKER` di Burp Suite ditolak **`HTTP 401 Unauthorized`** (`Invalid or missing API Key`), `Server: nginx` tanpa versi, dan HSTS aktif.<br>2) Burst 20 request `cURL` otomatis direm menjadi **`HTTP 429 Too Many Requests`** setelah melewati kuota `burst=10` dan pulih otomatis tanpa melumpuhkan layanan.<br>3) Wireshark membuktikan enkripsi penuh `TLSv1.3`, dan seluruh log tercatat di Nginx & Kibana. | [S3 API Key Spoofing](redteam/evidence/s3-api-security/s3-api-key-spoofing.png) · [S3 Rate Limiting Output](redteam/evidence/s3-api-security/s3-nginx-rate-limiting.png) · [Video Demo S3](final/Video%20Demo%20PBL%20Siber_Kelompok%204_B.mp4) |

---

## Ringkasan Temuan & Status Setelah Mitigasi

| Skenario | Kerentanan / Celah | CVE / CWE | Status Setelah Mitigasi & Risiko Residual |
|---|---|---|---|
| **S1 — Reconnaissance** | Eksposur banner versi Nginx (`1.24.0`) & port jaringan tidak dibatasi | CWE-200 / CWE-284 | ✅ Tertutup (UFW `default deny`, 65.531 port `filtered`, `server_tokens off`, alert Sguil aktif). Residual: hapus rule UFW `1883/tcp` jika MQTT tidak dipakai. |
| **S2 — Brute-Force SSH** | `PasswordAuthentication` tetap aktif via file *override* `50-cloud-init.conf` yang terlewat saat hardening awal; belum ada agent HIDS di Target Node | CWE-307 / CWE-16 | ✅ Celah *override* tertutup (verified via `sshd -T`) + lapisan tambahan **`fail2ban`** terpasang & teruji *auto-ban*. Residual: gap monitoring HIDS (**agent OSSEC/Wazuh** belum terpasang di target) & persempit UFW port 22 dari `/24` ke IP admin. |
| **S3 — API Key & Rate Limit** | Endpoint `/api/v1/` tanpa *rate limiting* & trafik HTTP plaintext sebelum hardening | CWE-770 / CWE-319 | ✅ Validasi `X-API-KEY` (`401`), rate limiting (`429`), HTTPS/HSTS, dan logging Kibana aktif. Residual: rate limit masih per-IP; untuk produksi tambahkan WAF, sertifikat CA resmi, dan rotasi API key berkala. |

*Terakhir diperbarui: 29 November 2026*
