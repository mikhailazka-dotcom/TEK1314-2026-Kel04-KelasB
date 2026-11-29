# Kebijakan Keamanan Repositori

## 1. Ruang Lingkup
Repositori ini menyimpan dokumentasi dan artefak akademik untuk proyek PBL mata kuliah **TEK1314 Keamanan Siber (Kelas B — Kelompok 4)**, D4 Teknologi Rekayasa Komputer, Sekolah Vokasi IPB University.

Seluruh pengujian dilakukan pada **lingkungan laboratorium virtual (replika backend SMILE)**, bukan pada sistem produksi SMILE atau infrastruktur mitra (GravFarm Indonesia).

## 2. Batas Pengujian
- **Target tunggal:** `192.168.4.5` (`smile-backend` / `SRV-IOT-KEL04B`) pada segmen internal `192.168.4.0/24`.
- **Sumber pengujian:** `192.168.4.100` (Kali Linux).
- **Monitoring:** `192.168.4.200` (Security Onion).
- Seluruh data uji bersifat **dummy/sintetis**.
- Aturan lengkap lihat [`docs/security/rules-of-engagement.md`](docs/security/rules-of-engagement.md).

## 3. Aset yang Dilarang Di-commit
- File `.env` berisi kredensial asli, API key produksi, atau password database.
- Private key SSH (`id_rsa`, `id_ed25519`, `*.pem`, `*.key`).
- Data operasional nyata milik mitra atau data pribadi.
- File biner besar (`*.pcap`, `*.mp4`, image VM) — simpan terpisah dan cantumkan tautannya di dokumentasi.

## 4. Penanganan Bila Terjadi Kebocoran
1. **Rotasi** kredensial/API key yang bocor segera.
2. Hapus dari Git index (`git rm --cached <file>`) dan bersihkan riwayat commit bila diperlukan setelah koordinasi kelompok.
3. Audit log akses (`auth.log`, Nginx log, PostgreSQL log) dan catat insiden pada dokumentasi.
