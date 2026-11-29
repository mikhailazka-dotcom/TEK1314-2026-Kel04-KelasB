# LOGBOOK PBL KEAMANAN SIBER (TEK1314)
## Kelompok 4 — Kelas B

**Skenario:** *Simulated SOC Engagement — Pengamanan Backend Sistem Monitoring Tanah Berbasis IoT (SMILE)*  
**Target Lab:** `192.168.4.5` (`smile-backend` — Ubuntu Server 22.04 LTS, data dummy)

| Nama | NIM | Peran |
|---|---|---|
| Azaria Nur Febriasari | `J0404241041` | Lead Analyst |
| Radinal Avram Utama | `J0404241161` | Blue Team |
| Zahra Fadhail Amalia | `J0404241046` | Red Team |
| Mikhail Rafi Azka | `J0404241168` | Red Team |

---

## Ringkasan Progres per Fase

| Fase / Minggu | Fokus Kegiatan | PIC | Status | Artefak Utama |
|---|---|---|---|---|
| **Minggu 1–3** | Pembentukan tim, studi arsitektur SMILE, instalasi VM (laptop utama & cadangan) | Semua | ✅ Selesai | `docs/Laptop Utama/`, `docs/Laptop Backup/` |
| **Minggu 4** | Perancangan topologi logis & skema IP `192.168.4.0/24` | Blue + Lead | ✅ Selesai | `docs/design/topology.png`, `docs/design/ip_plan.md` |
| **Minggu 5–7** | Setup 3 VM (Ubuntu, Kali, Security Onion), hardening 8 kontrol, Baseline Report | Blue + Lead | ✅ Selesai | `docs/phase-1-baseline/baseline-report.md`, `docs/blueteam/hardening_checklist.md` |
| **Minggu 9** | Presentasi checkpoint Fase 1 → Fase 2, Deklarasi Tech Stack, Attack Plan | Semua | ✅ Selesai | `docs/presentation-minggu9/`, `docs/redteam/attack_plan.md` |
| **Minggu 10–11** | Eksekusi S1, S2, S3 + monitoring Sguil/Kibana + Purple Team Loop + VAR | Red + Blue | ✅ Selesai | `docs/redteam/evidence/`, `docs/blueteam/evidence/`, `docs/purple-team-log.md`, `docs/phase-2-va/vulnerability-assessment-report.md` |
| **Minggu 12–14** | Analisis insiden, penyusunan Final Incident Report (PDF NIST SP 800-61r2), dan editing video demo gabungan S1–S3 | Semua | ✅ Selesai | `docs/final/incident_report.pdf`, `docs/final/Video Demo PBL Siber_Kelompok 4_B.mp4` |
| **Minggu 15** | Finalisasi slide presentasi akhir & demo final | Semua | 🟨 Berjalan | Slide final |

---

## Catatan Aktivitas Detail

### 1. Persiapan Lingkungan Lab & Desain Topologi (Minggu 1–5)
* **Aktivitas:**
  * Menentukan peran kelompok (Lead, Red Team, Blue Team) dan memilih backend sistem **SMILE** sebagai objek replika.
  * Menyiapkan 3 VM pada segmen internal `192.168.4.0/24`: Ubuntu Server (`192.168.4.5`), Kali Linux (`192.168.4.100`), dan Security Onion (`192.168.4.200` dengan interface SPAN *promiscuous mode*).
  * Membangun layanan replika backend: Nginx reverse proxy (`80/443`), Flask REST API (`127.0.0.1:5000`, endpoint `/api/v1/` dengan autentikasi `X-API-KEY`), dan PostgreSQL (`127.0.0.1:5432`).
* **Kendala & Solusi:**
  * Spesifikasi RAM/CPU laptop terbatas saat menjalankan 3 VM bersamaan → diselesaikan dengan alokasi RAM efisien, menjalankan target dalam mode CLI/headless, serta beralih dari Metasploitable 2 ke Ubuntu Server 22.04 LTS agar selaras dengan backend SMILE asli.
  * Setup Security Onion sensitif terhadap kapasitas disk/RAM dan konfigurasi *Promiscuous Mode* → dipastikan *Allow All* pada virtual switch sebelum instalasi.

### 2. Server Hardening & Baseline Review — Fase 1 (Minggu 6–8, diverifikasi 25 Okt 2026)
* **Aktivitas (Blue Team — Radinal):**
  * **A1 & A2 (SSH):** Mengubah `PasswordAuthentication` dari `yes` → `no`, `PermitRootLogin` dari `without-password` → `no`, mempertahankan `PubkeyAuthentication yes` untuk user non-root `smileadmin`.
  * **B1 (Firewall UFW):** Mengaktifkan UFW (`default deny incoming`, `allow outgoing`), whitelist port `22, 80, 443, 1883` hanya dari `192.168.4.0/24` pada interface `ens37`.
  * **B2 & B3 (Nginx):** Mengaktifkan `server_tokens off` (`nginx/1.24.0 (Ubuntu)` → `nginx`), mengonfigurasi rate limit `limit_req_zone ... zone=api_limit:10m rate=5r/s;` dan `limit_req zone=api_limit burst=10 nodelay; limit_req_status 429;` pada `location /api/v1/`.
  * **C1 (Isolasi DB & API):** Menambahkan `ufw deny 5432/tcp` (IPv4/IPv6) dan memastikan PostgreSQL hanya listen di `127.0.0.1:5432` serta Flask API di `127.0.0.1:5000`.
  * **C2 (Kredensial `.env`):** Mengubah izin `~/cyber-pbl/db-credentials-lab/.env` dari `644` menjadi `600` (`-rw-------`, owner `smileadmin`).
  * **C3 (HTTPS & HSTS):** Menerapkan redirect `301 Moved Permanently` dari HTTP (`80`) ke HTTPS (`443`) serta header `Strict-Transport-Security: max-age=300`.
* **Bukti:** [`docs/blueteam/hardening_checklist.md`](docs/blueteam/hardening_checklist.md) dan [`docs/phase-1-baseline/baseline-report.md`](docs/phase-1-baseline/baseline-report.md).

### 3. Checkpoint Presentasi Minggu ke-9
* **Aktivitas (Semua Anggota):**
  * Menyusun dan mengunggah slide presentasi [`docs/presentation-minggu9/Presentasi Kelompok 4-Minggu 9.pdf`](docs/presentation-minggu9/Presentasi%20Kelompok%204-Minggu%209.pdf), deklarasi tech stack [`tech_stack_declaration.md`](docs/presentation-minggu9/tech_stack_declaration.md), serta rencana serangan [`docs/redteam/attack_plan.md`](docs/redteam/attack_plan.md).

### 4. Eksekusi Skenario Serangan & Monitoring SOC — Fase 2 (27–29 November 2026)
* **S1 — Reconnaissance (Red: Zahra, Blue: Radinal):**
  * Menjalankan `nmap -sS -sV -O -p- -T4 192.168.4.5` (28 Nov 2026, 20:17 -0500 / 29 Nov 01:17 UTC), `nmap -sU --top-ports 20`, dan scan port spesifik `21, 23, 5000`.
  * Hasil: hanya `22/tcp` (`OpenSSH 9.6p1`), `80/tcp` (`nginx`), `443/tcp` (`ssl/http nginx`) yang `open`; `1883/tcp` `closed`; 65.531 port TCP lain termasuk `21, 23, 5000, 5432` berstatus `filtered`.
  * Deteksi: Sguil mencatat 5 alert pemindaian UDP (`5.1698`–`5.1702` pada 29 Nov 2026 08:20:18), dan Nginx mencatat NSE probe (`/HNAP1`, `/evox/about`).
* **S2 — SSH Brute-Force Testing (Red: Mikhail, Blue: Radinal):**
  * Menemukan celah nyata: meski `/etc/ssh/sshd_config` sudah diset `PasswordAuthentication no`, file *override* `/etc/ssh/sshd_config.d/50-cloud-init.conf` masih `yes` sehingga setting efektif (`sshd -T`) tetap `yes` dan percobaan awal Hydra sempat berhasil masuk tahap uji password.
  * Deteksi: Sguil mencatat alert `5.1654` (`2026-11-27 01:30:23`, `192.168.4.100:54176 → 192.168.4.5:22`): `ET SCAN LibSSH Based Frequent SSH Connections Likely BruteForce Attack` dengan payload `SSH-2.0-libssh_0.12.0`, dan `sshd -T` mengungkap mismatch konfigurasi.
  * Mitigasi 2 lapis: memperbaiki `50-cloud-init.conf` menjadi `no` (verified via `sshd -T`) serta memasang dan menguji **`fail2ban`** (jail `sshd`, terbukti *auto-ban* IP attacker pada uji cadangan).
  * Verifikasi ulang (`28 Nov 2026, 20:44:10`): `hydra -l smileadmin -P passwords.txt -t 1 -f -V ssh://192.168.4.5` gagal seketika (`target ssh://192.168.4.5:22/ does not support password authentication (method reply 4)`). Juga ditemukan *detection gap* HIDS: `sudo /var/ossec/bin/agent_control -l` menunjukkan Target Node belum terpasang agent OSSEC/Wazuh.
  * Merekam demonstrasi video *Purple Team Loop* untuk Skenario 2 (`video demo purple team loop skenario 2.mp4`).
* **S3 — API Key Spoofing & Rate Limiting (Red: Zahra, Blue: Radinal):**
  * Uji *spoofing* melalui `https://192.168.4.5/attack-demo.html` dengan key palsu `FAKE-API-KEY-12345` → ditolak dengan `HTTP 401 Unauthorized`.
  * Uji *burst* 20 request `curl` beruntun ke `https://192.168.4.5/api/v1/` (29 Nov 2026, 01:59:50 UTC / 08:59:50 WIB) → Request 1–12 `HTTP 401`, Request 13–19 `HTTP 429 Too Many Requests`, Request 20 pulih ke `HTTP 401`.
  * Deteksi: Nginx `access.log` dan `error.log` (`limiting requests, excess: 10.020–10.370 by zone "api_limit"`) terindeks real-time pada **Kibana Discover** melalui `syslog-ng`.

### 5. Pelaporan Fase 2, Fase 3 & Finalisasi Demo (29 November 2026)
* **Aktivitas (Lead + Blue + Red):**
  * Merapikan struktur direktori GitHub (`docs/phase-1-baseline/`, `docs/purple-team-log.md`, `docs/final/`, `.gitignore`, `SECURITY.md`, `rules-of-engagement.md`).
  * Melengkapi [`docs/purple-team-log.md`](docs/purple-team-log.md) berdasarkan seluruh bukti aktual S1–S3 termasuk video demo S1 (Squert/Kibana + `ufw insert 1 deny`), S2 (`50-cloud-init.conf` + Fail2ban), dan S3 (Burp Suite Repeater + cURL burst + Wireshark `TLSv1.3`).
  * Menyusun **Vulnerability Assessment Report (VAR)** di [`docs/phase-2-va/vulnerability-assessment-report.md`](docs/phase-2-va/vulnerability-assessment-report.md).
  * Menyusun & mengekspor **Final Incident Report (Standar NIST SP 800-61r2)** ke [`docs/final/incident_report.pdf`](docs/final/incident_report.pdf) dan [`docs/phase-3-incident/incident-response-report-nist.md`](docs/phase-3-incident/incident-response-report-nist.md).
  * Mengedit dan mengunggah video demo gabungan Purple Team Loop (`S1–S3`) pada [`docs/final/Video Demo PBL Siber_Kelompok 4_B.mp4`](docs/final/Video%20Demo%20PBL%20Siber_Kelompok%204_B.mp4).

---

## Checklist Pekerjaan Akhir Menuju Presentasi Final (Minggu 15)

- [x] Persiapan lingkungan lab 3 VM & konektivitas segmen `192.168.4.0/24`
- [x] Hardening 8 kontrol wajib (kategori A/B/C) + bukti before/after
- [x] Security Baseline Report (Fase 1)
- [x] Eksekusi Red Team S1, S2, S3 + bukti deteksi Blue Team (Squert, Sguil, Kibana, Wireshark)
- [x] Melengkapi Purple Team Log (`docs/purple-team-log.md`)
- [x] Menyusun Vulnerability Assessment Report — Fase 2
- [x] Menyusun & mengekspor Final Incident Report PDF (`docs/final/incident_report.pdf`) — Fase 3
- [x] Mengedit & mengunggah video demo gabungan Purple Team Loop (`S1–S3`) di `docs/final/Video Demo PBL Siber_Kelompok 4_B.mp4`
- [ ] Menyusun slide presentasi final Minggu ke-15
