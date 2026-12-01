**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**

Departemen Teknik Informatika dan Komputer

*Program Studi D4 Teknik Informatika (RPL Lanjut Jenjang)*

**LAPORAN PRAKTIKUM**

**BAB 7**

*Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana*

|                       |     |                                                                                                                              |
|-----------------------|-----|------------------------------------------------------------------------------------------------------------------------------|
| **Nama**              | :   | Muchamad Syikha Akmal                                                                                                        |
| **NRP**               | :   | 3126640035                                                                                                                   |
| **Program Studi**     | :   | D4 Teknik Informatika (RPL Lanjut Jenjang)                                                                                   |
| **Mata Kuliah**       | :   | DevSecOps                                                                                                                    |
| **Lingkungan Uji**    | :   | WSL 2 Ubuntu pada Windows, Docker Engine 29.8.0, Prometheus v3.14.0, Grafana 13.1.4, Node Exporter v1.12.1, cAdvisor v0.60.5 |
| **Tanggal Praktikum** | :   | 15 November 2026                                                                                                             |

## 1. Tujuan dan Ruang Lingkup
Praktikum ini membangun sistem pemantauan resource berbasis metrik. Node Exporter mengekspos metrik host, cAdvisor mengekspos metrik container, Prometheus men-scrape keduanya setiap 15 detik lalu menyimpannya sebagai time series, dan Grafana menampilkan hasilnya. Berbeda dengan Bab 6 yang mencatat peristiwa (log), bab ini mencatat angka berkala. Metrik menjawab apa yang sedang terjadi, sedangkan log menjawab mengapa hal itu terjadi.

![](img/bab7/media/image1.png)

*Gambar 1. Arsitektur lab Bab 7. Prometheus yang mendatangi target (model pull), bukan target yang mengirim data.*

## 2. Persiapan dan Validasi Konfigurasi
Seluruh pekerjaan dilakukan di ~/docker-lab/bab-7. Berikut tahapan persiapan, masing-masing dengan buktinya.

### 2.1 Direktori dan berkas lingkungan
![](img/bab7/media/image2.png)

*Gambar 2. Struktur direktori dibuat dengan satu perintah mkdir -p (rules, tests, provisioning, dashboards, scripts, reports).*

![](img/bab7/media/image3.png)

*Gambar 3. .env.example disalin menjadi .env.*

![](img/bab7/media/image4.png)

*Gambar 4. Izin .env dibatasi 600.*

![](img/bab7/media/image5.png)

*Gambar 5. .gitignore menahan .env dan reports.*

### 2.2 Sepuluh berkas konfigurasi
Sepuluh berkas konfigurasi kemudian ditulis, berurutan sebagai berikut.

![](img/bab7/media/image6.png)

*Gambar 6. compose.yaml: lima layanan, jaringan, volume, profil load.*

![](img/bab7/media/image7.png)

*Gambar 7. prometheus.yml: tiga target scrape, interval 15 detik.*

![](img/bab7/media/image8.png)

*Gambar 8. recording-rules.yml: lima recording rule.*

![](img/bab7/media/image9.png)

*Gambar 9. alert-rules.yml: lima alert rule.*

![](img/bab7/media/image10.png)

*Gambar 10. rules.test.yml: unit test TargetDown.*

![](img/bab7/media/image11.png)

*Gambar 11. datasources.yml: data source Grafana.*

![](img/bab7/media/image12.png)

*Gambar 12. provider.yml: provisioning dashboard.*

![](img/bab7/media/image13.png)

*Gambar 13. Dashboard JSON yang diprovisi.*

![](img/bab7/media/image14.png)

*Gambar 14. verify-stack.sh: skrip verifikasi stack.*

![](img/bab7/media/image15.png)

*Gambar 15. connect-bab6.sh: skrip integrasi log Bab 6.*

### 2.3 Validasi statis
Validasi dijalankan sebelum stack menyala: bash -n pada kedua skrip, docker compose config, validasi JSON dashboard, promtool check config, dan promtool test rules. Seluruhnya bersih, dan promtool menemukan 2 berkas rule (5 recording rule, 5 alert rule). Unit test hanya membuktikan logika TargetDown secara deterministik, bukan bahwa target, jaringan, atau notifikasi berfungsi.

![](img/bab7/media/image16.png)

*Gambar 16. Validasi skrip, Compose, dan JSON.*

![](img/bab7/media/image17.png)

*Gambar 17. promtool check config dan rule.*

![](img/bab7/media/image18.png)

*Gambar 18. promtool test rules: SUCCESS.*

Stack Bab 6 dinyalakan kembali sebagai prasyarat integrasi log yang bersifat opsional. Satu penyesuaian pada compose.yaml dijelaskan pada bagian 8.1.

![](img/bab7/media/image19.png)

*Gambar 19. Stack Bab 6 berjalan kembali (12 resource), port 8080, 2020, dan 24224 terpetakan ke host.*

## 3. Hasil Pengamatan Metrik
Seluruh query dijalankan pada antarmuka Prometheus (127.0.0.1:9090) dengan rentang satu jam. Nilai dibaca dari grafik sehingga bersifat perkiraan visual.

![](img/bab7/media/image20.png)

*Gambar 20. Query up memuat tiga series: cadvisor:8080, node-exporter:9100, dan prometheus:9090, seluruhnya berakhir pada nilai 1.*

![](img/bab7/media/image21.png)

*Gambar 21. Utilisasi CPU host (atas) dan memori host (bawah) dari recording rule.*

![](img/bab7/media/image22.png)

*Gambar 22. Lima container teratas berdasarkan CPU (atas) dan memori working set (bawah).*

CPU host dimulai sekitar 90 persen lalu turun menjadi sekitar 15 persen dalam beberapa menit (penyebab nilai awal tidak diverifikasi), sedangkan memori host stabil antara 9 dan sekitar 11,7 persen.

CPU: cAdvisor konsisten sekitar 0,024 core, Grafana sempat melonjak hingga sekitar 0,058 core pada sekitar pukul 09:16 (login dan provisioning), Node Exporter hampir tidak terukur. Memori: Grafana terbesar (sekitar 190 sampai 277 MB), satu series lain sekitar 110 sampai 120 MB (diduga Prometheus), cAdvisor sekitar 35 sampai 50 MB, Node Exporter sekitar 8 MB.

## 4. Uji Beban dan Alert
![](img/bab7/media/image23.png)

*Gambar 23. load-generator dinyalakan dengan profil load, lalu dihentikan dan dihapus.*

![](img/bab7/media/image24.png)

*Gambar 24. CPU load-generator (atas) dan status alert ContainerHighCPU (bawah).*

Generator beban dibatasi cpus: 0.50. Query container:cpu_usage_cores:rate1m untuk load-generator naik dan menetap di 0,50 core, sesuai batas yang ditetapkan, sehingga pembatasan CPU di Compose terbukti berlaku. Karena ambang ContainerHighCPU adalah 0,30 core selama 1 menit, series ALERTS memperlihatkan status pending pada sekitar pukul 09:24 lalu firing sekitar satu menit kemudian. Tanpa Alertmanager, status itu hanya dapat diamati di Prometheus dan tidak dikirim sebagai notifikasi.

## 5. Uji Negatif TargetDown
Untuk membuktikan bahwa kegagalan target terdeteksi, container node-exporter dihentikan, lalu perubahan diamati lewat metrik up dan series ALERTS.

![](img/bab7/media/image25.png)

*Gambar 25. node-exporter dihentikan dengan docker compose stop.*

![](img/bab7/media/image26.png)

*Gambar 26. up{job="node-exporter"} turun dari 1 ke 0 sekitar pukul 09:39 (nilai 0 sebelum sekitar 09:14 terjadi karena stack belum berjalan).*

![](img/bab7/media/image27.png)

*Gambar 27. ALERTS TargetDown berstatus firing pada 09:40:26Z (severity warning, category availability, instance node-exporter:9100).*

![](img/bab7/media/image28.png)

*Gambar 28. node-exporter dijalankan kembali setelah pengamatan.*

Hasilnya sesuai rancangan: target yang mati langsung terlihat pada up bernilai 0, lalu alert TargetDown berpindah ke firing. Pemulihan setelah container dijalankan kembali belum diamati pada grafik, sehingga kembalinya up ke 1 dan hilangnya alert belum terbukti.

## 6. Integrasi Log Bab 6 di Grafana
Integrasi ini mempertemukan dua jalur yang sebelumnya terpisah: metrik dari Prometheus (Bab 7) dan log dari Fluent Bit yang tersimpan di PostgreSQL (Bab 6). Grafana membaca keduanya sebagai dua data source, sehingga waktu kejadian pada metrik dapat dicocokkan dengan isi log.

### 6.1 Penyesuaian skrip dan user baca saja
Skrip connect-bab6.sh semula ditulis untuk Bab 6 versi umum, sedangkan stack Bab 6 yang dipakai adalah paket PMB. Empat penyesuaian dilakukan: nama service postgres-db menjadi log-db, variabel POSTGRES_USER dan POSTGRES_DB menjadi LOG_DB_ADMIN_USER dan LOG_DB_NAME, schema public menjadi logs (lokasi tabel fluentbit), serta pembuatan role dibuat aman bila role sudah ada. Alias jaringan postgres-db dipertahankan karena nama itulah yang dipakai datasources.yml.

Grafana memakai user grafana_reader yang hanya berhak membaca schema logs, sesuai prinsip hak minimum. Pemeriksaan dengan user tersebut menampilkan tabel logs.fluentbit milik log_admin dan berhasil menghitung 2193 baris, sehingga hak baca terbukti, bukan sekadar hak melihat nama tabel.

![](img/bab7/media/image29.png)

*Gambar 29. Hak baca grafana_reader pada schema logs, search_path, serta verifikasi \dt dan count(\*) sebanyak 2193 baris.*

Skrip yang sudah disesuaikan kemudian dijalankan. Skrip menyambungkan container log-db ke jaringan bab7-monitoring-net dengan alias postgres-db, lalu memastikan role dan hak aksesnya.

![](img/bab7/media/image30.png)

*Gambar 30. Percobaan pertama berhenti karena POSTGRES_USER tidak terdefinisi; setelah skrip disunting, connect-bab6.sh berhasil hingga pesan OK.*

### 6.2 Query log di Grafana
Data source PostgreSQL Logs Bab 6 semula mengarah ke database labdb. Nilai itu diganti menjadi logdb melalui variabel POSTGRES_DB di .env, lalu container Grafana dibuat ulang agar nilai baru terbaca. Query pada Explore kemudian menampilkan log dari pmb-lab-auth-service-1 dan pmb-lab-registration-api-1, lengkap dengan tag, sumber, dan isi pesan.

![](img/bab7/media/image31.png)

*Gambar 31. Explore Grafana menampilkan log Bab 6 dari tabel logs.fluentbit.*

Waktu pada kolom time tampil pukul 17:32, sedangkan isi log mencatat 10:32. Selisih tujuh jam ini bukan galat: Grafana menampilkan waktu dalam zona lokal (WIB), sedangkan aplikasi mencatat dalam UTC. Perbedaan zona seperti ini perlu diingat saat mencocokkan waktu alert dengan log.

## 7. Rekapitulasi Hasil Pengujian
| **Pengujian**                               | **Status**         | **Bukti**                        |
|---------------------------------------------|--------------------|----------------------------------|
| Validasi Compose, JSON, promtool, unit test | Terpenuhi          | Gambar 16 sampai 18              |
| Tiga target terpantau                       | Terpenuhi          | Gambar 20                        |
| Metrik host dan container                   | Terpenuhi          | Gambar 21 dan 22                 |
| Uji beban dan alert pending lalu firing     | Terpenuhi          | Gambar 23 dan 24                 |
| Negative test TargetDown                    | Terpenuhi          | Gambar 26 dan 27                 |
| Pemulihan setelah target menyala kembali    | Belum teramati     | Hanya perintah start (Gambar 28) |
| User baca saja di PostgreSQL                | Terpenuhi          | Gambar 29                        |
| Integrasi log Bab 6 di Grafana              | Terpenuhi          | Gambar 30 dan 31                 |
| Dashboard Grafana terprovisi                | Belum diverifikasi | Belum dibuka                     |

## 8. Masalah yang Ditemui dan Diagnosisnya
### 8.1 Mount rslave ditolak pada WSL 2
Gejala: docker compose up -d membuat tiga container, tetapi node-exporter gagal dengan pesan path / is mounted on / but it is not a shared or slave mount. Diagnosis: compose.yaml memasang volume host sebagai /:/host:ro,rslave. Opsi rslave mensyaratkan mount sumber bertipe shared atau slave, sedangkan pada WSL 2 direktori akar bertipe private, sehingga daemon menolaknya. Perbaikan: opsi rslave dihapus sehingga volume menjadi /:/host:ro, lalu docker compose config dengan opsi quiet dijalankan untuk memastikan berkas valid dan up -d diulang. Dampak: Node Exporter hanya melihat mount host seperti saat container dimulai, dan hal itu tidak memengaruhi pengamatan CPU, memori, dan disk pada lab ini.

![](img/bab7/media/image32.png)

*Gambar 32. Galat rslave, penyuntingan compose.yaml, validasi config, dan up -d yang berhasil (4 container berjalan).*

### 8.2 Penarikan image gagal akibat digest tidak cocok
Gejala: docker compose pull berhenti pada image Grafana dengan pesan unexpected commit digest, berulang meski folder ingest containerd dibersihkan. Sebelumnya, ruang disk C: sempat habis (tersisa 4,72 GB) dan merusak disk virtual WSL, yang lalu dipulihkan (29,4 GB bebas). Diagnosis: pembersihan ingest tidak menyelesaikan masalah, sehingga dugaan bahwa folder itu penyebabnya tidak terbukti. Perbaikan yang berhasil adalah beralih dari image store containerd ke overlay2, lalu mengulang pull. Penyebab pasti belum dibuktikan; kerusakan akibat disk penuh hanya dugaan.

![](img/bab7/media/image33.png)

*Gambar 33. Penarikan gagal: digest commit tidak sesuai.*

![](img/bab7/media/image34.png)

*Gambar 34. Setelah beralih ke overlay2, pull 35/35 berhasil.*

### 8.3 Ketidakcocokan integrasi dengan Bab 6
Integrasi gagal beberapa kali sebelum berhasil, dan setiap kegagalan menunjuk penyebab yang berbeda. Pertama, skrip berhenti dengan pesan POSTGRES_USER: unbound variable karena set -u menghentikan skrip saat variabel tidak terdefinisi; nama variabel Bab 6 yang benar adalah LOG_DB_ADMIN_USER. Kedua, \dt dengan user Grafana tidak menemukan tabel karena tabel log berada di schema logs, bukan public. Ketiga, Grafana gagal dengan database "labdb" does not exist; pesan ini sekaligus membuktikan bahwa jaringan dan alias sudah benar, karena server PostgreSQL sudah menjawab.

Masalah keempat paling halus. Variabel kedua .env sempat diekspor ke shell dengan set -a, termasuk COMPOSE_PROJECT_NAME=pmb-lab milik Bab 6. Akibatnya docker compose di folder bab-7 menganggap dirinya project pmb-lab, membuat container dan volume kosong yang baru, lalu gagal karena port 9090 sudah terpakai. Variabel shell yang sama juga masih membawa POSTGRES_DB=labdb, sehingga perubahan .env tidak berpengaruh. Perbaikannya adalah menghapus container dan volume yang salah buat, membuka terminal baru, lalu menjalankan docker compose up -d grafana. Opsi remove-orphans sengaja tidak dipakai karena akan menghapus seluruh container Bab 6. Pelajarannya, variabel .env sebaiknya dimuat di dalam subshell agar tidak mencemari terminal.

## 9. Risiko Keamanan dan Operasional
- cAdvisor berjalan dengan privileged: true dan memasang seluruh sistem berkas host. Visibilitasnya luas, sehingga hanya cocok untuk laptop lab terisolasi.

- Kredensial Grafana dan database berupa nilai sintetis di berkas .env (izin 600, masuk .gitignore), dan harus diganti bila lingkungan dapat diakses pihak lain.

- Data source PostgreSQL memakai sslmode: disable, hanya layak untuk jaringan lab lokal. Risikonya dikurangi dengan user grafana_reader yang hanya dapat membaca.

- Menyambungkan log-db ke jaringan Bab 7 membuka jalur baru antara dua stack. Container lain di bab7-monitoring-net kini dapat menjangkau database log.

- Tanpa Alertmanager, alert tidak pernah sampai kepada manusia, dan nilai up = 1 hanya membuktikan scrape berhasil, bukan bahwa layanan berfungsi.

## 10. Rekomendasi untuk Lingkungan Mirip Produksi
- Tambahkan Alertmanager dengan penerima dan runbook, serta alert untuk sisa disk host.

- Kurangi privilege cAdvisor, kelola kredensial lewat secrets, aktifkan TLS pada koneksi database, dan pin image berdasarkan digest.

- Batasi akses Prometheus dan Grafana lewat reverse proxy dengan autentikasi, dan putuskan log-db dari jaringan Bab 7 setelah praktikum selesai.

## 11. Jawaban Soal Evaluasi Mandiri
- Mengapa Prometheus memakai model scrape? Karena Prometheus yang menentukan kapan dan seberapa sering mengambil data, serta langsung mengetahui target mati lewat metrik up (Gambar 26). Kekurangannya, pekerjaan singkat yang selesai sebelum di-scrape memerlukan mekanisme lain.

- Dampak scrape_interval terlalu kecil? Jumlah sampel, kebutuhan storage, trafik jaringan, dan beban CPU meningkat, sementara manfaatnya hanya resolusi yang lebih rapat.

- Mengapa rate diperlukan untuk counter? Nilai counter seperti node_cpu_seconds_total hanya bertambah, sehingga grafik mentahnya naik terus. rate mengubahnya menjadi laju per detik yang bermakna, dan tahan terhadap restart proses.

- Indikator awal memory pressure container? Memori working set mendekati batas, disusul kenaikan jumlah restart atau kejadian OOM. Hal ini tidak diuji pada lab ini, sehingga jawabannya bersifat teoretis.

- Menghubungkan alert metrik dengan log? Dengan nama container dan rentang waktu yang sama. Waktu alert dari Prometheus dipakai untuk menyaring log di data source PostgreSQL (Gambar 31), dengan memperhatikan perbedaan zona waktu UTC dan WIB. Korelasi itu belum membuktikan sebab-akibat.

## 12. Keterbatasan Pengujian
- verify-stack.sh, halaman Targets, endpoint /-/ready, dan dashboard terprovisi belum diperiksa. Keberadaan tiga target disimpulkan dari query up.

- Pemulihan target setelah node-exporter dijalankan kembali belum diamati, dan korelasi alert dengan log belum diuji pada satu kejadian yang sama.

- Setiap pengujian dijalankan satu kali, nilai dibaca dari grafik sehingga hanya perkiraan, dan CPU host sekitar 90 persen di awal belum dijelaskan secara pasti.

- Pada WSL 2, Node Exporter dan cAdvisor mengamati mesin virtual Linux, bukan seluruh resource Windows.

## 13. Kesimpulan
Prometheus, Node Exporter, cAdvisor, dan Grafana berhasil dijalankan, dan metrik host serta container dapat dikumpulkan, diolah lewat recording rule, lalu di-query. Uji beban membuktikan bahwa batas CPU berlaku (0,50 core) dan alert berpindah dari pending ke firing, sedangkan uji negatif membuktikan bahwa matinya target memicu TargetDown. Log Bab 6 juga berhasil ditampilkan di Grafana melalui user baca saja, sehingga metrik dan log kini dapat dilihat dari satu tempat. Sebagian besar kendala berasal dari perbedaan lingkungan, yaitu WSL 2 dan paket Bab 6 yang berbeda dari asumsi skrip, sehingga konfigurasi siap pakai tetap perlu diperiksa sebelum dijalankan.
