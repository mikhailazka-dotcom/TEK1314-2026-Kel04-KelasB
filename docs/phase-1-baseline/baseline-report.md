# BASELINE REPORT — FASE 1 (HARDENING REVIEW)

**Mata Kuliah:** TEK1314 Keamanan Siber — Kelas B  
**Kelompok:** 4  
**Skenario:** *Simulated SOC Engagement* — Pengamanan Backend Sistem Monitoring Tanah Berbasis IoT (**SMILE**)  
**Periode:** Minggu 5–7 (diverifikasi ulang 25 Oktober – 29 November 2026)

## Anggota Kelompok

| Nama | NIM | Peran |
|---|---|---|
| Azaria Nur Febriasari | `J0404241041` | Lead Analyst |
| Radinal Avram Utama | `J0404241161` | Blue Team |
| Zahra Fadhail Amalia | `J0404241046` | Red Team |
| Mikhail Rafi Azka | `J0404241168` | Red Team |

---

## 1. Identitas Infrastruktur

| Node | Hostname | IP Address | Sistem Operasi |
|---|---|---|---|
| IoT Monitoring Server (Target) | `smile-backend` (`SRV-IOT-KEL04B`) | `192.168.4.5` | Ubuntu Server 22.04 LTS |
| Attacker Node | `kali` (`ATK-KALI-KEL04B`) | `192.168.4.100` | Kali Linux |
| Monitoring Node | `seconion` (`MON-SO-KEL04B`) | `192.168.4.200` (+ SPAN promiscuous) | Security Onion |

**Network Segment:** `192.168.4.0/24` (Internal / Host-Only Network)

---

## 2. Network Hardening

* **Firewall yang digunakan:** UFW (*Uncomplicated Firewall*).
* **Kebijakan & Rule yang diterapkan:**
  * Status: `active`, Logging: `on (low)`.
  * Default policy: `deny (incoming)`, `allow (outgoing)`, `disabled (routed)`.
  * Whitelist `ALLOW IN` dari `192.168.4.0/24` melalui interface `ens37` ke `192.168.4.5` untuk port TCP `22` (SSH), `80` (HTTP), `443` (HTTPS), dan `1883` (MQTT).
  * Aturan eksplisit `DENY IN` untuk port `5432/tcp` (PostgreSQL) dari `Anywhere` (IPv4 & IPv6).

```bash
sudo ufw status verbose
```

![UFW Firewall Configuration](assets/02-ufw-status.png)

---

## 3. System & Application Hardening

### 3.1 Pengaturan User & SSH
* Akun administrator menggunakan user non-root `smileadmin` dengan hak `sudo`.
* `PermitRootLogin` diubah dari `without-password` menjadi `no`.
* `PasswordAuthentication` diubah dari `yes` menjadi `no`; hanya `PubkeyAuthentication yes` yang aktif.

![SSH Hardening](assets/08-ssh-hardening.png)

### 3.2 Isolasi Layanan Backend & Database
* **Flask REST API:** berjalan di `127.0.0.1:5000` (`python`, tidak terekspos langsung ke jaringan; hanya dapat diakses melalui Nginx reverse proxy).
* **PostgreSQL:** berjalan di `127.0.0.1:5432` (`postgres`, terisolasi ke localhost dan diblokir UFW dari jaringan luar).
* **File `.env`:** kredensial aplikasi disimpan di `~/cyber-pbl/db-credentials-lab/.env` dengan permission `600` (`-rw-------`, owner `smileadmin`).

![Flask Localhost](assets/06-flask-localhost.png)

![PostgreSQL Localhost](assets/07-postgresql-localhost.png)

### 3.3 Hardening Web Server (Nginx)
* Versi server (`nginx/1.24.0 (Ubuntu)`) disembunyikan dengan `server_tokens off` → header respons hanya menampilkan `Server: nginx`.
* Redirect HTTP (`80`) → HTTPS (`443`) menggunakan kode `301 Moved Permanently`.
* Header `Strict-Transport-Security: max-age=300` aktif pada HTTPS.
* Rate limiting pada `/api/v1/` dikonfigurasi dengan `limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;` dan `burst=10 nodelay` (`limit_req_status 429`).

![HTTPS & HSTS Verification](assets/09-https-verification.png)

Detail lengkap 8 kontrol hardening beserta bukti *before/after* tersedia di [`../blueteam/hardening_checklist.md`](../blueteam/hardening_checklist.md).

---

## 4. Verifikasi Port & Layanan (`nmap` dari Attacker Node)

Pemindaian dilakukan dari Kali Linux (`192.168.4.100`) menuju `192.168.4.5`:

| Port | Protokol | Layanan | Status | Keterangan |
|---|---|---|---|---|
| `21` | TCP | FTP | `filtered` | Diblokir UFW (default deny) |
| `22` | TCP | SSH (`OpenSSH 9.6p1`) | `open` | Administrasi server (key-based only) |
| `23` | TCP | Telnet | `filtered` | Diblokir UFW (default deny) |
| `80` | TCP | HTTP (`nginx`) | `open` | Redirect `301` ke HTTPS |
| `443` | TCP | HTTPS (`ssl/http nginx`) | `open` | Layanan web & API terenkripsi + HSTS |
| `1883` | TCP | MQTT | `closed` | Port diizinkan UFW, namun tidak ada service aktif |
| `5000` | TCP | Flask API | `filtered` | Bind hanya di `127.0.0.1:5000` & diblokir UFW |
| `5432` | TCP | PostgreSQL | `filtered` | Bind hanya di `127.0.0.1:5432` & `ufw deny 5432/tcp` |
| Lainnya (65.531 port TCP) | TCP | — | `filtered` | Diblokir kebijakan default deny UFW |
| Top 20 UDP | UDP | DNS, SNMP, TFTP, SSDP, dll. | `open\|filtered` | Tidak ada respons ICMP port unreachable karena UFW drop |

### Bukti Pemindaian TCP & UDP

![Nmap Full TCP Scan](assets/03-nmap-full-tcp.png)

![Nmap Filtered Ports 21, 23, 5000](assets/05-nmap-filtered-ports.png)

![Nmap UDP Top 20 Scan](assets/04-nmap-udp.png)

---

## 5. Bukti Logging & Monitoring (Security Onion)

* **Kriteria:** Security Onion (`192.168.4.200`) terinstal, aktif memantau trafik segmen `192.168.4.0/24` via antarmuka SPAN *promiscuous mode*, serta menerima log host Nginx melalui `syslog-ng` ke Kibana.
* **Verifikasi Monitoring:**
  * Aktivitas pemindaian jaringan dari `192.168.4.100` ke `192.168.4.5` terekam dan memicu alert pada **Sguil** (Event `5.1698`–`5.1702`, 29 Nov 2026).
  * Percobaan koneksi SSH berulang dari `192.168.4.100` memicu alert `ET SCAN LibSSH Based Frequent SSH Connections Likely BruteForce Attack` (`5.1654`).
  * Log Nginx access & error dari `192.168.4.5` berhasil diindeks dan dapat dicari melalui **Kibana Discover**.

![Sguil Alert Detection](../blueteam/evidence/s1-recon-detection/s1-sguil-scan-alert.png)

> **Catatan Transparansi:** Bukti screenshot khusus pengujian `ping` (ICMP) Minggu ke-5 belum tersimpan sebagai file terpisah di folder `assets/`. Sebagai gantinya, visibilitas penuh sensor Security Onion (Sguil + Kibana) dibuktikan langsung melalui tangkapan alert Nmap, SSH Brute-Force, dan Nginx API logs di [`../blueteam/evidence/`](../blueteam/evidence/).

---

## 6. Ringkasan Kesiapan Milestone 1

| Kriteria Penilaian | Status |
|---|---|
| Kelengkapan Repo (struktur folder & README) | ✅ Selesai |
| Kesiapan Infrastruktur (3 VM running, IP & hostname sesuai) | ✅ Selesai |
| 8 Kontrol Hardening (Kategori A/B/C + bukti before/after) | ✅ Selesai |
| Firewall UFW aktif & layanan internal terisolasi | ✅ Selesai |
| Security Onion merekam traffic & log host | ✅ Selesai |

---

## 7. Kesimpulan
Fase 1 telah menghasilkan lingkungan replika backend SMILE yang terukur dan ter-hardening pada segmen `192.168.4.0/24`. Seluruh layanan internal kritis (`Flask :5000` dan `PostgreSQL :5432`) terisolasi di `localhost`, autentikasi SSH hanya menerima *public key* untuk user non-root, Nginx menyembunyikan versi sekaligus menerapkan HTTPS/HSTS dan *rate limiting*, serta Security Onion aktif memantau jaringan dan log aplikasi sebagai fondasi Fase 2 dan Fase 3.
