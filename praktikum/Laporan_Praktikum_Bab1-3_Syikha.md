**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**

***Program Studi D4 Teknik Informatika (RPL Lintas Jalur)***

*Mata Kuliah DevSecOps*

**LAPORAN PRAKTIKUM BAB 1 SAMPAI BAB 3**

**Fondasi DevSecOps, Konsep Container, dan Orkestrasi Compose**

| **Nama**       | **:** | **Muchamad Syikha Akmal**                |
|----------------|-------|------------------------------------------|
| NRP            | :     | 3126640035                               |
| Program Studi  | :     | D4 Teknik Informatika (RPL Lintas Jalur) |
| Lingkungan Uji | :     | WSL2 Ubuntu pada host Windows            |
| Tanggal        | :     | 12 September 2026                        |

## 1. Pendahuluan
Laporan ini merangkum hasil praktikum Bab 1 sampai Bab 3 yang saya kerjakan secara berurutan pada satu lingkungan yang sama, yaitu WSL2 Ubuntu di atas host Windows. Bab 1 menetapkan baseline laboratorium, Bab 2 memasang Docker Engine dan membangun image sendiri, sedangkan Bab 3 merangkai aplikasi tiga lapis menggunakan network, volume, dan Compose.

Saya menyusun ketiganya dalam satu dokumen karena hasil setiap bab saling bergantung. Baseline versi pada Bab 1 menjadi acuan reproduksibilitas, image yang saya bangun pada Bab 2 menjadi dasar pemahaman lapisan pada Bab 3, dan masalah jaringan yang saya temukan pada Bab 2 langsung memengaruhi keputusan teknis yang saya ambil pada Bab 3.

## 2. Bab 1: Penetapan Baseline Laboratorium
### 2.1 Langkah yang Saya Kerjakan
Saya membuat struktur direktori kerja tunggal, lalu merekam versi seluruh komponen yang akan dipakai sepanjang buku.

mkdir -p ~/devsecops-lab/{app,policy,reports,sbom,keys}

docker version; docker compose version; git --version

openssl version; curl --version

docker info --format '{{json .SecurityOptions}}'

### 2.2 Hasil Rekaman Baseline
| **Komponen**    | **Versi yang Tercatat**                        |
|-----------------|------------------------------------------------|
| Docker Engine   | 28.4.0                                         |
| Docker Compose  | v2.39.2-desktop.1                              |
| Git             | 2.53.0                                         |
| OpenSSL         | 3.5.5                                          |
| curl            | 8.18.0                                         |
| SecurityOptions | name=seccomp,profile=builtin dan name=cgroupns |

Keluaran SecurityOptions menunjukkan seccomp profil bawaan dan cgroup namespace tersedia pada daemon. Saya mencatat bahwa keluaran ini hanya menunjukkan mekanisme yang tersedia pada host, bukan bukti bahwa container saya sudah di-hardening. Perbedaan antara ketersediaan mekanisme dan penerapan kontrol adalah hal yang saya pegang sampai Bab 3.

### 2.3 Masalah yang Saya Temukan
Perintah docker version dan docker info gagal dengan pesan permission denied pada socket daemon, sedangkan docker compose version justru berhasil. Saya mendiagnosis perbedaan itu sebagai berikut: docker compose version hanya mencetak versi binary tanpa membuka koneksi ke daemon, sementara dua perintah lain wajib menghubungi socket. Akar masalahnya adalah keanggotaan grup docker yang belum berlaku pada sesi shell yang sedang berjalan. Saya memperbaikinya dengan menambahkan akun ke grup docker, lalu memulai ulang sesi WSL secara penuh.

### 2.4 Threat Statement Laboratorium
Aset yang saya lindungi adalah kode aplikasi, kredensial sintetis, image hasil build, dan konfigurasi laboratorium di dalam WSL. Aktor ancaman yang relevan adalah proses lokal yang tidak tepercaya, image publik yang berisi komponen berbahaya, dan paket dependensi yang terkompromi. Jalur serangan yang paling masuk akal adalah akses ke socket daemon melalui keanggotaan grup docker, penarikan image dari registry tanpa verifikasi digest, serta bind mount yang memberi akses tulis ke berkas host. Dampaknya berupa eskalasi ke hak setara root pada host, penyebaran artefak berbahaya, dan kebocoran kredensial.

## 3. Bab 2: Instalasi Docker Engine dan Pembuatan Image
### 3.1 Bukti Instalasi
Saya memasang Docker Engine melalui repositori resmi Docker, bukan lagi melalui Docker Desktop seperti pada Bab 1. Perubahan ini saya lakukan agar seluruh praktikum berjalan native di dalam WSL.

![](img/bab1-3/media/94ced3154fde7860926762a4f7425d2f5e03eb0a.png)

*Gambar 1. Docker Engine 29.8.0 aktif dengan containerd 2.3.4 dan runc 1.5.1.*

Versi yang tercatat pada bab ini berbeda dari baseline Bab 1 karena sumber instalasinya berganti. Saya mencatat perbedaan tersebut secara sengaja, sebab reproduksibilitas hasil menuntut kejelasan versi pada setiap titik eksperimen.

### 3.2 Masalah Jaringan yang Saya Temukan
![](img/bab1-3/media/a23db1892a97923a106bc1064064e362af5e9939.png)

*Gambar 2. Penarikan image gagal dengan pesan network is unreachable.*

Gejalanya adalah kegagalan docker pull. Saya membaca alamat tujuan pada pesan galat dan menemukan notasi dalam kurung siku, yaitu \[2600:9000:243b:c000:9:4855:aac0:93a1\]:443, yang merupakan alamat IPv6. Registry Docker berada di CloudFront yang mengumumkan alamat IPv6, sedangkan WSL2 dalam mode NAT bawaan tidak memiliki rute IPv6 keluar. Saya menyimpulkan penyebabnya adalah ketiadaan rute, bukan firewall maupun kredensial, lalu menonaktifkan IPv6 pada level kernel WSL dan memuat ulang daemon.

Selain itu, apt update sempat menolak berkas rilis dengan alasan belum berlaku untuk satu jam dua puluh enam menit ke depan. Saya mengenali pola tersebut sebagai penyimpangan jam WSL setelah host masuk mode tidur, dan memperbaikinya dengan menyelaraskan jam melalui hwclock. Kejadian ini menegaskan bahwa verifikasi integritas repositori tidak hanya bergantung pada kunci kriptografis, tetapi juga pada ketepatan waktu sistem.

### 3.3 Masalah Port pada Host
Container Nginx berjalan normal dan dapat diakses melalui curl dari dalam WSL, tetapi peramban pada host menampilkan ERR_EMPTY_RESPONSE. Saya membedakan pesan itu dari ERR_CONNECTION_REFUSED: koneksi diterima lalu ditutup tanpa data, berarti ada proses yang mendengarkan tetapi bukan Docker. Saya memeriksa kepemilikan port dari sisi Windows.

![](img/bab1-3/media/13a346e62cc814bb2f100989d537e1384df6bb51.png)

*Gambar 3. Tiga pengikatan berbeda pada port 8080.*

PID 17100 mengikat 0.0.0.0 dan \[::\] sebagai relai port Docker, sedangkan PID 6780 mengikat khusus \[::1\] yang merupakan loopback IPv6. Peramban menerjemahkan localhost ke ::1 lebih dahulu, dan pengikatan spesifik selalu mengalahkan pengikatan wildcard, sehingga permintaan saya mendarat pada proses yang salah. Saya membuktikannya dengan mengakses alamat IPv4 secara eksplisit.

![](img/bab1-3/media/66bda65ddfb2794800e86cea18d5ce0c96793135.png)

*Gambar 4. Akses melalui 127.0.0.1:8080 berhasil.*

Saya mencatat satu hal yang cukup ironis. IPv6 menjadi penyebab dua kegagalan dengan arah berlawanan dalam satu praktikum, yaitu WSL yang tidak memiliki rute IPv6 keluar dan Windows yang justru mengutamakan IPv6 pada resolusi localhost.

### 3.4 Image Buatan Sendiri dan Analisis Lapisan
![](img/bab1-3/media/f8a4e1f64dba0908f589d0ad7bb87536f9290a67.png)

*Gambar 5. Image pens-web:1.0 diakses melalui 127.0.0.1:9090.*

![](img/bab1-3/media/51d229f65710ee46b343eb29a1d618ef036c0602.png)

*Gambar 6. Empat lapisan teratas hasil docker history pens-web:1.0.*

Hanya empat lapisan teratas yang berumur empat menit, yaitu CMD, EXPOSE, COPY, dan LABEL. Seluruh lapisan di bawahnya berumur sembilan belas bulan dan saya warisi utuh dari image dasar. Dari keempatnya, hanya COPY yang menambah data sebesar 24,6 kB, sedangkan tiga lainnya berukuran 0 B karena hanya berupa metadata. Berkas index.html saya hanya sekitar 60 byte, sehingga selisihnya merupakan overhead metadata sistem berkas. Kesimpulan saya, lapisan tidak pernah benar-benar gratis sekecil apa pun isinya.

### 3.5 Pembuktian EXPOSE dan Pemetaan Port
![](img/bab1-3/media/5848a82c51f6e5266c2466cde3cf5a0e3c3ac13a.png)

*Gambar 7. Container tanpa opsi -p tidak dapat diakses meskipun EXPOSE 80 tercantum.*

Saya menjalankan dua container dari image yang sama persis. Container pens-app memakai opsi -p 9090:80 dan menampilkan pemetaan 0.0.0.0:9090 menuju 80/tcp, sedangkan pens-noport hanya menampilkan 80/tcp tanpa panah. Upaya akses ke pens-noport gagal dengan pesan Could not connect to server. Kesimpulan saya, EXPOSE hanyalah metadata yang mendokumentasikan port aplikasi, sedangkan yang benar-benar membentuk pemetaan adalah opsi -p.

## 4. Bab 3: Network, Volume, tmpfs, dan Compose
### 4.1 Resolusi Nama pada User-Defined Bridge
![](img/bab1-3/media/da911c523e35a1296bfa5a75d85656f6612643fe.png)

*Gambar 8. server-a berhasil meresolusi dan menjangkau server-b melalui nama.*

![](img/bab1-3/media/2deaa1b1d86ebfc9c1083d7fd2f572c6c2003fb9.png)

*Gambar 9. Default bridge gagal meresolusi nama container.*

Pada user-defined bridge, nama server-b diterjemahkan menjadi 172.20.0.3 dan tiga paket terkirim tanpa kehilangan. Pada default bridge, getent hosts plain-b tidak menghasilkan keluaran sama sekali dan ping melaporkan bad address. Kedua container tersebut berjalan normal pada host yang sama, sehingga kegagalan itu murni disebabkan ketiadaan DNS internal pada default bridge.

### 4.2 Volume, Cadangan, dan tmpfs
![](img/bab1-3/media/e67d39b98ab1005bb6fda3aba107e42955950f44.png)

*Gambar 10. Isi log.txt tetap utuh setelah container penulis saya hapus.*

Container writer menulis timestamp ke named volume setiap lima detik, lalu saya hapus paksa. Container baru yang memasang volume yang sama masih membaca delapan baris catatan waktu, sehingga volume terbukti memiliki lifecycle terpisah dari container. Saya kemudian membuat cadangan dengan memasang volume secara read-only dan direktori kerja host sebagai tujuan, menghasilkan arsip 182 byte. Pola ini saya pilih karena tidak memerlukan akses langsung ke /var/lib/docker/volumes pada host.

![](img/bab1-3/media/fea7954d6f809ecbe665dd9baac00e80ec854931.png)

*Gambar 11. Data pada tmpfs hilang setelah container dimulai ulang.*

Saya membuat mount tmpfs dengan batas 64 MB dan mode 1770. Berkas uji berhasil ditulis dan dibaca, serta df -h mengonfirmasi tipe filesystem tmpfs. Setelah docker restart, direktori /cache hanya berisi entri titik dan titik ganda. Perilaku ini menegaskan tmpfs hanya layak untuk cache atau data sementara, bukan untuk state yang saya butuhkan setelah restart.

### 4.3 Stack Compose Tiga Lapis
Saya menyusun stack berisi Nginx, Flask, dan PostgreSQL dengan dua network terpisah. Port publikasi saya ubah dari 8080 menjadi 8081 dan saya ikat pada 127.0.0.1, karena port 8080 pada host saya sudah ditempati proses lain sebagaimana terdokumentasi pada bagian 3.3.

![](img/bab1-3/media/2738dc05c6262921e278be1911992eae67df1f9e.png)

*Gambar 12. Seluruh resource dibuat dengan prefix nama project bab-3.*

Container db mencapai status Healthy lebih dahulu, baru kemudian app dan web dijalankan. Ini membuktikan condition service_healthy benar-benar menahan urutan startup, bukan sekadar mengatur urutan pembuatan container.

![](img/bab1-3/media/94f21cd84faa1159718111ae2076c56ca672b4a5.png)

*Gambar 13. Tiga service berjalan, hanya web yang memublikasikan port.*

Kolom PORTS memperlihatkan penerapan prinsip least exposure yang saya rancang. Hanya web yang memiliki pemetaan 127.0.0.1:8081 menuju 80/tcp, sedangkan app dan db hanya menampilkan 5000/tcp dan 5432/tcp tanpa panah sehingga tidak dapat dijangkau dari luar host.

![](img/bab1-3/media/4e0b2dc26f66cc85cdba4ef465ee1e04ef93511c.png)

*Gambar 14. Endpoint /health menampilkan versi PostgreSQL.*

Satu respons ini membuktikan tiga hal sekaligus bagi saya: Nginx berhasil mem-proxy ke app melalui nama service pada network frontend, Flask berhasil terhubung ke db melalui nama service pada network backend, dan seluruh komunikasi berlangsung tanpa satu pun port internal dipublikasikan ke host.

### 4.4 Peringatan Read-Only pada Entrypoint Nginx
![](img/bab1-3/media/55118b185b76f7fbc7d8ee1f73b89b49d9fc2ec6.png)

*Gambar 15. Pesan can not modify pada entrypoint Nginx saat startup.*

Log web menampilkan pesan bahwa /etc/nginx/conf.d/default.conf tidak dapat dimodifikasi disertai dugaan read-only file system. Pesan itu tampak seperti kegagalan, tetapi container tetap berstatus Up dan halaman tetap dilayani. Diagnosis saya, skrip entrypoint bawaan image Nginx berupaya menyunting konfigurasi untuk menambahkan listener IPv6, sedangkan berkas tersebut berasal dari bind mount yang sengaja saya deklarasikan dengan opsi read-only.

Kesimpulan saya, pesan itu bersifat informatif dan justru merupakan bukti bahwa kontrol read-only benar-benar diberlakukan pada runtime, bukan sekadar tertulis di berkas YAML. Kasus ini mengajarkan bahwa membaca log tanpa memeriksa konfigurasi efektif dapat menghasilkan kesimpulan keliru dalam dua arah, yaitu menganggap kegagalan sebagai hal normal atau menganggap kontrol yang bekerja sebagai kerusakan.

## 5. Risiko Keamanan dan Operasional
- Keanggotaan grup docker setara akses root. Anggota grup tersebut dapat menjalankan container privileged atau memasang filesystem host, sehingga grup docker bukan penerapan least privilege.

- Kredensial basis data tertulis plaintext pada compose.yaml dan ikut terbaca pada keluaran docker compose config, sehingga berisiko bocor melalui version control maupun lampiran laporan.

- Server pengembangan Flask dipakai sebagai runtime. Log aplikasi secara eksplisit memperingatkan bahwa server tersebut tidak ditujukan untuk deployment produksi.

- Seluruh proses berjalan sebagai root di dalam container. Saya tidak menetapkan direktif USER maupun opsi keamanan runtime pada satu pun service.

- Identitas image hanya berupa tag. Tag bersifat dapat berpindah, sehingga image yang saya tarik hari ini tidak dijamin menunjuk konten yang sama di kemudian hari.

- Publikasi port pada seluruh antarmuka. Pada Bab 2 saya memakai pemetaan 0.0.0.0, yang berarti layanan terbuka pada semua antarmuka host, bukan hanya loopback.

- Volume persisten belum memiliki prosedur pemulihan teruji. Perintah docker compose down -v bersifat destruktif dan hanya berbeda dua karakter dari down biasa.

- Menonaktifkan IPv6 sebagai solusi jaringan. Langkah itu menyelesaikan gejala di laboratorium, tetapi mengurangi kemampuan jaringan dan tidak layak diterapkan pada produksi.

## 6. Rekomendasi untuk Lingkungan Mirip Produksi
- Memindahkan kredensial ke Compose secrets yang dibaca dari /run/secrets, dengan berkas sumber dikeluarkan dari version control dan dirotasi berkala.

- Menetapkan direktif USER non-root serta menjalankan container dengan read_only, cap_drop ALL, dan no-new-privileges.

- Mengikat seluruh image pada digest, bukan tag, disertai jadwal rebuild agar perbaikan keamanan tetap saya peroleh.

- Mengganti server pengembangan Flask dengan WSGI server produksi seperti Gunicorn di belakang Nginx.

- Mengikat publikasi port pada alamat spesifik, misalnya 127.0.0.1, sesuai prinsip least exposure.

- Menambahkan .dockerignore agar berkas rahasia dan artefak lokal tidak terkirim ke build context.

- Menambahkan healthcheck pada seluruh service, bukan hanya pada basis data, serta menetapkan resource limit dan rotasi log.

- Menyusun cadangan terjadwal berbasis pg_dump, menyimpannya terpisah dari host produksi, dan menguji pemulihannya secara berkala.

- Mengganti penonaktifan IPv6 dengan networkingMode mirrored pada .wslconfig, atau menyediakan rute IPv6 yang benar pada lingkungan sebenarnya.

Saya juga mencatat satu kesenjangan yang saya temukan sendiri. Landasan teori pada ketiga bab menganjurkan proses non-root, pinning digest, penggunaan .dockerignore, dan Compose secrets, sedangkan langkah praktikum yang disediakan tidak menerapkan satu pun di antaranya. Saya mencatatnya di sini agar pola tersebut tidak terbawa sebagai kebiasaan ketika saya memakainya di luar laboratorium.

## 7. Jawaban Soal Evaluasi Mandiri
**Bab 1 Nomor 1: Mengapa DevSecOps tidak dapat direduksi menjadi penambahan scanner?**

Scanner hanya menghasilkan temuan, bukan keputusan. Tanpa kebijakan yang menetapkan apa yang menggagalkan build, siapa yang berwenang memberi waiver, berapa lama waiver berlaku, dan bukti apa yang wajib disimpan, pipeline tetap tidak aman meskipun penuh alat. DevSecOps adalah sistem sosio-teknis yang mencakup peran, proses, dan tata kelola, sehingga alat hanyalah salah satu komponennya.

**Bab 1 Nomor 2: Evidence apa yang membedakan klaim kontrol dari kontrol terverifikasi?**

Klaim kontrol adalah pernyataan bahwa sesuatu diterapkan, sedangkan kontrol terverifikasi memiliki keluaran yang dapat ditelusuri ke commit, digest artefak, waktu, versi tool, dan konfigurasi rule. Contoh nyata dari praktikum saya adalah opsi read-only pada bind mount. Deklarasi di berkas YAML hanyalah klaim, sedangkan penolakan penulisan pada Gambar 15 adalah bukti bahwa kontrol itu benar-benar berlaku pada runtime.

**Bab 1 Nomor 3: Bagaimana shared responsibility memengaruhi ownership risiko?**

Tanggung jawab bersama tidak berarti semua pihak mengerjakan semua pekerjaan keamanan. Yang dibagi adalah akuntabilitas terhadap hasil, sedangkan pembagian peran tetap diperlukan. Konsekuensinya, setiap temuan harus memiliki pemilik risiko yang jelas beserta jalur eskalasinya, agar tidak ada area abu-abu ketika sebuah temuan menghambat rilis.

**Bab 2 Nomor 1: Mengapa tag latest tidak dianjurkan?**

Tag adalah nama yang dapat dipindahkan untuk menunjuk konten berbeda, sedangkan reproduksibilitas menuntut identitas konten yang tetap. Build hari ini dan bulan depan dengan tag yang sama dapat menghasilkan artefak berbeda tanpa perubahan pada Dockerfile. Identitas yang kuat diperoleh melalui digest kriptografis, seperti yang tercantum pada keluaran penarikan image saya.

**Bab 2 Nomor 2: Peran containerd dan runc**

Daemon Docker menerima permintaan dari client melalui API dan mengelola image, network, serta volume. Pengelolaan siklus hidup container didelegasikan kepada containerd, sedangkan pembuatan proses sesuai OCI Runtime Specification dilakukan runc. Pemisahan lapisan ini berguna saat troubleshooting karena kegagalan dapat saya lokalisasi ke konektivitas API, daemon, penarikan image, runtime, atau proses aplikasi.

**Bab 2 Nomor 3: Konsekuensi keamanan grup docker**

Anggota grup docker dapat menjalankan container privileged maupun memasang filesystem host, sehingga memperoleh kemampuan setara root tanpa melalui sudo dan tanpa jejak audit yang setara. Mitigasi yang tersedia mencakup pembatasan akses socket daemon, autentikasi serta enkripsi pada API jarak jauh, dan penggunaan rootless mode dengan konsekuensi trade-off pada kontrol jaringan dan resource.

**Bab 2 Nomor 4: Perbandingan lapisan image dasar dan image custom**

Uraian lengkapnya ada pada bagian 3.4. Ringkasnya, image custom saya hanya menambahkan empat lapisan di atas image dasar dan hanya satu di antaranya yang membawa data. Seluruh lapisan lain digunakan bersama melalui mekanisme copy-on-write sehingga tidak diduplikasi pada penyimpanan.

**Bab 2 Nomor 5: Kapan memilih VM daripada container?**

VM saya pilih ketika dibutuhkan boundary isolasi berbasis hypervisor, misalnya untuk workload yang tidak saling dipercaya, kepatuhan yang mensyaratkan pemisahan kernel, sistem operasi berbeda dari host, atau aplikasi legacy yang bergantung pada kernel tertentu. Container berbagi kernel host sehingga boundary keamanannya tidak setara. Pada praktik modern keduanya lazim digabungkan.

**Bab 3 Nomor 1: Mengapa user-defined bridge lebih baik?**

User-defined bridge menyediakan resolusi DNS otomatis berbasis nama container atau nama service, sedangkan default bridge tidak. Gambar 8 dan Gambar 9 membuktikannya secara langsung. Keunggulan lainnya adalah isolasi yang lebih tegas serta nama service yang lebih stabil daripada alamat IP yang berubah setiap container dibuat ulang.

**Bab 3 Nomor 2: Risiko bind mount terhadap keamanan host**

Bind mount memberikan akses tulis secara bawaan, sehingga proses di dalam container dapat mengubah atau menghapus berkas host pada path yang dipasang. Apabila path yang dipasang bersifat sensitif, kompromi pada container dapat merambat ke host. Risiko lain adalah ketergantungan pada struktur host yang membuat deployment tidak portabel. Mitigasi yang saya terapkan adalah opsi read-only, yang efektivitasnya justru terbukti melalui peringatan pada Gambar 15.

**Bab 3 Nomor 3: Perbedaan down dan down -v**

Perintah down menghapus container dan network milik project, tetapi named volume tetap dipertahankan sehingga data basis data selamat. Opsi -v menambahkan penghapusan named volume sehingga bersifat destruktif. Risiko operasionalnya tinggi karena kedua perintah hanya berbeda dua karakter, sehingga saya tidak menjalankannya sebagai refleks pembersihan tanpa memastikan cadangan tersedia.

**Bab 3 Nomor 4: Kapan depends_on dengan healthcheck lebih tepat?**

depends_on biasa hanya menjamin urutan pembuatan container, bukan kesiapan layanan. Basis data dapat berstatus berjalan sementara masih melakukan inisialisasi, sehingga aplikasi yang langsung menghubunginya akan gagal. Pada stack saya, app menunggu db dengan condition service_healthy yang bersandar pada pg_isready, dan status Healthy pada Gambar 12 membuktikannya bekerja. Meski begitu, healthcheck tidak menggantikan retry dengan backoff pada aplikasi.

**Bab 3 Nomor 5: Strategi backup volume untuk database produksi**

Menyalin berkas volume basis data yang sedang aktif berisiko menghasilkan cadangan yang tidak konsisten. Strategi yang saya pilih adalah memakai mekanisme dump milik basis data seperti pg_dump agar konsisten pada tingkat aplikasi, lalu menyalinnya keluar melalui container sekali pakai seperti pada bagian 4.2. Cadangan disimpan terpisah dari host produksi, dienkripsi, diberi kebijakan retensi, dan dipantau kapasitasnya. Komponen yang paling sering diabaikan adalah uji pemulihan berkala, sebab tanpa pemulihan yang pernah dijalankan yang saya miliki hanyalah arsip, bukan cadangan.

## 8. Status Verifikasi
| **Poin verifikasi**                              | **Status** | **Bukti**         |
|--------------------------------------------------|------------|-------------------|
| Baseline versi tercatat dan daemon dapat diakses | Terpenuhi  | Bagian 2.2        |
| Docker Engine aktif dengan Client dan Server     | Terpenuhi  | Gambar 1          |
| Container diakses dari peramban                  | Terpenuhi  | Gambar 4 dan 5    |
| Image custom terbangun dan berjalan              | Terpenuhi  | Gambar 5 dan 6    |
| Perbedaan EXPOSE dan -p dibuktikan               | Terpenuhi  | Gambar 7          |
| Resolusi nama pada user-defined bridge           | Terpenuhi  | Gambar 8 dan 9    |
| Data volume bertahan setelah container dihapus   | Terpenuhi  | Gambar 10         |
| tmpfs kehilangan data setelah restart            | Terpenuhi  | Gambar 11         |
| Bind mount aktif tanpa rebuild image             | Sebagian   | Gambar 14 dan 15  |
| Stack Compose berjalan dan API health terhubung  | Terpenuhi  | Gambar 12, 13, 14 |

*Poin bind mount saya catat sebagai terpenuhi sebagian. Keaktifan bind mount terbukti melalui halaman statis yang dilayani dari direktori host serta penolakan penulisan pada berkas konfigurasi read-only, namun pengujian perubahan berkas host yang langsung tercermin tanpa rebuild image belum saya jalankan sebagai langkah tersendiri.*

## 9. Kesimpulan
Ketiga bab ini menyelesaikan persoalan yang berbeda dan terbukti bekerja berlapis pada lingkungan yang saya bangun. Bab 1 menetapkan bahwa tanpa baseline versi, hasil eksperimen tidak dapat direproduksi. Bab 2 membuktikan bahwa container bukan mesin virtual mini, melainkan proses biasa yang berbagi kernel host, sebagaimana terlihat dari log Nginx yang melaporkan kernel WSL2 milik host. Bab 3 menunjukkan bahwa network menentukan siapa dapat menghubungi siapa, mount menentukan di mana state hidup dan berapa lama bertahan, sedangkan Compose menyatakan bagaimana keduanya dirangkai menjadi satu aplikasi.

Nilai terbesar dari rangkaian praktikum ini justru saya peroleh dari empat kegagalan yang muncul, yaitu permission denied pada socket daemon, ketiadaan rute IPv6, penyimpangan jam WSL, dan perebutan port pada loopback IPv6. Keempatnya menuntut diagnosis berlapis dan tidak dapat saya selesaikan dengan menyalin perintah. Catatan terakhir yang saya bawa keluar dari laboratorium adalah bahwa kemudahan Docker dan Compose berbanding lurus dengan kemudahan memperluas attack surface, sehingga keputusan memublikasikan port, memberi akses tulis, dan menyimpan kredensial harus saya ambil secara sadar, bukan sebagai nilai bawaan.
