**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**

***Program Studi D4 Teknik Informatika (RPL Lanjut Jenjang)***

*Mata Kuliah DevSecOps*

**LAPORAN PRAKTIKUM BAB 6**

**Centralized Logging dengan Fluent Bit dan PostgreSQL pada Aplikasi PMB**

| Nama           | :   | Muchamad Syikha Akmal                                                           |
|----------------|-----|---------------------------------------------------------------------------------|
| NRP            | :   | 3126640035                                                                      |
| Program Studi  | :   | D4 Teknik Informatika (RPL Lanjut Jenjang)                                      |
| Lingkungan Uji | :   | WSL2 Ubuntu pada Windows, Docker Engine 29.8.0, Fluent Bit 4.2.8, PostgreSQL 16 |
| Tanggal        | :   | 1 November 2026                                                                 |

## 1. Tujuan dan Ruang Lingkup
Praktikum ini membangun alur pencatatan log terpusat untuk aplikasi pendaftaran mahasiswa baru (PMB) yang terdiri atas enam service: app-db, log-db, fluent-bit, auth-service, registration-api, dan verification-worker. Log setiap service dikirim Docker ke Fluent Bit, lalu disimpan ke tabel logs.fluentbit di PostgreSQL khusus log. Pengujian mencakup tiga skenario (normal, insiden, pemulihan) dan satu uji ketahanan, yaitu perilaku pencatatan saat database log dimatikan. Seluruh data bersifat sintetis.

![](img/bab6/media/613abec0474c3a0d7e1500006bc16ce2da2cbf7d.png)

*Gambar 1. Alur logging aplikasi PMB: dari service, driver fluentd Docker, Fluent Bit, hingga tabel logs.fluentbit.*

## 2. Persiapan dan Verifikasi Paket
![](img/bab6/media/26c5218e966c289be487284a65b9726ce890d2a4.png)

*Gambar 2. Verifikasi checksum MANIFEST dan hasil validate.sh (tiga unit test lolos, validasi statis selesai).*

Paket dosen diekstrak ke ~/docker-lab/bab-6, lalu seluruh berkas dicocokkan dengan MANIFEST.sha256 sebelum dijalankan. Hasil validate.sh menandai konfigurasi Compose valid dan unit test lolos, termasuk penggantian request_id yang tidak sah. Pesan "Can't list 'tests'" tidak berbahaya: skrip mencari direktori tests di akar proyek, padahal letaknya di app/tests.

## 3. Masalah dan Diagnosis: Port Tidak Terpublikasi
![](img/bab6/media/7ceba1926c8433ea3d37351c53ce8f15360b4f71.png)

*Gambar 3. docker compose ps tanpa pemetaan port ke host, dan curl ke 127.0.0.1:8080 serta :2020 gagal.*

Setelah docker compose up dengan opsi build, seluruh service berstatus healthy, tetapi curl ke port 8080 dan 2020 ditolak. Kolom PORTS pada compose ps juga tidak memuat pemetaan ke host. Gejala ini bukan kesalahan perintah curl, melainkan indikasi bahwa port memang tidak terpasang.

![](img/bab6/media/c2892e4e83ca2b96baac804b944f2014a502eb7f.png)

*Gambar 4. HostConfig.PortBindings terisi, tetapi NetworkSettings.Ports bernilai null.*

Konfigurasi compose.yaml sudah menuliskan ports (127.0.0.1:8080 dan 127.0.0.1:2020/24224), sehingga PortBindings terisi. Namun NetworkSettings.Ports bernilai null, artinya Docker tidak memasang pemetaan itu. Penyebabnya, jaringan app-net dan logging-net dideklarasikan internal: true, dan container yang hanya terhubung ke jaringan internal tidak dapat mempublikasikan port ke host. Pengaturan daemon tidak terlibat karena daemon.json memang tidak ada.

Perbaikan memakai compose.override.yaml: menambahkan jaringan bridge edge-net khusus untuk fluent-bit dan registration-api. Berkas asli tidak diubah sehingga checksum tetap sah. Ini juga disengaja sebagai kompromi: kedua service menjadi memiliki jalur keluar, dan hal itu dicatat pada bagian risiko.

![](img/bab6/media/b46789260995f962b85397b91ce454eed608691e.png)

*Gambar 5. compose.override.yaml, validasi konfigurasi, compose ps dengan port terpetakan, dan healthz berstatus ok.*

## 4. Hasil Skenario Normal, Insiden, dan Pemulihan
Skenario normal menghasilkan pendaftaran berstatus VERIFIED dengan satu percobaan verifikasi. Skenario insiden mengaktifkan kegagalan layanan verifikasi, sehingga pendaftaran berakhir FAILED dengan kode VERIFY-TIMEOUT setelah tiga percobaan. Log keduanya ditelusuri dengan fungsi chrono() berdasarkan request_id.

![](img/bab6/media/f19bb9dbc9cb67af857f85fd34df28df71a7b2f5.png)

*Gambar 6. Kronologi request_id pada skenario normal (4 event) dan insiden (7 event).*

| **Aspek**     | **Normal** | **Insiden**            |
|---------------|------------|------------------------|
| Jumlah event  | 4          | 7                      |
| Severity      | INFO saja  | INFO, 3 WARN, 1 ERROR  |
| Rentang waktu | 3 detik    | 3 detik                |
| Status akhir  | VERIFIED   | FAILED, VERIFY-TIMEOUT |

Durasi kedua skenario sama-sama 3 detik, sehingga latensi tidak dapat dipakai sebagai pembeda. Perbedaan baru tampak dari jumlah event dan severity: verification_retry (WARN) pada percobaan 1 sampai 3, lalu dependency_timeout (ERROR). Pelajaran praktisnya, pemantauan yang hanya mengandalkan waktu respons akan melewatkan insiden semacam ini.

![](img/bab6/media/3ce5ccf96406cce6784181327c686a08f4999dbf.png)

*Gambar 7. Ringkasan WARN dan ERROR per service, compose ps saat insiden, dan tabel registrations.*

Saat insiden berlangsung, compose ps tetap menampilkan seluruh service Up dan healthy, padahal fungsi verifikasi gagal. Status container hanya membuktikan proses hidup, bukan bahwa proses bisnis berjalan. Setelah set-incident none, demo normal kembali VERIFIED, dan tabel registrations memuat tiga catatan berurutan: VERIFIED, FAILED, VERIFIED.

## 5. Uji Ketahanan: Database Log Dimatikan
### 5.1 Percobaan 1 (konfigurasi bawaan)
log-db dihentikan, demo-normal dijalankan, lalu log-db dihidupkan kembali. Log Fluent Bit mencatat galat DNS terhadap log-db disusul pesan "chunk cannot be retried", dan metrik menunjukkan dropped_records bernilai 82. Query per menit memperlihatkan celah pada menit 06:03 dan 06:04, sementara chrono untuk request yang dijalankan selama gangguan mengembalikan 0 baris.

![](img/bab6/media/86ff951dbf06feb7d7cdc586a07745aff55902e5.png)

*Gambar 8. Metrik dropped_records = 82, query per menit dengan celah, dan chrono kosong (0 baris) serta duplikat 0.*

Penyebabnya, Retry_Limit bawaan Fluent Bit bernilai 1, sehingga chunk dibuang setelah satu kali percobaan ulang meskipun buffer filesystem aktif. Buffer berhasil menampung data, tetapi kebijakan retry-lah yang menghapusnya. Ini temuan penting: mengaktifkan penyimpanan buffer saja tidak cukup untuk menjamin log tidak hilang.

### 5.2 Percobaan 2 (Retry_Limit no_limits)
Direktif Retry_Limit no_limits ditambahkan melalui berkas fluent-bit.retry.conf yang dipasang oleh compose.override.yaml, tanpa mengubah konfigurasi asli. Skenario gangguan diulang.

![](img/bab6/media/ccf359700a00c902e8eb54084ba217b3be7a0431.png)

*Gambar 9. Perubahan Retry_Limit, metrik dropped_records = 0 dan retried_records = 142, query per menit tanpa celah, duplikat 0.*

| **Aspek**               | **Percobaan 1**        | **Percobaan 2**                         |
|-------------------------|------------------------|-----------------------------------------|
| dropped_records         | 82                     | 0                                       |
| retried_records         | 87                     | 142                                     |
| Celah per menit         | 06:03 dan 06:04 hilang | Tidak ada (menit 06:21 memuat 45 event) |
| chrono request gangguan | 0 baris                | 3 dari 4 event                          |
| Record duplikat         | 0                      | 0                                       |

Lonjakan 45 event pada menit 06:21 menandakan backlog yang dikirim ulang setelah log-db pulih. Kolom time dipertahankan melewati buffer, sehingga event tercatat pada waktu kejadian aslinya, bukan waktu penyimpanan. Angka dropped_records 82 pada metrik dan celah pada database konsisten satu sama lain, tetapi tidak dibandingkan sebagai angka yang persis sama karena satuan hitungnya berbeda (record versus baris per menit).

## 6. Verifikasi Akhir dan Pembersihan
![](img/bab6/media/485643b8b14d16fc0dff1f288a743f9eaca0c3fc.png)

*Gambar 10. chrono percobaan 2 (3 baris) dan keluaran verify.sh serta collect-evidence.sh.*

verify.sh dan collect-evidence.sh dijalankan, dan berkas bukti tersimpan di direktori reports/ pada disk, sehingga tetap ada setelah docker compose down dengan opsi volumes membersihkan container, jaringan, dan volume data.

## 7. Jawaban Pertanyaan Analitis
- Apakah Up/healthy cukup? Tidak. Saat insiden seluruh service tetap healthy, padahal pendaftaran gagal (Gambar 7). Dibutuhkan pemantauan berbasis event bisnis.

- Waktu mana yang dipakai? Waktu kejadian, waktu diterima collector, dan waktu tersimpan di database berbeda. Kolom time dipertahankan melewati buffer sehingga backlog tetap berurutan sesuai kejadian.

- Mengapa nama dan email tidak dicatat? Prinsip minimisasi data: data pribadi yang sudah masuk ke log sulit ditarik kembali. Log memakai public_id dan request_id.

- Apakah request_id dari klien dipercaya? Tidak. Nilai klien dapat dipalsukan, sehingga yang tidak valid diganti, dan unit test test_invalid_request_id_is_replaced lolos.

- Jika buffer 256 MB penuh? Fluent Bit akan menahan atau membuang input sesuai kebijakan. Skenario ini tidak diuji, sehingga jawaban bersifat teoretis.

- Bagaimana mendeteksi duplikat? Dengan GROUP BY tag, time, data HAVING count(\*) \> 1. Hasilnya 0 pada kedua percobaan, tetapi ini bukan bukti exactly-once.

- Kapan PostgreSQL tidak cocok? Pada ingest tinggi dan retensi panjang. Alternatifnya Loki, OpenSearch, atau ClickHouse.

- Kontrol produksi? Secrets manager, TLS antarkomponen, Retry_Limit disertai alert pada dropped_records, retensi terjadwal, role read-only bagi analis, dead-letter queue untuk transaksi FAILED, dan reverse proxy sebagai jalur masuk.

## 8. Risiko dan Rekomendasi
- Kredensial database terbaca lewat docker inspect karena dilewatkan sebagai environment variable. Gunakan secrets.

- Komunikasi antarkomponen tanpa TLS. Aktifkan enkripsi bila keluar dari satu host.

- edge-net memberi akses keluar pada registration-api dan fluent-bit. Batasi dengan reverse proxy atau aturan firewall.

- Jangan memakai Retry_Limit bawaan untuk log yang penting, dan pasang alert pada dropped_records.

## 9. Keterbatasan Pengujian
- Uji ketahanan hanya dijalankan satu kali per percobaan, sehingga hasilnya belum dapat dianggap representatif.

- Pada percobaan 2, chrono hanya menampilkan 3 dari 4 event dan tidak dapat diverifikasi ulang karena volume sudah dihapus.

- Loop pemantauan pertama memakai placeholder REQ-xxx secara literal sehingga hasilnya tidak valid; hanya keluaran chrono di bawahnya yang dipakai sebagai bukti.

- Exactly-once, buffer penuh, log multiline, dan karakter khusus tidak diuji.

- Waktu pada log berzona UTC, sedangkan terminal berzona WIB (selisih 7 jam).

## 10. Kesimpulan
Pipeline Docker, Fluent Bit, dan PostgreSQL berhasil mencatat alur pendaftaran, dan insiden verifikasi dapat direkonstruksi lewat request_id. Tiga temuan utama praktikum ini: jaringan internal menghalangi publikasi port, status healthy tidak menjamin fungsi bisnis sehat, dan buffering tanpa kebijakan retry yang tepat tetap kehilangan log. Dengan Retry_Limit no_limits, kehilangan log tidak terulang pada pengujian ini, walaupun jaminan penuh masih memerlukan pengujian lebih lanjut.
