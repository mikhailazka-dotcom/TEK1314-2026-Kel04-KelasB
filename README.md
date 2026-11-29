# TEK1314-2026-Kel04-KelasB

**Project Based Learning (PBL) — Mata Kuliah TEK1314 Keamanan Siber (Kelas B — Kelompok 4)**  
Program Studi D4 Teknologi Rekayasa Komputer · Sekolah Vokasi IPB University · 2026

**Skenario Proyek:** *Simulated SOC Engagement — Pengamanan Infrastruktur Backend Sistem Monitoring Tanah Berbasis IoT (**SMILE**)*

---

## Tim Kelompok 4

| Nama | NIM | Peran |
|---|---|---|
| **Azaria Nur Febriasari** | `J0404241041` | Lead Analyst |
| **Radinal Avram Utama** | `J0404241161` | Blue Team (Defender & Monitoring) |
| **Zahra Fadhail Amalia** | `J0404241046` | Red Team (Offensive & Testing) |
| **Mikhail Rafi Azka** | `J0404241168` | Red Team (Offensive & Testing) |

---

## 1. Ringkasan Proyek

**SMILE (*Smart Soil Monitoring System*)** adalah sistem monitoring kondisi tanah dan otomasi irigasi/fertigasi berbasis IoT untuk budidaya kopi presisi. Pada sistem aslinya, node sensor ESP32-S3 mengirimkan pembacaan kelembapan, suhu, EC/pH, dan curah hujan melalui HTTP REST API ke backend cloud (Google Cloud + Supabase/PostgreSQL) dan ditampilkan melalui aplikasi mobile Flutter.

Dalam proyek PBL ini, kelompok berperan sebagai **tim SOC (Security Operations Center)** yang mengamankan **replika infrastruktur backend SMILE** di lingkungan laboratorium virtual terisolasi (seluruh data bersifat *dummy/sintetis*; tidak menyentuh sistem produksi mitra).

> **Rules of Engagement (RoE):** Seluruh scanning dan pengujian hanya dilakukan dari Attacker Node (`192.168.4.100`) ke Target Node replika (`192.168.4.5`) pada segmen internal `192.168.4.0/24`. Lihat [`docs/security/rules-of-engagement.md`](docs/security/rules-of-engagement.md).

---

## 2. Arsitektur & Topologi Lab

![Topologi Jaringan Lab SMILE](docs/design/topology.png)

| Node | Hostname | IP Address | Sistem Operasi | Peran & Layanan Utama |
|---|---|---|---|---|
| **Target Node** | `smile-backend` (`SRV-IOT-KEL04B`) | `192.168.4.5` | Ubuntu Server 24.04 LTS | Replika backend SMILE: **Nginx** (`80/443`, HTTPS + HSTS + rate limit), **Flask REST API** (`127.0.0.1:5000`, `/api/v1/`), **PostgreSQL** (`127.0.0.1:5432`), **OpenSSH** (`22`), **UFW**, **Fail2ban**, **syslog-ng** |
| **Attacker Node** | `kali` (`ATK-KALI-KEL04B`) | `192.168.4.100` | Kali Linux | Platform Red Team: `nmap`, `hydra`, `Burp Suite`, `curl`, browser uji API |
| **Monitoring Node** | `seconion` (`MON-SO-KEL04B`) | `192.168.4.200` (+ SPAN promiscuous) | Security Onion | Platform Blue Team: **Squert & Sguil** (Snort/Suricata IDS alerts), **Kibana/Logstash** (syslog-ng log Nginx dari target), **Wireshark** (`eth2`) |

Detail skema IP & port: [`docs/design/ip_plan.md`](docs/design/ip_plan.md) · Pemetaan sistem asli vs replika: [`docs/presentation-minggu9/tech_stack_declaration.md`](docs/presentation-minggu9/tech_stack_declaration.md)

---

## 3. Ringkasan Hasil Pengamanan & Pengujian

### A. Hardening Fase 1 (8 Kontrol Wajib — Kategori A/B/C)

| Kode | Kategori | Kontrol Hardening | Status |
|---|---|---|---|
| **A1** | Access & Authentication | Nonaktifkan SSH password auth (`PasswordAuthentication no`), wajibkan public key | ✅ Selesai |
| **A2** | Access & Authentication | Nonaktifkan login root SSH (`PermitRootLogin no`), administrasi via `smileadmin` + `sudo` | ✅ Selesai |
| **B1** | Service & Attack Surface | Firewall UFW aktif (`default deny incoming`), whitelist `22, 80, 443, 1883` dari `192.168.4.0/24` (`ens37`) | ✅ Selesai |
| **B2** | Service & Attack Surface | Sembunyikan versi server Nginx (`server_tokens off` → `Server: nginx`) | ✅ Selesai |
| **B3** | Service & Attack Surface | Rate limiting Nginx pada `/api/v1/` (`rate=5r/s`, `burst=10 nodelay`, respons `429`) | ✅ Selesai |
| **C1** | Data & Application | Isolasi database PostgreSQL (`127.0.0.1:5432` + `ufw deny 5432/tcp`) & Flask API (`127.0.0.1:5000`) | ✅ Selesai |
| **C2** | Data & Application | Kredensial di file `.env` dengan izin `chmod 600` (`-rw-------`, owner `smileadmin`) | ✅ Selesai |
| **C3** | Data & Application | Force redirect HTTP→HTTPS (`301 Moved Permanently`) & header HSTS (`max-age=300`) | ✅ Selesai |

Checklist & bukti *before/after*: [`docs/blueteam/hardening_checklist.md`](docs/blueteam/hardening_checklist.md)

### B. Pengujian Red Team & Deteksi Blue Team (Fase 2–3)

| Skenario | Kategori | Tools | Hasil pada Target Ter-hardening | Deteksi Blue Team (Security Onion) |
|---|---|---|---|---|
| **S1 — Reconnaissance** | Reconnaissance | `nmap` (TCP full `-p-`, UDP top-20, NSE) | Awalnya `22 (OpenSSH 9.6p1), 80, 443` open & 65.531 port lain filtered; pasca penyisipan rule UFW `[1]` DENY SSH dari `192.168.4.100`, **port `22` berubah `filtered` tanpa banner** sementara web `80/443` tetap aktif | Alert **Squert & Kibana NIDS** (`ET SCAN Nmap Scripting Engine`, `Potential SSH Scan`), **Sguil** (`5.1698`–`5.1702`), & log Nginx NSE probe |
| **S2 — SSH Brute-Force** | Exploitation / Akses | `hydra` (`passwords.txt`) | Awalnya sempat lolos akibat *override* `50-cloud-init.conf`; pasca-mitigasi (`50-cloud-init.conf` + **`fail2ban`**) **gagal 100%** (`does not support password authentication`) & `fail2ban` teruji *auto-ban* | Alert **Sguil** (`5.1654`: `ET SCAN LibSSH Based Frequent SSH Connections Likely BruteForce Attack`) + **Fail2ban**; *gap*: agent OSSEC/Wazuh belum terpasang di target |
| **S3 — API Key Spoofing & Rate Limiting** | Web / API & Availability | **Burp Suite Repeater**, `curl` burst 20×, **Wireshark** | Key palsu (`API_KEY_ATTACKER` / `FAKE-API-KEY-12345`) → **`HTTP 401`** (`Server: nginx`, `HSTS`); burst 20× → lolos `burst=10` lalu **`HTTP 429`** & pulih otomatis; Wireshark buktikan enkripsi penuh **`TLSv1.3`** | Log Nginx `access.log` (`401`/`429`) & `error.log` (`limiting requests` zone `api_limit`, `excess: 10.350–10.830`) terpantau real-time di **Kibana** |

---

## 4. Struktur Repositori & Daftar Deliverable

```text
TEK1314-2026-Kel04-KelasB/
├── README.md                                              # Ringkasan & indeks proyek
├── LOGBOOK.md                                             # Log aktivitas proyek
├── SECURITY.md                                            # Kebijakan keamanan repositori
├── .gitignore                                             # Pengecualian .env, key, PCAP, video besar
└── docs/
    ├── design/
    │   ├── topology.png                                   # Diagram topologi jaringan lab
    │   └── ip_plan.md                                     # Skema IP & port matrix
    ├── security/
    │   └── rules-of-engagement.md                         # Aturan pengujian (RoE)
    ├── presentation-minggu9/
    │   ├── Presentasi Kelompok 4-Minggu 9.pdf             # Slide checkpoint Minggu 9
    │   └── tech_stack_declaration.md                      # Deklarasi tech stack asli vs replika
    ├── phase-1-baseline/
    │   ├── baseline-report.md                             # Deliverable 1: Security Baseline Report
    │   └── assets/                                        # Screenshot verifikasi baseline (02–09)
    ├── phase-2-va/
    │   └── vulnerability-assessment-report.md             # Deliverable 2: Vulnerability Assessment Report (VAR)
    ├── phase-3-incident/
    │   └── incident-response-report-nist.md               # Deliverable 3: Incident Response Report (Markdown)
    ├── final/
    │   ├── incident_report.pdf                            # Final Incident Report (PDF — Standar NIST SP 800-61r2)
    │   ├── video_demo_purple_team_loop_skenario_1.mp4     # Video Demo Skenario 1: Reconnaissance (Nmap)
    │   ├── video_demo_purple_team_loop_skenario_2.mp4     # Video Demo Skenario 2: SSH Brute-Force (Hydra)
    │   └── video_demo_purple_team_loop_skenario_3.mp4     # Video Demo Skenario 3: Validasi API Key & Rate Limiting
    ├── blueteam/
    │   ├── hardening_checklist.md                         # Checklist 8 kontrol hardening + link bukti
    │   └── evidence/                                      # Bukti before/after hardening & deteksi S1–S3
    ├── redteam/
    │   ├── attack_plan.md                                 # Rencana 3 skenario serangan Fase 2
    │   └── evidence/                                      # Bukti eksekusi serangan S1–S3
    ├── purple-team-log.md                                 # Log Purple Team Loop (5 tahap) S1–S3
    ├── Laptop Utama/                                      # Bukti instalasi VM laptop utama
    └── Laptop Backup/                                     # Bukti instalasi VM laptop cadangan
```

---

## 5. Tautan Cepat Deliverable Utama

1. **Fase 1 — Security Baseline Report:** [`docs/phase-1-baseline/baseline-report.md`](docs/phase-1-baseline/baseline-report.md)
2. **Fase 2 — Vulnerability Assessment Report (VAR):** [`docs/phase-2-va/vulnerability-assessment-report.md`](docs/phase-2-va/vulnerability-assessment-report.md)
3. **Fase 2 — Purple Team Loop Log:** [`docs/purple-team-log.md`](docs/purple-team-log.md)
4. **Fase 3 — Final Incident Report (PDF, NIST SP 800-61r2):** [`docs/final/incident_report.pdf`](docs/final/incident_report.pdf) *(versi Markdown: [`docs/phase-3-incident/incident-response-report-nist.md`](docs/phase-3-incident/incident-response-report-nist.md))*
5. **Video Demo Purple Team Loop (S1–S3):**
   * **Skenario 1 (Reconnaissance — Nmap):** [`docs/final/video_demo_purple_team_loop_skenario_1.mp4`](docs/final/video_demo_purple_team_loop_skenario_1.mp4)
   * **Skenario 2 (SSH Brute-Force — Hydra):** [`docs/final/video_demo_purple_team_loop_skenario_2.mp4`](docs/final/video_demo_purple_team_loop_skenario_2.mp4)
   * **Skenario 3 (Validasi API Key & Rate Limiting):** [`docs/final/video_demo_purple_team_loop_skenario_3.mp4`](docs/final/video_demo_purple_team_loop_skenario_3.mp4)
6. **Logbook Kelompok:** [`LOGBOOK.md`](LOGBOOK.md)
7. **Slide Presentasi Checkpoint Minggu 9:** [`docs/presentation-minggu9/Presentasi Kelompok 4-Minggu 9.pdf`](docs/presentation-minggu9/Presentasi%20Kelompok%204-Minggu%209.pdf)
