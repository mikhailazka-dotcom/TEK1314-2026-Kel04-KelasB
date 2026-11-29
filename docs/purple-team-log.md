# Purple Team Log — Kelompok 4 (Kelas B)

**Mata Kuliah:** TEK1314 Keamanan Siber  
**Skenario:** *Simulated SOC Engagement — Pengamanan Backend SMILE* (`192.168.4.5`)  
**Alur 5 Tahap (sesuai Panduan Pertemuan 9 Bagian X):**  
`1. Serang (Baseline)` → `2. Deteksi` → `3. Analisis` → `4. Respons (Mitigasi)` → `5. Verifikasi`

---

## Ringkasan Status Purple Team Loop

| Skenario | Kategori | 1. Serang | 2. Deteksi | 3. Analisis | 4. Respons | 5. Verifikasi | Status Siklus |
|---|---|---|---|---|---|---|---|
| **S1 — Reconnaissance** | Reconnaissance | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ Tertutup |
| **S2 — SSH Brute-Force** | Exploitation / Akses | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ Tertutup |
| **S3 — API Key Spoofing & Rate Limiting** | Web / API & Availability | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ Tertutup |

> **Catatan Urutan Pengujian:** Hardening Fase 1 (`A1–C3`) telah diterapkan lebih dulu pada 25 Oktober 2026 (bukti *before/after* tersimpan di `docs/blueteam/evidence/`). Pada pengujian Fase 2 (27–29 November 2026), serangan S1–S3 dijalankan terhadap target yang telah di-hardening untuk memverifikasi efektivitas mitigasi dan kemampuan deteksi Security Onion, serta direkam juga video demonstrasi siklus Purple Team Loop Skenario 2.

---

## S1 — Reconnaissance (Port & Service Scanning)

* **Kategori:** Reconnaissance  
* **Tools Red Team:** `nmap` (TCP SYN full scan `-sS -sV -O -p- -T4`, UDP top-20 `-sU`, NSE HTTP scripts)  
* **Target:** `192.168.4.5` (`smile-backend`) dari `192.168.4.100` (`kali`)  
* **PIC:** Zahra Fadhail Amalia (Red Team) & Radinal Avram Utama (Blue Team)

| Tahap | Pelaksana | Waktu | Aktivitas & Hasil | Bukti |
|---|---|---|---|---|
| **1. Serang (Baseline)** | Red Team | 25 Okt 2026 (baseline awal) & 28–29 Nov 2026 | Sebelum hardening, Nginx membocorkan versi `nginx/1.24.0 (Ubuntu)` di header HTTP dan aturan UFW belum lengkap. Pada fase serangan, Red Team menjalankan `sudo nmap -sS -sV -O -p- -T4 192.168.4.5`, `sudo nmap -sU --top-ports 20 192.168.4.5`, dan `sudo nmap -sS -sV -p 21,23,5000 192.168.4.5`. | [S1 Nmap TCP](redteam/evidence/s1-recon/s1-nmap-tcp.png) · [S1 Nmap UDP](redteam/evidence/s1-recon/s1-nmap-udp.png) · [Sembunyikan Versi Before](blueteam/evidence/Sembunyikan%20versi%20nginx%20Before.jpeg) |
| **2. Deteksi** | Blue Team | 29 Nov 2026, `08:20:18` (Sguil) & `01:18:57 UTC` (Nginx) | Security Onion **Sguil** memicu 5 alert pemindaian UDP dari `192.168.4.100 → 192.168.4.5`: Event `5.1698` (`ET DOS Possible SSDP Amplification Scan`, port 1900), `5.1699` (`GPL SNMP public access udp`, port 161), `5.1700` (`ET TFTP Outbound TFTP Read Request`, port 69), `5.1701` (`ET P2P Vuze BT UDP Connection`, port 49152), `5.1702` (`GPL DNS named version attempt`, port 53). Nginx `access.log` juga mencatat probe NSE (`GET /HNAP1`, `GET /evox/about`, user-agent `Nmap Scripting Engine`). | [S1 Sguil Scan Alert](blueteam/evidence/s1-recon-detection/s1-sguil-scan-alert.png) · [Nginx Access Log](blueteam/evidence/s3-api-monitoring/s3-nginx-access-log.png) |
| **3. Analisis** | Red + Blue | 29 Nov 2026 | Pemindaian agresif (`-T4`) pada seluruh 65.535 port TCP dan 20 port UDP berhasil terdeteksi oleh sensor IDS Security Onion dan log Nginx. *Root cause* risiko pada fase baseline adalah kurangnya pembatasan port via firewall dan eksposur banner versi server Nginx. | — |
| **4. Respons (Mitigasi)** | Blue Team | 25 Okt 2026 | Menerapkan **B1** (UFW `default deny incoming`, whitelist hanya `22, 80, 443, 1883` dari `192.168.4.0/24` via `ens37`), **B2** (`server_tokens off` pada Nginx), dan **C1** (bind Flask `127.0.0.1:5000` & PostgreSQL `127.0.0.1:5432` + `ufw deny 5432/tcp`). | [Firewall Status After](blueteam/evidence/Firewall%20Status%20After.jpeg) · [Sembunyikan Versi After](blueteam/evidence/Sembunyikan%20versi%20nginx%20After.jpeg) · [UFW Verbose](phase-1-baseline/assets/02-ufw-status.png) |
| **5. Verifikasi** | Red + Blue | 28–29 Nov 2026 (`20:17 -0500` & `02:38 -0500`) | Scan ulang Nmap membuktikan **65.531 port TCP berstatus `filtered`** (termasuk `21`, `23`, `5000`, `5432`), `1883/tcp` berstatus `closed`, hanya `22, 80, 443` yang `open`, dan header Nginx tidak lagi membocorkan versi (`Server: nginx`). Seluruh 20 port UDP berstatus `open\|filtered`. Alert IDS tetap terekam di Sguil. | [Nmap Full TCP](phase-1-baseline/assets/03-nmap-full-tcp.png) · [Nmap Filtered Ports](phase-1-baseline/assets/05-nmap-filtered-ports.png) |

---

## S2 — SSH Brute-Force Testing

* **Kategori:** Exploitation / Akses Tidak Sah  
* **Tools Red Team:** `Hydra v9.7` (`hydra -l smileadmin -P passwords.txt -t 1 -f -V ssh://192.168.4.5`)  
* **Target:** `192.168.4.5:22` (`OpenSSH 9.6p1 Ubuntu 3ubuntu13.20`)  
* **PIC:** Mikhail Rafi Azka (Red Team) & Radinal Avram Utama (Blue Team)

| Tahap | Pelaksana | Waktu | Aktivitas & Hasil | Bukti |
|---|---|---|---|---|
| **1. Serang (Baseline)** | Red Team | 25 Okt 2026 (baseline) & 27–28 Nov 2026 | Pada kondisi *before hardening*, `sshd -T` menunjukkan `passwordauthentication yes` dan `permitrootlogin without-password`, sehingga server rentan terhadap tebakan password SSH. Red Team menjalankan simulasi brute-force menggunakan Hydra (`-l smileadmin -P passwords.txt`, 5 kandidat) terhadap `192.168.4.5:22`. | [SSH Auth Before](blueteam/evidence/SSH%20Auth%20Before.jpeg) · [Root Login Before](blueteam/evidence/Root%20Login%20Before.jpeg) · [S2 Hydra SSH](redteam/evidence/s2-ssh-bruteforce/s2-hydra-ssh.png) |
| **2. Deteksi** | Blue Team | 27 Nov 2026, `01:30:23` | Security Onion **Sguil** memicu alert berprioritas tinggi (`Event ID: 5.1654`, `192.168.4.100:54176 → 192.168.4.5:22`): **`ET SCAN LibSSH Based Frequent SSH Connections Likely BruteForce Attack`**. Inspeksi payload paket di Sguil mengonfirmasi tanda tangan library Hydra: `SSH-2.0-libssh_0.12.0` (`53 53 48 2D 32 2E 30 2D 6C 69 62 73 73 68 5F 30 2E 31 32 2E 30`). | [S2 Sguil SSH Brute-Force Alert](blueteam/evidence/s2-ssh-detection/s2-ssh-bruteforce-alert.png) |
| **3. Analisis** | Red + Blue | 27–28 Nov 2026 | *Root cause* potensi kompromi SSH pada sistem IoT backend adalah aktifnya autentikasi berbasis password (`PasswordAuthentication yes`) dan kurangnya pembatasan percobaan login. Signature `libssh` dari Hydra sangat mudah dikenali melalui inspeksi paket (DPI) di Security Onion. | — |
| **4. Respons (Mitigasi)** | Blue Team | 25 Okt 2026 | Menerapkan **A1** (`PasswordAuthentication no`, `PubkeyAuthentication yes`) dan **A2** (`PermitRootLogin no`) pada konfigurasi OpenSSH, sehingga autentikasi hanya menerima *public key* untuk user non-root `smileadmin`. | [SSH Auth After](blueteam/evidence/SSH%20Auth%20After.jpeg) · [Root Login After](blueteam/evidence/Root%20Login%20After.jpeg) · [SSH Hardening Check](phase-1-baseline/assets/08-ssh-hardening.png) |
| **5. Verifikasi** | Red + Blue | 28 Nov 2026, `20:44:10` | Percobaan ulang `hydra -l smileadmin -P passwords.txt -t 1 -f -V ssh://192.168.4.5` **gagal seketika (0% berhasil)** dengan pesan: `[ERROR] target ssh://192.168.4.5:22/ does not support password authentication (method reply 4)`. Siklus demonstrasi ini juga terekam lengkap dalam video demo Purple Team Loop Skenario 2. | [S2 Hydra Ditolak](redteam/evidence/s2-ssh-bruteforce/s2-hydra-ssh.png) · Video: `video demo purple team loop skenario 2.mp4` |

---

## S3 — API Key Spoofing & Rate Limiting Testing

* **Kategori:** Web / API & Availability (terkontrol)  
* **Tools Red Team:** Browser (`https://192.168.4.5/attack-demo.html`), `cURL 8.20.0` (`for i in {1..20}`)  
* **Target:** `https://192.168.4.5/api/v1/` (Nginx reverse proxy → Flask API `127.0.0.1:5000`)  
* **PIC:** Zahra Fadhail Amalia (Red Team) & Radinal Avram Utama (Blue Team)

| Tahap | Pelaksana | Waktu | Aktivitas & Hasil | Bukti |
|---|---|---|---|---|
| **1. Serang (Baseline)** | Red Team | 25 Okt 2026 (baseline) & 29 Nov 2026 (`01:57–01:59 UTC`) | Sebelum hardening, Nginx belum memiliki `limit_req_zone` pada `/api/v1/` dan HTTP berjalan tanpa enkripsi (`200 OK` di port `80`). Pada pengujian S3: (a) Red Team mengirim API key palsu `FAKE-API-KEY-12345` ke `https://192.168.4.5/api/v1/` melalui `/attack-demo.html`; (b) Red Team mengirim burst 20 request cepat menggunakan `curl -k -s ... https://192.168.4.5/api/v1/`. | [Nginx Rate Limit Before](blueteam/evidence/Nginx%20Rate%20Limiting%20Before.jpeg) · [S3 API Key Spoofing](redteam/evidence/s3-api-security/s3-api-key-spoofing.png) · [S3 Nginx Rate Limiting](redteam/evidence/s3-api-security/s3-nginx-rate-limiting.png) |
| **2. Deteksi** | Blue Team | 29 Nov 2026, `01:57:43–01:59:50 UTC` (`08:59:51 WIB`) | 1) Nginx `/var/log/nginx/access.log` mencatat akses ke `/attack-demo.html`, respons `401` pada `01:57:43`, serta 20 request `curl/8.20.0` pada `01:59:50` (12× `401`, 7× `429`, 1× `401`).<br>2) **Kibana Discover** (Security Onion, via `syslog-ng` dari `192.168.4.5`) menangkap real-time baik log akses (`401`) maupun error log Nginx: `limiting requests, excess: 10.020–10.370 by zone "api_limit", client: 192.168.4.100, request: "GET /api/v1/ HTTP/1.1"`. | [S3 Nginx Access Log](blueteam/evidence/s3-api-monitoring/s3-nginx-access-log.png) · [S3 Kibana Detection](blueteam/evidence/s3-api-monitoring/s3-kibana-nginx-detection.png) |
| **3. Analisis** | Red + Blue | 29 Nov 2026 | Endpoint REST API IoT merupakan jalur utama pengiriman telemetri sensor; tanpa validasi `X-API-KEY` dan *rate limiting*, penyerang dapat menyuntikkan data sensor palsu (*data poisoning*) atau membanjiri backend Flask/PostgreSQL (*resource exhaustion*). Pengiriman log Nginx ke Kibana via `syslog-ng` sangat krusial karena payload trafik HTTPS terenkripsi tidak dapat dibaca mentah di jaringan. | — |
| **4. Respons (Mitigasi)** | Blue Team | 25 Okt 2026 | Menerapkan **B3** (`limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;` + `limit_req zone=api_limit burst=10 nodelay; limit_req_status 429;`), **C3** (HTTP→HTTPS `301` + HSTS `max-age=300`), validasi `X-API-KEY` di backend Flask, dan penyimpanan kredensial di `.env` (`chmod 600`). | [Nginx Rate Limit After](blueteam/evidence/Nginx%20Rate%20Limiting%20After.jpeg) · [Redirect HTTPS & HSTS](blueteam/evidence/redirect%20http%20ke%20httpss%20After.jpeg) · [File .env After](blueteam/evidence/Mengamankan%20kredensial%20database%20via%20file.env%20After.jpeg) |
| **5. Verifikasi** | Red + Blue | 29 Nov 2026 (`01:57–01:59 UTC`) | 1) Request dengan `FAKE-API-KEY-12345` ditolak dengan **`HTTP 401 Unauthorized`** (`Invalid or missing API Key`).<br>2) Uji 20 request cepat menghasilkan **Request 1–12: `HTTP 401`**, **Request 13–19: `HTTP 429 Too Many Requests`** (rate limiter aktif), dan **Request 20: `HTTP 401`** (token bucket pulih tanpa membuat layanan lumpuh). Seluruh aktivitas tercatat di Nginx log & Kibana. | [S3 API Key Spoofing](redteam/evidence/s3-api-security/s3-api-key-spoofing.png) · [S3 Rate Limiting Output](redteam/evidence/s3-api-security/s3-nginx-rate-limiting.png) · [S3 Kibana Detection](blueteam/evidence/s3-api-monitoring/s3-kibana-nginx-detection.png) |

---

## Ringkasan Evaluasi & Risiko Residual

| Skenario | Hasil Akhir Setelah Hardening | Deteksi Security Onion | Risiko Residual / Rekomendasi |
|---|---|---|---|
| **S1 — Reconnaissance** | 65.531 port TCP `filtered`; hanya `22, 80, 443` `open`; banner versi Nginx tersembunyi | ✅ Sguil (`5.1698`–`5.1702`) + Nginx log | Hapus rule UFW `1883/tcp` jika MQTT tidak dipakai; pertimbangkan pembatasan ICMP/UDP rate. |
| **S2 — SSH Brute-Force** | 100% diblokir di level protokol (`PasswordAuthentication no`, `PermitRootLogin no`) | ✅ Sguil (`5.1654` — LibSSH BruteForce) | Tambahkan `fail2ban` dan persempit UFW port `22` dari subnet `/24` menjadi hanya IP admin dengan `ufw limit`. |
| **S3 — API Key & Rate Limit** | Key palsu ditolak `401`; burst dibatasi `429` dan pulih otomatis | ✅ Nginx log + Kibana Discover (`syslog-ng`) | Rate limit masih per-IP (dapat di-bypass banyak IP); untuk produksi tambahkan WAF, autentikasi per-node/JWT, dan rotasi `X-API-KEY` berkala. |

*Terakhir diperbarui: 29 November 2026*
