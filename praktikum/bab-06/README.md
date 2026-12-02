**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**

Departemen Teknik Informatika dan Komputer

*Program Studi D4 Teknik Informatika (RPL Lanjut Jenjang)*

**LAPORAN PRAKTIKUM**

**BAB 6**

*Centralized Logging dengan Fluent Bit dan PostgreSQL (Stack Cheatsheet)*

|                       |     |                                                                                                                          |
|-----------------------|-----|--------------------------------------------------------------------------------------------------------------------------|
| **Nama**              | :   | Muchamad Syikha Akmal                                                                                                    |
| **NRP**               | :   | 3126640035                                                                                                               |
| **Program Studi**     | :   | D4 Teknik Informatika (RPL Lanjut Jenjang)                                                                               |
| **Mata Kuliah**       | :   | DevSecOps                                                                                                                |
| **Lingkungan Uji**    | :   | WSL 2 Ubuntu pada Windows, Docker Engine 29.8.0, Docker Compose 5.5.1, Fluent Bit 4.2.8, postgres:16-alpine, alpine:3.20 |
| **Tanggal Praktikum** | :   | 1 Desember 2026 (pukul 18.26 sampai 18.28 UTC)                                                                           |

## 1. Tujuan dan Ruang Lingkup
Praktikum ini membangun centralized logging sesuai cheatsheet Bab 6 (bab-06-cs.md). Tiga container generator mencetak log JSON ke stdout. Docker Engine menangkapnya melalui logging driver fluentd dan meneruskannya ke Fluent Bit dengan protokol Forward di 127.0.0.1:24224. Fluent Bit menyangga record di buffer filesystem, lalu menulisnya ke tabel logs.fluentbit di PostgreSQL memakai akun ingest fluentbit_user yang berhak minimum.

Laporan ini melengkapi laporan Bab 6 sebelumnya yang memakai paket aplikasi PMB. Bedanya, sumber log di sini adalah generator buatan dengan jumlah event yang pasti, sehingga kelengkapan data dapat dihitung, dan akun database dibuat oleh skrip init dengan hak yang dapat diperiksa.

- generator-auth: 20 baris INFO login_test dengan field sequence 1 sampai 20.

- generator-api: 20 baris WARN latency_test dengan field duration_ms 10 sampai 200.

- generator-worker: 20 baris ERROR retry_test dengan field attempt 1 sampai 20.

Satu kali run menghasilkan tepat 60 event. Generator bukan aplikasi sungguhan; tugasnya hanya menyediakan log dengan pola yang diketahui.

## 2. Persiapan
Seluruh pekerjaan dilakukan di ~/docker-lab/bab-6, bersebelahan dengan folder paket PMB. Stack PMB dimatikan terlebih dahulu karena memakai port 24224 dan 2020 yang sama.

### 2.1 Direktori dan berkas lingkungan

Struktur direktori berisi init, fluent-bit, queries, dan scripts sesuai cheatsheet. Di folder yang sama juga terdapat arsip paket PMB, folder pmb-devsecops-lab, dan satu berkas bernama Muchamad bertanggal 1 November yang tidak berhubungan dengan lab ini; berkas tersebut sebaiknya dipindahkan agar folder lab tetap bersih.

![](img/c48ccb3995b686a4a5f3bc69b2eccbf84d75b7a1.png)

*Gambar 1. Isi direktori bab-6: compose.yaml dan folder init, fluent-bit, queries, serta scripts.*

Berkas .env memuat nama database, akun admin, dan akun ingest beserta kata sandinya. Seluruh nilai bersifat sintetis untuk lab. Izinnya dibatasi 600 dan berkas ini dikecualikan dari Git.

![](img/c68cef55487d42e99117a6898acc2d39031b1525.png)

*Gambar 2. Isi .env: labdb, labadmin, dan fluentbit_user dengan kata sandi sintetis.*

![](img/09ed0fd0d8df46d08b523d200baeaed55144d238.png)

*Gambar 3. .env diberi izin 600; .gitignore mengecualikan .env, berkas log, dan reports/.*

### 2.2 Berkas konfigurasi dan skrip

compose.yaml mendefinisikan postgres-db dengan healthcheck pg_isready dan skrip init, serta fluent-bit yang baru dijalankan setelah PostgreSQL sehat (depends_on dengan service_healthy), dengan port hanya di 127.0.0.1 dan no-new-privileges.

![](img/a2b5253f50f2b3759f900bbc5cccb52bc74ae37a.png)

*Gambar 4. compose.yaml: postgres-db, fluent-bit, dan awal definisi generator.*

Skrip init membuat akun fluentbit_user bila belum ada, schema logs, tabel logs.fluentbit dengan kolom tag, time, dan data bertipe JSONB, tiga indeks (waktu, tag, dan GIN pada data), serta view logs.recent_logs. Skrip ini hanya berjalan sekali, saat volume database masih kosong.

![](img/59e2c9a3a5674da2927af1d4a490abfd791c3743.png)

*Gambar 5. init/01-init-logging.sh: akun ingest, schema logs, tabel, indeks, dan view.*

Konfigurasi Fluent Bit memakai buffer filesystem di /var/log/flb-storage dengan checksum, input forward di port 24224, output pgsql ke postgres-db dengan batas buffer 256M, dan output kedua ke stdout dalam format json_lines.

![](img/24fece5ee2b1c1b4d9f051fdf14dd85114ac8d1b.png)

*Gambar 6. fluent-bit.conf: SERVICE, INPUT forward, OUTPUT pgsql, dan OUTPUT stdout.*

![](img/ce5da8336823035a5da34c26d5706a316cefc0a6.png)

*Gambar 7. queries/analysis.sql: jumlah dan rentang event, distribusi per tag, metadata, pencarian severity, dan laju per menit.*

![](img/417d3997a7dcb4cb28a26ed04123b6dfc04081b0.png)

*Gambar 8. generate-logs.sh: menyalakan PostgreSQL dan Fluent Bit, menunggu endpoint health, lalu membuat ulang ketiga generator.*

![](img/bd70ad9866daacfa4104b48d000983f997619227.png)

*Gambar 9. test-buffering.sh: menghitung baris, menghentikan PostgreSQL, menjalankan generator, lalu menyalakan PostgreSQL kembali.*

### 2.3 Validasi sebelum dijalankan

Ketiga skrip diperiksa dengan bash -n dan compose.yaml dengan docker compose config. Semuanya selesai tanpa keluaran. Sebagai pemeriksaan tambahan di luar cheatsheet, konfigurasi Fluent Bit diuji dengan opsi dry-run di container sementara, dan hasilnya configuration test is successful.

![](img/de921f62dff2122966e43aa1d24023f80d8a761b.png)

*Gambar 10. Izin eksekusi dan validasi statis skrip serta Compose: seluruhnya bersih.*

![](img/bcea1721ed6b0f12ca71a26fa57618095ff0dc3a.png)

*Gambar 11. Fluent Bit 4.2.8 dengan opsi dry-run: konfigurasi valid sebelum stack dinyalakan.*

## 3. Menjalankan Pipeline
PostgreSQL dan Fluent Bit dinyalakan lebih dulu. Log Fluent Bit menunjukkan buffer berjenis memory dan filesystem dengan checksum aktif, input forward mendengarkan di 0.0.0.0:24224, koneksi output pgsql ke host postgres-db database labdb berhasil, dan server HTTP aktif di port 2020. Pesan NOTICE relation fluentbit already exists, skipping wajar: plugin pgsql mencoba membuat tabel, tetapi tabel sudah dibuat skrip init.

![](img/db6b87e15da91b96d0a9be6afe5df68b33c2750e.png)

*Gambar 12. PostgreSQL healthy dan Fluent Bit berjalan; koneksi ke labdb berhasil.*

generate-logs.sh lalu menjalankan ketiga generator. Setelah sekitar 25 detik, ketiganya berstatus Exited (0), artinya proses selesai normal setelah mencetak 20 baris. PostgreSQL tetap healthy dan Fluent Bit tetap berjalan. Generator berada di jaringan bawaan bab-6_default karena tidak perlu menjangkau PostgreSQL; log mereka dikirim oleh Docker Engine di host, bukan oleh container.

![](img/f01c8dc1cf4c06de4522751adee592302b4a7db3.png)

*Gambar 13. Ketiga generator Exited (0); PostgreSQL dan Fluent Bit tetap berjalan.*

## 4. Verifikasi
### 4.1 Kesehatan dan metrik collector

Endpoint health mengembalikan informasi versi, yang menandakan proses Fluent Bit hidup. Bukti aliran data ada di endpoint metrics: input forward menerima 60 record (14.233 byte), output pgsql memproses 60 record tanpa errors, retries, maupun dropped_records, dan output stdout juga memproses 60 record. Penghitung input dan output yang sama besar membuktikan seluruh record yang diterima sudah terkirim.

![](img/848556eae3c4a8817137bb961b5e5b412a7bd134.png)

*Gambar 14. Endpoint health dan metrics: input 60 record, output pgsql 60 record, errors dan dropped_records nol.*

### 4.2 Data di PostgreSQL

analysis.sql dijalankan melalui psql di container postgres-db. Hasilnya: 240 event dengan event pertama 17 November 2026 02.16 dan terakhir 1 Desember 2026 18.27, tiga tag docker.bab-6-generator-\* masing-masing 80 baris, metadata container_name dan source dari logging driver, serta pencarian severity ERROR yang hanya mengembalikan log generator-worker. Selisih antara 240 di database dan 60 di metrics dibahas pada bagian 6.

![](img/feb0c1037420ad3bd1919e20b9bc9d6736fb50ec.png)

*Gambar 15. Hasil analysis.sql: total dan rentang event, distribusi per tag, metadata terstruktur, dan pencarian severity ERROR.*

View logs.recent_logs menampilkan log terbaru dengan kolom yang sudah dirapikan. Isi field log masih berupa string JSON dari aplikasi, belum dipecah menjadi kolom tersendiri.

![](img/e6d87dc0d22680ab9ba612d4c096212c25ab89e3.png)

*Gambar 16. View logs.recent_logs: waktu, tag, container_name, source, dan potongan pesan.*

### 4.3 Hak akses akun ingest

Pemeriksaan schema logs dengan \dn+ pada sesi latihan sebelumnya menunjukkan labadmin sebagai pemilik, serta fluentbit_user dengan hak U (USAGE, dapat menjangkau objek di schema) dan C (CREATE, dapat membuat tabel bila belum ada) yang diberikan oleh labadmin. Di tingkat tabel, akun ini hanya diberi INSERT dan SELECT oleh skrip init, sehingga tidak dapat mengubah atau menghapus log yang sudah tersimpan.

![](img/1c62c38de23094f23b55ce4d8352a0b211103872.png)

*Gambar 17. Hak akses schema logs: fluentbit_user=UC/labadmin.*

## 5. Rekapitulasi Hasil Pengujian
| **Pengujian**                                          | **Status**       | **Bukti**                                  |
|--------------------------------------------------------|------------------|--------------------------------------------|
| Validasi statis skrip dan Compose                      | Terpenuhi        | Gambar 10                                  |
| Konfigurasi Fluent Bit valid (dry-run)                 | Terpenuhi        | Gambar 11                                  |
| PostgreSQL sehat dan output pgsql terhubung            | Terpenuhi        | Gambar 12                                  |
| Tiga generator selesai normal                          | Terpenuhi        | Gambar 13                                  |
| Kesehatan collector                                    | Terpenuhi        | Gambar 14                                  |
| Penghitung input sama dengan output, tanpa galat       | Terpenuhi        | Gambar 14                                  |
| Record tersimpan per tag dalam JSONB                   | Terpenuhi        | Gambar 15 dan 16                           |
| Hak minimum akun ingest pada schema                    | Terpenuhi        | Gambar 17                                  |
| Ketahanan saat PostgreSQL berhenti (test-buffering.sh) | Belum dijalankan | Skrip disiapkan (Gambar 9)                 |
| Redaction dan retensi                                  | Belum diuji      | Hanya contoh query retensi di analysis.sql |

## 6. Masalah yang Ditemui dan Diagnosisnya
### 6.1 Jumlah event di database tidak sama dengan jumlah satu run

Gejala: satu kali run seharusnya menghasilkan 60 event, dan endpoint metrics memang mencatat 60 record. Namun query pertama analysis.sql menghasilkan 240 event, dengan 80 baris per tag.

Diagnosis: kolom event_pertama bernilai 17 November 2026, padahal pengujian dilakukan 1 Desember 2026. Artinya tabel masih menyimpan data dari sesi latihan sebelumnya, karena stack pernah dimatikan dengan docker compose down tanpa opsi volumes, sehingga volume pg-data tetap ada. Sebaliknya, penghitung metrics Fluent Bit hanya berlaku sejak proses terakhir dimulai dan kembali ke nol setiap kali container dibuat ulang. Angka 240 adalah kelipatan tepat dari 60, yaitu empat run, sehingga tidak ada indikasi event hilang maupun ganda.

Perbaikan: tidak ada yang perlu diperbaiki, tetapi rekonsiliasi harus memakai rentang waktu, bukan jumlah total. Untuk menghitung satu run saja, query dibatasi dengan WHERE time di atas waktu run dimulai. Bila diinginkan data yang bersih, stack dimatikan dengan opsi volumes agar skrip init berjalan ulang. Pelajarannya: angka di database dan angka di metrics mengukur periode yang berbeda, sehingga keduanya hanya dapat dibandingkan bila periodenya disamakan.

## 7. Risiko Keamanan dan Operasional
- Kredensial di .env sempat ditampilkan ke layar dengan cat. Nilainya sintetis sehingga dampaknya kecil, tetapi tangkapan layar yang dibagikan ikut membuka kata sandi. Bukti keberadaan berkas cukup dengan ls -l.

- Variabel .env dimuat ke shell dengan set -a dan source. Variabel itu tetap hidup sampai terminal ditutup dan dapat memengaruhi perintah Compose di folder lain; memuatnya di dalam subshell lebih aman.

- Output stdout Fluent Bit menyalin setiap record ke log container fluent-bit. Data sensitif yang ikut tercatat akan berada di dua tempat, sehingga redaction harus berlaku untuk semua output.

- Retry_Limit tidak diatur, sehingga Fluent Bit memakai batas bawaan. Bila PostgreSQL mati cukup lama, chunk dapat dibuang setelah batas percobaan ulang habis. Pada uji Bab 6 versi PMB, masalah ini terbukti dan diatasi dengan Retry_Limit no_limits.

- Koneksi ke PostgreSQL tidak memakai TLS, dan koneksi lokal di dalam container tidak meminta kata sandi. Siapa pun yang dapat menjalankan docker compose exec dapat masuk sebagai akun mana pun, termasuk labadmin.

- Hak CREATE pada schema logs lebih luas dari kebutuhan ingest setelah tabel dibuat. Bila akun ingest bocor, penyerang dapat membaca log dan menyisipkan log palsu, meskipun tidak dapat menghapus log lama.

## 8. Rekomendasi untuk Lingkungan Mirip Produksi
- Cabut hak CREATE dari fluentbit_user setelah schema stabil, dan simpan kredensial di secret manager, bukan berkas .env.

- Atur Retry_Limit dan pantau dropped_records, retries_failed, serta ukuran buffer melalui endpoint metrics, misalnya di-scrape Prometheus seperti pada Bab 7.

- Pakai parser JSON di Fluent Bit agar severity dan field lain menjadi kunci tersendiri di JSONB, sehingga query tidak perlu mencari teks di dalam string.

- Hapus output stdout atau terapkan redaction sebelum semua output, dan aktifkan TLS pada koneksi database.

- Terapkan retensi terjadwal, sebaiknya dengan partisi per hari, dan pakai timestamptz agar zona waktu tidak ambigu.

## 9. Jawaban Soal Evaluasi Mandiri
- Risiko kehilangan log ketika Fluent Bit tidak tersedia? Driver Docker hanya punya buffer kecil di memori. Bila collector mati cukup lama, log yang tidak sempat terkirim dibuang, dan dengan fluentd-async aplikasi tetap berjalan tanpa tahu lognya hilang. Buffer filesystem Fluent Bit hanya melindungi record yang sudah diterima collector, bukan saat collector itu sendiri mati.

- Mengapa structured logging lebih mudah dianalisis? Setiap informasi punya nama field yang tetap, sehingga dapat disaring dan dihitung dengan query, misalnya mencari semua ERROR (Gambar 15). Plain text memerlukan pola teks yang rapuh dan mudah salah.

- Kapan PostgreSQL tidak lagi cocok sebagai log storage utama? Saat volume dan laju tulis sangat besar, retensi menimbulkan bloat dan beban vacuum, dibutuhkan pencarian teks bebas di banyak field, atau dibutuhkan skalabilitas horizontal. Alternatifnya Loki, OpenSearch, atau ClickHouse.

- Perbedaan log untuk observability dan forensik? Observability membutuhkan log yang cepat, terbaru, dan boleh dirangkum untuk mendiagnosis masalah. Forensik membutuhkan log yang lengkap, tidak dapat diubah, berjejak waktu jelas, tersimpan lebih lama, dan disertai chain of custody seperti checksum.

- Query jumlah log per menit dalam 10 menit terakhir: SELECT date_trunc('minute', time) AS menit, count(\*) FROM logs.fluentbit WHERE time \>= now() AT TIME ZONE 'UTC' - interval '10 minutes' GROUP BY menit ORDER BY menit DESC; Konversi AT TIME ZONE 'UTC' diperlukan karena kolom time tidak menyimpan zona waktu, sedangkan isinya berasal dari Fluent Bit dalam UTC.

## 10. Keterbatasan Pengujian
- test-buffering.sh belum dijalankan pada stack ini, sehingga ketahanan saat PostgreSQL berhenti belum dibuktikan untuk konfigurasi cheatsheet. Pengujian serupa sudah dilakukan pada Bab 6 versi PMB.

- Negative test hak akses (misalnya DELETE oleh fluentbit_user), redaction dengan nilai canary, retensi, dan ekspor evidence belum dijalankan.

- Tangkapan layar hak akses schema berasal dari sesi latihan sebelumnya pada stack yang sama, bukan dari sesi 1 Desember.

- Pengujian berjalan satu kali di WSL 2 dengan volume yang masih memuat data sesi sebelumnya.

## 11. Kesimpulan
Pipeline centralized logging versi cheatsheet berjalan sesuai rancangan. Log dari tiga generator ditangkap Docker Engine, diteruskan ke Fluent Bit, lalu tersimpan di PostgreSQL sebagai JSONB, dengan penghitung input dan output yang sama besar dan tanpa galat. Akun ingest hanya memiliki hak minimum. Satu-satunya ketidaksesuaian, yaitu 240 event dibandingkan 60, terjelaskan oleh data sesi sebelumnya yang tersimpan di volume. Kasus ini menunjukkan bahwa rekonsiliasi log harus selalu menyamakan periode waktu sebelum membandingkan angka. Uji ketahanan dan pengujian keamanan lanjutan masih perlu dilengkapi.
