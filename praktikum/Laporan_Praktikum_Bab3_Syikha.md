**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**

***Program Studi D4 Teknik Informatika (RPL Lintas Jalur)***

*Mata Kuliah DevSecOps*

**LAPORAN PRAKTIKUM BAB 3**

**Docker Network, Volume, Bind Mount, tmpfs, dan Compose**

| **Nama**       | **:** | **Muchamad Syikha Akmal**                      |
|----------------|-------|------------------------------------------------|
| NRP            | :     | 3126640035                                     |
| Program Studi  | :     | D4 Teknik Informatika — RPL Lintas Jalur       |
| Lingkungan Uji | :     | WSL2 Ubuntu pada Windows, Docker Engine 29.8.0 |
| Tanggal        | :     | 12 September 2026                              |

## 1. Tujuan dan Ruang Lingkup
Praktikum Bab 3 menguji tiga dimensi yang membentuk aplikasi multi-container: network sebagai pengatur keterjangkauan antarservice, mekanisme mount sebagai penentu lokasi dan umur data, serta Compose sebagai model aplikasi deklaratif. Seluruh langkah dikerjakan pada direktori ~/docker-lab/bab-3 di dalam WSL2. Port publikasi diubah dari 8080 menjadi 8081 dan diikat pada 127.0.0.1 karena port 8080 pada host telah ditempati proses lain, sebagaimana terdokumentasi pada laporan Bab 2.

## 2. User-Defined Bridge dan Resolusi Nama
![](img/bab3/media/807d5faeee18454fef32470dffea35c0c2d2f006.png)

*Gambar 1. Pembuatan user-defined bridge lab-net dengan subnet 172.20.0.0/16.*

![](img/bab3/media/da911c523e35a1296bfa5a75d85656f6612643fe.png)

*Gambar 2. server-a berhasil meresolusi dan menjangkau server-b melalui nama.*

Nama server-b berhasil diterjemahkan menjadi 172.20.0.3 oleh DNS internal Docker, dan tiga paket terkirim tanpa kehilangan. Hal ini membuktikan bahwa user-defined bridge menyediakan resolusi nama otomatis tanpa konfigurasi tambahan.

Sebagai pembanding, percobaan yang sama diulang pada default bridge.

![](img/bab3/media/2deaa1b1d86ebfc9c1083d7fd2f572c6c2003fb9.png)

*Gambar 3. Default bridge gagal meresolusi nama container.*

Perintah getent hosts plain-b tidak menghasilkan keluaran sama sekali, dan ping melaporkan bad address 'plain-b'. Kedua container tersebut berjalan normal dan berada pada host yang sama, sehingga kegagalan tersebut murni disebabkan ketiadaan DNS internal pada default bridge. Perbandingan berdampingan ini menjadi bukti empiris untuk soal evaluasi nomor 1.

## 3. Persistensi Volume, Cadangan, dan tmpfs
![](img/bab3/media/e67d39b98ab1005bb6fda3aba107e42955950f44.png)

*Gambar 4. Isi log.txt tetap utuh setelah container penulis dihapus.*

Container writer menulis timestamp ke named volume data-vol setiap lima detik, kemudian dihapus dengan docker rm -f. Container baru yang memasang volume yang sama masih membaca delapan baris catatan waktu, sehingga terbukti volume memiliki lifecycle yang terpisah dari container yang menggunakannya.

![](img/bab3/media/fd7042b0b107fb07facf26798bf9dff9026b3ddf.png)

*Gambar 5. Cadangan volume dihasilkan melalui container alpine sekali pakai.*

Cadangan dibuat dengan memasang volume secara read-only dan direktori kerja host sebagai tujuan, menghasilkan arsip berukuran 182 byte. Pola ini penting karena tidak memerlukan akses langsung ke /var/lib/docker/volumes pada host dan dapat dijalankan tanpa menghentikan seluruh sistem.

![](img/bab3/media/fea7954d6f809ecbe665dd9baac00e80ec854931.png)

*Gambar 6. Data pada tmpfs hilang setelah container dimulai ulang.*

Mount tmpfs dibuat dengan batas ukuran 64 MB dan mode 1770. Berkas uji.txt berhasil ditulis dan dibaca, serta df -h memperlihatkan filesystem bertipe tmpfs. Setelah docker restart, direktori /cache hanya berisi entri . dan .. sehingga data benar-benar lenyap. Perilaku ini menegaskan tmpfs hanya layak untuk cache atau data sementara, bukan untuk state yang dibutuhkan setelah restart.

## 4. Stack Compose Tiga Lapis
Berkas compose.yaml mendefinisikan tiga service, dua network, dan satu named volume. Model akhir diperiksa terlebih dahulu melalui docker compose config sebelum dijalankan.

![](img/bab3/media/4448988046410d4721d7c1a22a4b96c35ac9918d.png)

*Gambar 7. Model hasil resolusi menampilkan nama project bab-3 dan dependency yang efektif.*

Keluaran tersebut memperlihatkan dua jenis dependency yang berbeda. Service app menunggu db dengan condition service_healthy, sedangkan web menunggu app hanya dengan condition service_started yang merupakan nilai bawaan. Perbedaan ini menjadi jawaban empiris untuk soal evaluasi nomor 4: service_started hanya menjamin container telah dibuat, sedangkan service_healthy menjamin dependency benar-benar siap melayani.

![](img/bab3/media/2738dc05c6262921e278be1911992eae67df1f9e.png)

*Gambar 8. Seluruh resource dibuat dengan prefix nama project bab-3.*

Network bab-3_backend, bab-3_frontend, dan volume bab-3_pg-data dibuat dengan prefix nama project, sesuai mekanisme penamaan Compose yang memisahkan stack antardirektori. Container db mencapai status Healthy lebih dahulu, baru kemudian app dan web dijalankan, yang membuktikan healthcheck benar-benar menahan urutan startup.

![](img/bab3/media/94f21cd84faa1159718111ae2076c56ca672b4a5.png)

*Gambar 9. Tiga service berjalan; hanya web yang memublikasikan port.*

Kolom PORTS memperlihatkan penerapan prinsip least exposure. Hanya web yang memiliki pemetaan 127.0.0.1:8081-\>80/tcp, sedangkan app dan db masing-masing hanya menampilkan 5000/tcp dan 5432/tcp tanpa panah pemetaan sehingga tidak dapat dijangkau dari luar host. Status db tercatat sebagai healthy, membuktikan probe pg_isready berjalan periodik.

![](img/bab3/media/4e0b2dc26f66cc85cdba4ef465ee1e04ef93511c.png)

*Gambar 10. Endpoint /health menampilkan versi PostgreSQL dari basis data.*

Permintaan ke 127.0.0.1:8081/ mengembalikan halaman statis dari bind mount, sedangkan 127.0.0.1:8081/health mengembalikan PostgreSQL 16.15 on x86_64-pc-linux-musl. Satu respons ini membuktikan tiga hal sekaligus: Nginx berhasil mem-proxy ke app melalui nama service pada network frontend, Flask berhasil terhubung ke db melalui nama service pada network backend, dan seluruh komunikasi berlangsung tanpa satu pun port internal dipublikasikan ke host.

## 5. Analisis Masalah dan Diagnosis
### 5.1 Peringatan read-only pada entrypoint Nginx
![](img/bab3/media/55118b185b76f7fbc7d8ee1f73b89b49d9fc2ec6.png)

*Gambar 11. Pesan can not modify pada entrypoint Nginx saat startup.*

Gejala: log web-1 menampilkan pesan dari 10-listen-on-ipv6-by-default.sh yang menyatakan tidak dapat memodifikasi /etc/nginx/conf.d/default.conf disertai dugaan read-only file system. Pesan tersebut tampak seperti kegagalan, tetapi container tetap berstatus Up dan halaman tetap dilayani.

Diagnosis: skrip entrypoint bawaan image Nginx berupaya menyunting berkas konfigurasi untuk menambahkan listener IPv6 secara otomatis. Berkas tersebut berasal dari bind mount yang sengaja dideklarasikan dengan opsi :ro pada compose.yaml, sehingga upaya penulisan ditolak oleh kernel. Verifikasi dilakukan dengan membandingkan deklarasi mount pada Gambar 7 dan memastikan layanan tetap merespons pada Gambar 10.

Kesimpulan: pesan tersebut bersifat informatif, bukan kegagalan. Justru pesan itu merupakan bukti bahwa kontrol read-only benar-benar diberlakukan pada runtime, bukan sekadar tertulis di berkas YAML. Kasus ini menunjukkan bahwa membaca log tanpa memeriksa konfigurasi efektif dapat menghasilkan kesimpulan yang keliru dalam dua arah: menganggap kegagalan sebagai hal normal, maupun menganggap kontrol yang bekerja sebagai kerusakan.

### 5.2 Kegagalan resolusi nama pada default bridge
Kegagalan pada Gambar 3 didiagnosis secara berlapis. Pertama, kedua container dipastikan berstatus Up sehingga masalah bukan pada lifecycle. Kedua, getent hosts diuji lebih dahulu untuk memisahkan persoalan resolusi nama dari persoalan konektivitas; ketiadaan keluaran menunjukkan kegagalan sudah terjadi pada tahap resolusi. Ketiga, pesan bad address dari ping mengonfirmasi bahwa nama tidak pernah berhasil diterjemahkan menjadi alamat. Urutan ini penting karena apabila hanya ping yang dijalankan, kegagalan resolusi nama mudah disalahartikan sebagai masalah konektivitas jaringan.

## 6. Risiko Keamanan dan Operasional
- Kredensial basis data tertulis langsung pada compose.yaml. POSTGRES_PASSWORD dan DB_PASS tersimpan sebagai plaintext dan ikut terbaca pada keluaran docker compose config, sehingga berisiko bocor melalui version control maupun lampiran laporan.

- Server pengembangan Flask digunakan sebagai runtime. Log app-1 secara eksplisit memperingatkan bahwa server tersebut tidak ditujukan untuk deployment produksi karena keterbatasan konkurensi dan ketahanan.

- Proses berjalan sebagai root pada seluruh service. Tidak ada direktif user maupun opsi keamanan runtime yang ditetapkan pada ketiga service.

- Identitas image hanya berupa tag. nginx:alpine, postgres:16-alpine, dan python:3.12-slim seluruhnya dirujuk melalui tag yang dapat berpindah menunjuk konten berbeda.

- Volume persisten belum memiliki prosedur pemulihan teruji. Perintah docker compose down -v bersifat destruktif terhadap pg-data dan hanya berbeda dua karakter dari down biasa.

- Tidak ada resource limit. Ketiga service dapat mengonsumsi CPU dan memori host tanpa batas apabila terjadi kebocoran atau beban berlebih.

## 7. Rekomendasi untuk Lingkungan Mirip Produksi
- Memindahkan kredensial ke Compose secrets yang dibaca dari /run/secrets, dengan berkas sumber dikeluarkan dari version control dan dirotasi berkala.

- Mengganti server pengembangan Flask dengan WSGI server produksi seperti Gunicorn di belakang Nginx.

- Menetapkan user non-root, read_only: true, cap_drop: \[ALL\], dan security_opt no-new-privileges pada setiap service.

- Mengikat seluruh image pada digest, bukan tag, disertai jadwal rebuild agar perbaikan keamanan tetap diperoleh.

- Menambahkan healthcheck pada app dan web, bukan hanya pada db, sehingga kesiapan seluruh lapisan dapat diamati.

- Menetapkan deploy.resources.limits pada setiap service serta konfigurasi rotasi log.

- Menyusun prosedur cadangan terjadwal dengan pola container sekali pakai sebagaimana pada bagian 3, dan menguji pemulihannya secara berkala karena cadangan yang belum pernah dipulihkan belum terbukti berfungsi.

## 8. Jawaban Soal Evaluasi Mandiri
**1) Mengapa user-defined bridge lebih baik daripada default bridge?**

User-defined bridge menyediakan resolusi DNS otomatis berbasis nama container atau nama service, sedangkan default bridge tidak. Perbandingan pada Gambar 2 dan Gambar 3 membuktikannya secara langsung. Keunggulan lain adalah isolasi yang lebih tegas, karena hanya container yang secara eksplisit dilampirkan yang dapat saling berkomunikasi, serta kemampuan menyambung dan melepas container tanpa memulai ulang. Nama service juga lebih stabil daripada alamat IP yang dapat berubah setiap container dibuat ulang.

**2) Apa risiko bind mount terhadap keamanan host?**

Bind mount memberikan akses tulis secara bawaan, sehingga proses di dalam container dapat mengubah atau menghapus berkas host pada path yang dipasang. Apabila path yang dipasang bersifat sensitif, misalnya direktori konfigurasi sistem atau socket daemon, kompromi pada container dapat merambat ke host. Risiko lain adalah ketergantungan pada struktur dan permission host yang membuat deployment tidak portabel, serta penutupan isi direktori container oleh mount sehingga berkas bawaan image tampak hilang. Mitigasi yang diterapkan pada praktikum ini adalah opsi :ro, yang efektivitasnya justru terbukti melalui peringatan pada Gambar 11.

**3) Apa perbedaan docker compose down dan down -v?**

Perintah down menghapus container dan network milik project, tetapi named volume tetap dipertahankan sehingga data basis data selamat. Opsi -v menambahkan penghapusan named volume yang dideklarasikan pada berkas Compose, sehingga bersifat destruktif terhadap data. Pada stack ini, down -v akan menghapus bab-3_pg-data beserta seluruh isi basis data. Risiko operasionalnya tinggi karena kedua perintah hanya berbeda dua karakter, sehingga sebaiknya tidak pernah dijalankan sebagai refleks pembersihan tanpa memastikan cadangan tersedia.

**4) Kapan depends_on dengan healthcheck lebih tepat?**

depends_on biasa hanya menjamin urutan pembuatan container, bukan kesiapan layanan. Basis data dapat berstatus berjalan sementara masih melakukan inisialisasi atau recovery, sehingga aplikasi yang langsung menghubunginya akan gagal. Pada praktikum ini, service app menunggu db dengan condition service_healthy yang bersandar pada probe pg_isready, dan status Healthy pada Gambar 8 membuktikan mekanisme tersebut bekerja. Meskipun demikian, healthcheck tidak menggantikan retry dengan backoff pada aplikasi, karena dependency dapat kembali gagal setelah startup berhasil.

**5) Bagaimana strategi backup volume untuk database produksi?**

Menyalin berkas volume basis data yang sedang aktif berisiko menghasilkan cadangan yang tidak konsisten. Strategi yang tepat adalah menggunakan mekanisme dump milik basis data, misalnya pg_dump atau pg_basebackup, agar diperoleh konsistensi pada tingkat aplikasi. Cadangan tersebut kemudian disalin keluar melalui container sekali pakai sebagaimana pola pada bagian 3, disimpan pada lokasi terpisah dari host produksi, dienkripsi, diberi kebijakan retensi, dan dipantau kapasitasnya. Komponen yang paling sering diabaikan adalah uji pemulihan berkala; tanpa pemulihan yang pernah dijalankan, yang dimiliki organisasi hanyalah arsip, bukan cadangan.

## 9. Status Verifikasi dan Keterbatasan
| **Poin verifikasi**                             | **Status** | **Bukti**        |
|-------------------------------------------------|------------|------------------|
| Resolusi nama pada user-defined bridge          | Terpenuhi  | Gambar 2 dan 3   |
| Data volume bertahan setelah container dihapus  | Terpenuhi  | Gambar 4         |
| Bind mount aktif tanpa rebuild image            | Sebagian   | Gambar 10 dan 11 |
| tmpfs kehilangan data setelah restart           | Terpenuhi  | Gambar 6         |
| Stack Compose berjalan dan API health terhubung | Terpenuhi  | Gambar 8, 9, 10  |

*Poin bind mount dicatat sebagai terpenuhi sebagian dan dinyatakan terbuka secara jujur. Keaktifan bind mount terbukti melalui halaman statis yang dilayani dari direktori host serta penolakan penulisan pada berkas konfigurasi read-only, namun pengujian perubahan berkas host yang langsung tercermin tanpa rebuild image belum dilakukan sebagai langkah tersendiri.*

## 10. Kesimpulan
Ketiga dimensi yang dibahas pada bab ini menyelesaikan persoalan yang berbeda dan terbukti bekerja secara bersamaan pada stack yang dibangun: network menentukan siapa dapat menghubungi siapa, mekanisme mount menentukan di mana state hidup dan berapa lama bertahan, sedangkan Compose menyatakan bagaimana keduanya dirangkai menjadi satu aplikasi. Respons tunggal dari endpoint /health menjadi ringkasan paling padat atas keseluruhan praktikum, karena membuktikan proxy antarservice, resolusi nama lintas network, segmentasi zona, serta kesiapan dependency berbasis healthcheck dalam satu keluaran. Catatan yang paling layak dibawa keluar dari laboratorium adalah bahwa kemudahan Compose berbanding lurus dengan kemudahan memperluas attack surface, sehingga keputusan memublikasikan port, memberi akses tulis, dan menyimpan kredensial harus diambil secara sadar, bukan sebagai nilai bawaan.
