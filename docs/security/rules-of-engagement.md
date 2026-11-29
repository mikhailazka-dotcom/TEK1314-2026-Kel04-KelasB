# Rules of Engagement (RoE)

**Mata Kuliah:** TEK1314 Keamanan Siber — Kelas B  
**Kelompok:** 4  
**Skenario:** *Simulated SOC Engagement* — Pengamanan Backend Sistem Monitoring Tanah Berbasis IoT (**SMILE**)

---

## 1. Prinsip Utama
Target pengujian adalah **mesin virtual replika** milik kelompok sendiri pada segmen jaringan internal terisolasi (`192.168.4.0/24`). **Dilarang keras** melakukan scanning, eksploitasi, atau pengujian keamanan apa pun terhadap sistem SMILE produksi, layanan Google Cloud/Supabase mitra (GravFarm Indonesia), jaringan kampus, maupun Wi-Fi publik.

## 2. Ruang Lingkup yang Diizinkan

| Parameter | Nilai |
|---|---|
| Segmen Jaringan Lab | `192.168.4.0/24` (Host-Only / Internal Network) |
| Target Node (Replika Backend) | `192.168.4.5` (`smile-backend` / Ubuntu Server 22.04 LTS) |
| Attacker Node (Red Team) | `192.168.4.100` (Kali Linux) |
| Monitoring Node (Blue Team) | `192.168.4.200` (Security Onion — Sguil & Kibana) |
| Data yang Digunakan | Data dummy/sintetis (bukan data operasional mitra) |

## 3. Aktivitas yang Diizinkan
1. **S1 — Reconnaissance:** Pemindaian port TCP/UDP dan enumerasi layanan/banner menggunakan `nmap` terhadap `192.168.4.5`.
2. **S2 — SSH Brute-Force Terkontrol:** Pengujian ketahanan autentikasi SSH (`22/tcp`) menggunakan `hydra` dengan wordlist kecil (`passwords.txt`, 5 kandidat) dan concurrency rendah (`-t 1`).
3. **S3 — API Security Testing:** Pengujian validasi header `X-API-KEY` menggunakan key palsu (`FAKE-API-KEY-12345`) serta uji *rate limiting* terkontrol (20 request berulang via `curl`) pada `https://192.168.4.5/api/v1/`.

## 4. Larangan Keras
- Menargetkan IP/domain selain `192.168.4.5`.
- Serangan destruktif (ransomware pada OS, penghapusan permanen, perusakan layanan di luar skala lab).
- DoS/DDoS skala besar yang melumpuhkan host atau jaringan bersama.
- Menggunakan kredensial asli, data pribadi, atau data mitra.
- Meninggalkan *backdoor* atau *persistence* yang tidak terdokumentasi.

## 5. Stop Conditions & Keselamatan Lab
Pengujian dihentikan segera apabila:
1. Target tidak merespons atau mengalami gangguan resource berat (CPU/RAM host penuh).
2. Sensor Security Onion mengalami *packet drop* atau gagal merekam log.
3. Terdapat indikasi trafik keluar ke luar segmen `192.168.4.0/24`.
4. Lead Analyst atau Blue Team meminta jeda untuk investigasi/pemulihan snapshot.

## 6. Pembagian Tanggung Jawab

| Peran | Anggota | Tanggung Jawab |
|---|---|---|
| **Lead Analyst** | Azaria Nur Febriasari (`J0404241041`) | Koordinasi jadwal, kepatuhan RoE, verifikasi dokumentasi & GitHub |
| **Blue Team** | Radinal Avram Utama (`J0404241161`) | Hardening server, monitoring Security Onion (Sguil/Kibana), respons & mitigasi |
| **Red Team** | Zahra Fadhail Amalia (`J0404241046`), Mikhail Rafi Azka (`J0404241168`) | Perancangan & eksekusi skenario terkontrol, pengumpulan bukti, *detection handoff* |
