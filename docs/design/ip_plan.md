# IP Plan & Port Matrix — Kelompok 4 (Kelas B)

Dokumen acuan pengalamatan jaringan dan daftar layanan untuk laboratorium simulasi SOC Engagement backend **SMILE**.

## 1. Skema Alamat IP (`192.168.4.0/24`)

| Node | Hostname | IP Address | Sistem Operasi | Peran & Layanan |
|---|---|---|---|---|
| **IoT Monitoring Server (Target)** | `smile-backend` (`SRV-IOT-KEL04B`) | `192.168.4.5` (NIC `ens37`) | Ubuntu Server 22.04 LTS | Replika backend SMILE: Nginx (`80/443`), Flask REST API (`127.0.0.1:5000`), PostgreSQL (`127.0.0.1:5432`), OpenSSH (`22`), UFW |
| **Attacker Node** | `kali` (`ATK-KALI-KEL04B`) | `192.168.4.100` | Kali Linux | Platform Red Team (`nmap`, `hydra`, `curl`, browser uji API) |
| **Monitoring Node (Mgmt)** | `seconion` (`MON-SO-KEL04B`) | `192.168.4.200` | Security Onion | Dashboard SOC Blue Team (Sguil, Kibana/Logstash, syslog-ng receiver) |
| **Monitoring Node (Sniffer)** | `seconion` (SPAN) | *Promiscuous (No IP)* | Security Onion | Passive network tapping untuk IDS (Snort/Suricata) |

* **Segmen Jaringan:** `192.168.4.0/24` (VMware Host-Only / Internal Network, tanpa bridging ke jaringan kampus).
* **MAC Address Target (`192.168.4.5`):** `00:0C:29:4C:0D:91` (VMware).

---

## 2. Port Matrix Target Node (`192.168.4.5`)

| Port | Protokol | Layanan | Bind Address | Aturan UFW | Status dari Kali (`nmap`) | Keterangan |
|---|---|---|---|---|---|---|
| `21` | TCP | FTP | — | Default deny | `filtered` | Tidak digunakan |
| `22` | TCP | OpenSSH (`9.6p1`) | `0.0.0.0:22` | `ALLOW IN` dari `192.168.4.0/24` (`ens37`) | `open` | Key-based only (`PasswordAuthentication no`, `PermitRootLogin no`) |
| `23` | TCP | Telnet | — | Default deny | `filtered` | Tidak digunakan |
| `80` | TCP | HTTP (Nginx) | `0.0.0.0:80` | `ALLOW IN` dari `192.168.4.0/24` (`ens37`) | `open` | Redirect `301 Moved Permanently` ke HTTPS (`443`) |
| `443` | TCP | HTTPS (Nginx) | `0.0.0.0:443` | `ALLOW IN` dari `192.168.4.0/24` (`ens37`) | `open` | TLS + HSTS (`max-age=300`), `server_tokens off`, rate limit `/api/v1/` |
| `1883` | TCP | MQTT | — | `ALLOW IN` dari `192.168.4.0/24` (`ens37`) | `closed` | Port dicadangkan di UFW, namun tidak ada broker MQTT aktif (SMILE memakai HTTP REST) |
| `5000` | TCP | Flask REST API | `127.0.0.1:5000` | Default deny | `filtered` | Hanya dapat diakses lokal melalui reverse proxy Nginx |
| `5432` | TCP | PostgreSQL | `127.0.0.1:5432` | `DENY IN Anywhere` (IPv4 & IPv6) | `filtered` | Terisolasi total di localhost |
