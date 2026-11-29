# Purple Team Log — Kelompok 4

Log ini mencatat setiap siklus Purple Team Loop untuk tiap skenario serangan. Setiap skenario harus melewati lima tahap, dan bukti setiap tahap disimpan di `docs/redteam/evidence/` atau `docs/blueteam/evidence/`.

**Alur kerja:** Red menjalankan baseline lalu Blue mencatat, Blue melakukan mitigasi, dan Red mengulangi serangan yang sama untuk verifikasi. Blue tidak boleh melakukan mitigasi sebelum baseline terekam.

**Catatan urutan:** hardening sudah diterapkan sebelum fase serangan. Tahap 1 (baseline) harus dijalankan terhadap kondisi sebelum hardening, misalnya snapshot pra-hardening, agar bukti "before" bisa dibandingkan. Jika baseline dijalankan terhadap sistem yang sudah diperkuat, catat di kolom catatan tahap 1.

## S1 — Reconnaissance

| Tahap | Aktivitas | PIC | Waktu (UTC) | Hasil | Bukti | Catatan |
|---|---|---|---|---|---|---|
| 1. Serangan baseline | Nmap full TCP scan 192.168.4.5 | Zahra | [isi] | [isi jumlah port terbuka] | redteam/evidence/S1-1-... | |
| 2. Deteksi | Alert Suricata/Zeek di Security Onion | Radinal | [isi] | [terdeteksi / tidak] | blueteam/evidence/S1-2-... | [isi signature] |
| 3. Mitigasi | Firewall whitelist per port, rate limiting | Radinal | [isi] | [isi] | blueteam/evidence/S1-3-... | |
| 4. Serangan ulang | Nmap scan yang sama setelah mitigasi | Zahra | [isi] | [isi jumlah port terbuka] | redteam/evidence/S1-4-... | |
| 5. Verifikasi & evaluasi | Bandingkan hasil 1 dan 4, tentukan status kontrol | Keduanya | [isi] | [berhasil / sebagian / gagal] | [link] | [pelajaran] |

## S2 — Brute-force SSH

**Konteks khusus skenario ini:** Blue Team sempat mengira hardening SSH sudah selesai (`PasswordAuthentication no` di `/etc/ssh/sshd_config`), tetapi ternyata file `/etc/ssh/sshd_config.d/50-cloud-init.conf` masih berisi `PasswordAuthentication yes` (bawaan cloud-init). File ini dibaca lebih dulu oleh SSH dan menimpa setting di file utama, sehingga setting EFEKTIF di server tetap `yes` walau terlihat sudah `no`. Red Team memanfaatkan celah tersembunyi ini.

| Tahap | Aktivitas | PIC | Waktu (UTC) | Hasil | Bukti | Catatan |
|---|---|---|---|---|---|---|
| 1. Serangan baseline | Hydra SSH dengan wordlist kustom (`passwords.txt`, berisi 5 kandidat password) terhadap `smileadmin`, target `192.168.4.5:22`, dijalankan setelah Blue Team *mengira* sudah melakukan hardening | Mikhail | [isi tanggal/jam dari log] | **Berhasil** — Hydra tetap bisa mengirim percobaan password karena setting efektif masih `yes` (celah di `50-cloud-init.conf`), meski `sshd_config` utama sudah diubah ke `no`. [isi: kredensial ditemukan / jumlah percobaan / durasi] | redteam/evidence/S2-1-... | Ini BUKAN baseline pra-hardening biasa — serangan berhasil justru *setelah* upaya hardening dilakukan, karena ada file override yang terlewat. Catat ini secara eksplisit karena berbeda dari catatan urutan standar di atas. |
| 2. Deteksi | Cek NIDS Alert Summary (Security Onion/Kibana) dan `auth.log`. Cross-check setting EFEKTIF dengan `sudo sshd -T \| grep -i passwordauthentication` — di sinilah ditemukan hasilnya `yes`, bertentangan dengan dugaan awal bahwa sudah `no` | Radinal | [isi] | [isi: ada/tidak ada alert brute-force di NIDS]. Yang pasti ditemukan: `sshd -T` menunjukkan `yes`, mengungkap bahwa hardening yang dikira selesai ternyata belum efektif. | blueteam/evidence/S2-2-sshd-T-mismatch.png | [isi signature/rule jika ada alert NIDS] |
| 3. Mitigasi | Root cause: Blue Team hanya mengedit `sshd_config`, tidak memeriksa file override di `sshd_config.d/`. Perbaikan dilakukan dalam dua langkah: (a) edit `50-cloud-init.conf` juga jadi `no`, verifikasi dengan `sshd -T` sampai benar-benar `no` di kedua file; (b) pasang dan konfigurasi `fail2ban` (jail SSH) sebagai lapisan pertahanan kedua, agar jika human error serupa terulang, IP penyerang tetap otomatis diblokir setelah sekian kali percobaan gagal | Radinal | [isi] | Kedua file terkonfirmasi `no`; `fail2ban` terpasang dan jail `sshd` aktif (cek dengan `sudo fail2ban-client status sshd`) | blueteam/evidence/S2-3-cloud-init-fix.png, blueteam/evidence/S2-3-fail2ban-jail.png | Klasifikasi insiden: kategori Unauthorized Access Attempt — akar masalah human error pada urutan prioritas file konfigurasi SSH, bukan kelemahan teknis yang kompleks. |
| 4. Serangan ulang | Hydra dengan perintah yang SAMA (`hydra -l smileadmin -P /home/kali/passwords.txt ssh://192.168.4.5 -t 4 -V`) setelah kedua mitigasi diterapkan | Mikhail | [isi] | Gagal total sejak tahap negosiasi, sebelum satu kredensial pun dicoba: `[ERROR] target ssh://192.168.4.5:22/ does not support password authentication (method reply 4).` | redteam/evidence/S2-4-hydra-error.png | |
| 5. Verifikasi & evaluasi | (a) Bandingkan hasil 1 (berhasil) vs 4 (gagal total). (b) Uji cadangan: di VM/klon terpisah dengan konfigurasi SSH yang sama, aktifkan sementara `PasswordAuthentication yes` untuk mensimulasikan human error terulang, jalankan Hydra, lalu buktikan `fail2ban` mem-banned IP Attacker setelah beberapa kali percobaan gagal | Keduanya | [isi] | **Berhasil** — celah utama (file cloud-init) tertutup dan terverifikasi lewat `sshd -T`. **Lapisan kedua (fail2ban) juga terbukti aktif**: pada uji cadangan, IP Attacker ter-banned otomatis, dikonfirmasi lewat `fail2ban-client status sshd`. Ditemukan juga **gap deteksi**: tidak ada alert NIDS untuk percobaan yang gagal di negosiasi (bukan pola berulang yang memicu rule threshold); dicek dengan `sudo /var/ossec/bin/agent_control -l` dan hanya ada satu agent terdaftar (`SecOnion` sendiri) — **Target Node belum terpasang sebagai agent OSSEC/Wazuh**. | [link] | **Pelajaran:** satu baris config yang terlewat bisa membatalkan seluruh hardening SSH — perlu SOP untuk selalu verifikasi setting EFEKTIF dengan `sshd -T`, bukan hanya membaca file config secara manual. `fail2ban` terbukti berguna sebagai pertahanan berlapis (defense in depth) ketika kontrol utama gagal karena human error. Rekomendasi: pasang agent OSSEC/Wazuh di Target Node untuk menutup gap visibility HIDS. |

## S3 — Validasi API Key dan Rate Limiting

| Tahap | Aktivitas | PIC | Waktu (UTC) | Hasil | Bukti | Catatan |
|---|---|---|---|---|---|---|
| 1. Serangan baseline | cURL dengan key palsu, flood ringan ke `/api/v1/` | Zahra | [isi] | [isi kode HTTP] | redteam/evidence/S3-1-... | |
| 2. Deteksi | Log Nginx (status 401/403/429), Zeek `http.log` | Radinal | [isi] | [isi] | blueteam/evidence/S3-2-... | [isi] |
| 3. Mitigasi | Validasi X-API-KEY, tuning rate limit | Radinal | [isi] | [isi] | blueteam/evidence/S3-3-... | |
| 4. Serangan ulang | cURL dan flood yang sama | Zahra | [isi] | [isi] | redteam/evidence/S3-4-... | |
| 5. Verifikasi & evaluasi | Bandingkan hasil 1 dan 4 | Keduanya | [isi] | [isi] | [link] | [pelajaran] |

## Ringkasan CVE dan Temuan

| Skenario | Kerentanan / celah | CVE (jika ada) | Status setelah mitigasi |
|---|---|---|---|
| S1 | [isi] | — | [isi] |
| S2 | `PasswordAuthentication` tetap aktif via file override `50-cloud-init.conf` yang terlewat saat hardening awal; belum ada HIDS di Target Node | — | Celah override tertutup (verified) + lapisan tambahan `fail2ban` terpasang dan teruji; gap monitoring HIDS masih terbuka |
| S3 | Validasi X-API-KEY | — | [isi] |

**Terakhir diperbarui:** 29 November 2026
