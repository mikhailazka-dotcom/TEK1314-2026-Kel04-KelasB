# Checklist Hardening — Blue Team

**Target:** `smile-backend` / `SRV-IOT-KEL04B` — `192.168.4.5` (Ubuntu Server 22.04 LTS)  
**PIC:** Radinal Avram Utama (`J0404241161` — Blue Team)  
**Standar Minimum Panduan:** ≥ 8 kontrol tersebar di 3 kategori (A, B, C; minimal 2 per kategori) dengan bukti *before/after*.

Seluruh bukti tersimpan di folder [`evidence/`](evidence/) dan [`../phase-1-baseline/assets/`](../phase-1-baseline/assets/).

---

## Ringkasan Distribusi Kontrol
* **Kategori A (Access & Authentication):** 2 kontrol (A1, A2) — ✅ Selesai
* **Kategori B (Service & Attack Surface):** 3 kontrol (B1, B2, B3) — ✅ Selesai
* **Kategori C (Data & Application):** 3 kontrol (C1, C2, C3) — ✅ Selesai
* **Total:** **8 / 8 kontrol selesai** (memenuhi standar minimum Fase 1–2).

---

## A. Access & Authentication

| No | Kontrol | Kondisi Before | Kondisi After | Status | Bukti Before | Bukti After |
|---|---|---|---|---|---|---|
| **A1** | Nonaktifkan SSH password auth (`PasswordAuthentication no`), wajibkan public key | `passwordauthentication yes`, `pubkeyauthentication yes` | `passwordauthentication no`, `pubkeyauthentication yes` | ✅ Selesai | [SSH Auth Before](evidence/SSH%20Auth%20Before.jpeg) | [SSH Auth After](evidence/SSH%20Auth%20After.jpeg) · [Verifikasi sshd -T](../phase-1-baseline/assets/08-ssh-hardening.png) |
| **A2** | Nonaktifkan `PermitRootLogin` pada SSH | `permitrootlogin without-password` | `permitrootlogin no` (administrasi via `smileadmin` + `sudo`) | ✅ Selesai | [Root Login Before](evidence/Root%20Login%20Before.jpeg) | [Root Login After](evidence/Root%20Login%20After.jpeg) |

---

## B. Service & Attack Surface

| No | Kontrol | Kondisi Before | Kondisi After | Status | Bukti Before | Bukti After |
|---|---|---|---|---|---|---|
| **B1** | Firewall UFW whitelist (`default deny incoming`, allow `22, 80, 443, 1883` dari `192.168.4.0/24` via `ens37`) | Hanya rule port `22/tcp` pada UFW | UFW `active`, `default deny incoming`, whitelist `22, 80, 443, 1883` + `deny 5432/tcp` | ✅ Selesai | [Firewall Status Before](evidence/Firewall%20Status%20Before.jpeg) | [Firewall Status After](evidence/Firewall%20Status%20After.jpeg) · [UFW Verbose](../phase-1-baseline/assets/02-ufw-status.png) |
| **B2** | Sembunyikan versi server Nginx (`server_tokens off`) | Header `Server: nginx/1.24.0 (Ubuntu)` tampil | Header `Server: nginx` (nomor versi disembunyikan) | ✅ Selesai | [Sembunyikan Versi Nginx Before](evidence/Sembunyikan%20versi%20nginx%20Before.jpeg) | [Sembunyikan Versi Nginx After](evidence/Sembunyikan%20versi%20nginx%20After.jpeg) |
| **B3** | Rate limiting Nginx pada endpoint `/api/v1/` | Belum ada konfigurasi `limit_req_zone` / `api_limit` | `rate=5r/s`, `burst=10 nodelay`, `limit_req_status 429` aktif (terbukti mengembalikan HTTP `429`) | ✅ Selesai | [Nginx Rate Limiting Before](evidence/Nginx%20Rate%20Limiting%20Before.jpeg) | [Nginx Rate Limiting After](evidence/Nginx%20Rate%20Limiting%20After.jpeg) |

---

## C. Data & Application

| No | Kontrol | Kondisi Before | Kondisi After | Status | Bukti Before | Bukti After |
|---|---|---|---|---|---|---|
| **C1** | Isolasi total port database PostgreSQL (`5432`) & backend Flask (`5000`) | Belum ada rule `ufw deny 5432/tcp` eksplisit | `ufw deny 5432/tcp` (IPv4 & IPv6), PostgreSQL hanya listen di `127.0.0.1:5432`, Flask di `127.0.0.1:5000` | ✅ Selesai | [Isolasi Port DB Before](evidence/Isolasi%20Port%20DB%20Before.jpeg) | [Isolasi Port DB After](evidence/Isolasi%20Port%20DB%20After.jpeg) · [PostgreSQL Localhost](../phase-1-baseline/assets/07-postgresql-localhost.png) · [Flask Localhost](../phase-1-baseline/assets/06-flask-localhost.png) |
| **C2** | Amankan kredensial database pada file `.env` (`chmod 600`) | Permission `.env` = `644` (dapat dibaca user lain di sistem) | Permission `.env` = `600` (`-rw-------`, owner `smileadmin:smileadmin`) | ✅ Selesai | [File .env Before](evidence/Mengamankan%20kredensial%20database%20via%20file.env%20Before.jpeg) | [File .env After](evidence/Mengamankan%20kredensial%20database%20via%20file.env%20After.jpeg) |
| **C3** | Force redirect HTTP ke HTTPS (`301`) + header HSTS | HTTP port `80` melayani langsung `200 OK` tanpa enkripsi (terlihat pada [Sembunyikan Versi Nginx Before](evidence/Sembunyikan%20versi%20nginx%20Before.jpeg)) | HTTP `80` mengembalikan `301 Moved Permanently` ke HTTPS; HTTPS `443` aktif dengan `Strict-Transport-Security: max-age=300` | ✅ Selesai | [HTTP 200 Sebelum Redirect](evidence/Sembunyikan%20versi%20nginx%20Before.jpeg) | [Redirect HTTP→HTTPS & HSTS After](evidence/redirect%20http%20ke%20httpss%20After.jpeg) · [Bukti Web HTTPS](evidence/Bukti%20Web.jpeg) · [Verifikasi Eksternal](../phase-1-baseline/assets/09-https-verification.png) |

---

## Catatan Penguatan Tambahan (Fase 2) & Risiko Residual
* **Penguatan Tambahan S2 (Selesai):** Memperbaiki file *override* `/etc/ssh/sshd_config.d/50-cloud-init.conf` (`PasswordAuthentication no`, diverifikasi via `sshd -T`) serta memasang dan menguji **`fail2ban`** (jail `sshd`, terbukti *auto-ban* IP attacker pada uji cadangan).
1. **Gap HIDS (OSSEC/Wazuh):** Hasil `sudo /var/ossec/bin/agent_control -l` di Security Onion menunjukkan Target Node (`192.168.4.5`) belum terpasang agent OSSEC/Wazuh — disarankan dipasang untuk *File Integrity Monitoring* dan deteksi host-level.
2. **Rule UFW port `1883/tcp` masih dibuka** pada whitelist meskipun tidak ada layanan MQTT yang berjalan (`closed` pada Nmap). Disarankan menghapus rule `1883/tcp` jika tidak digunakan agar *attack surface* makin minimal.
3. **HSTS `max-age=300`** masih menggunakan durasi uji lab (5 menit) dengan sertifikat *self-signed*. Untuk produksi wajib menggunakan sertifikat CA tepercaya dan `max-age=31536000; includeSubDomains`.
4. **Whitelist SSH di UFW masih `/24`:** Port `22/tcp` saat ini diizinkan dari seluruh subnet `192.168.4.0/24`; disarankan mempersempit hanya ke IP admin (`ufw limit`) serta menambahkan *security headers* tambahan (`X-Content-Type-Options`, `X-Frame-Options`).
