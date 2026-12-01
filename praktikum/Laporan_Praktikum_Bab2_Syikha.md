**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**

***Program Studi D4 Teknik Informatika (RPL Lintas Jalur)***

*Mata Kuliah DevSecOps*

**LAPORAN PRAKTIKUM BAB 2**

**Konsep Container dan Instalasi Docker**

| **Nama**       | **:** | **Muchamad Syikha Akmal**                      |
|----------------|-------|------------------------------------------------|
| NRP            | :     | 3126640035                                     |
| Program Studi  | :     | D4 Teknik Informatika — RPL Lintas Jalur       |
| Lingkungan Uji | :     | WSL2 Ubuntu pada Windows, Docker Engine 29.8.0 |
| Tanggal        | :     | 8 September 2026                               |

## 1. Tujuan dan Ruang Lingkup
Praktikum Bab 2 bertujuan memasang Docker Engine pada Ubuntu, menjalankan container dari image publik, serta membangun image sendiri melalui Dockerfile. Seluruh langkah dikerjakan di dalam WSL2 pada host Windows dengan direktori kerja ~/docker-lab/bab-2 dan ~/docker-lab/custom-web.

## 2. Bukti Instalasi Docker Engine
Instalasi dilakukan melalui repositori resmi Docker. Perintah docker version menampilkan bagian Client dan Server, yang membuktikan daemon aktif dan dapat dihubungi tanpa hak root.

![](img/bab2/media/94ced3154fde7860926762a4f7425d2f5e03eb0a.png)

*Gambar 1. Keluaran docker version — Client dan Server aktif.*

Keluaran tersebut sekaligus memperlihatkan pemisahan lapisan runtime yang dibahas pada landasan teori: daemon Docker 29.8.0 mendelegasikan siklus hidup container kepada containerd 2.3.4, sedangkan pembuatan proses sesuai OCI Runtime Specification ditangani runc 1.5.1.

## 3. Analisis Masalah dan Diagnosis
Tiga masalah muncul selama praktikum. Ketiganya dicatat apa adanya karena proses diagnosis merupakan bagian yang dinilai pada laporan ini.

### 3.1 Kegagalan docker pull akibat ketiadaan rute IPv6
![](img/bab2/media/a23db1892a97923a106bc1064064e362af5e9939.png)

*Gambar 2. Galat network is unreachable pada docker run hello-world.*

Gejala: penarikan image gagal dengan pesan network is unreachable. Diagnosis: alamat tujuan pada pesan galat tertulis dalam kurung siku, yaitu \[2600:9000:243b:c000:9:4855:aac0:93a1\]:443, yang merupakan notasi alamat IPv6. Registry Docker berada di CloudFront yang mengumumkan alamat IPv6 melalui DNS, sedangkan WSL2 dalam mode NAT bawaan tidak memiliki rute IPv6 keluar. Kegagalan tersebut bukan disebabkan firewall, proxy, maupun kredensial, melainkan ketiadaan rute.

Tindakan korektif: menonaktifkan IPv6 pada level kernel WSL, kemudian memuat ulang daemon.

printf 'net.ipv6.conf.all.disable_ipv6=1\nnet.ipv6.conf.default.disable_ipv6=1\n' \\

\| sudo tee /etc/sysctl.d/99-wsl-disable-ipv6.conf

sudo sysctl --system && sudo systemctl restart docker

![](img/bab2/media/72802e5afddb8a94b319b8998d0d81d1f43cc82a.png)

*Gambar 3. Penarikan image berhasil setelah perbaikan rute.*

### 3.2 Penyimpangan jam WSL pada verifikasi repositori
Selama sudah apt update muncul pesan bahwa berkas rilis dianggap belum berlaku untuk 1 jam 26 menit ke depan, disertai keterangan Not Upgrading: 102. Penyebabnya adalah jam di dalam WSL yang tertinggal dari waktu sebenarnya, sehingga tanda tangan berkas rilis dinilai belum valid secara temporal. Perbaikan dilakukan dengan menyelaraskan jam terhadap perangkat keras melalui sudo hwclock -s. Kejadian ini menegaskan bahwa verifikasi integritas repositori tidak hanya bergantung pada kunci kriptografis, tetapi juga pada ketepatan waktu sistem.

### 3.3 Perebutan port 8080 oleh proses lain pada loopback IPv6
![](img/bab2/media/740df78d0f8a013ac32c05efdd82f9fdd5c652a3.png)

*Gambar 4. Peramban menampilkan ERR_EMPTY_RESPONSE pada localhost:8080.*

Gejala: container Nginx berjalan normal dan dapat diakses melalui curl dari dalam WSL, tetapi peramban pada host menampilkan ERR_EMPTY_RESPONSE. Diagnosis bertahap dilakukan sebagai berikut. Pertama, pesan galat dibedakan dari ERR_CONNECTION_REFUSED; koneksi TCP diterima lalu ditutup tanpa mengirim data, sehingga dapat disimpulkan ada proses yang mendengarkan pada port tersebut. Kedua, keberhasilan curl dari dalam WSL mengisolasi masalah ke sisi host. Ketiga, kepemilikan port diperiksa melalui netstat.

![](img/bab2/media/13a346e62cc814bb2f100989d537e1384df6bb51.png)

*Gambar 5. Tiga pengikatan berbeda pada port 8080.*

Hasilnya memperlihatkan dua proses berbeda: PID 17100 mengikat 0.0.0.0 dan \[::\] sebagai relai port Docker, sedangkan PID 6780 mengikat khusus \[::1\], yaitu loopback IPv6. Peramban menerjemahkan localhost ke ::1 terlebih dahulu, dan pengikatan yang lebih spesifik selalu mengalahkan pengikatan wildcard, sehingga permintaan mendarat pada proses yang salah. Verifikasi akhir dilakukan dengan mengakses alamat IPv4 secara eksplisit.

![](img/bab2/media/66bda65ddfb2794800e86cea18d5ce0c96793135.png)

*Gambar 6. Akses melalui 127.0.0.1:8080 berhasil, membuktikan diagnosis resolusi ::1.*

Terdapat ironi yang layak dicatat: protokol IPv6 menjadi penyebab dua kegagalan dengan arah berlawanan pada praktikum yang sama. Pertama karena WSL tidak memiliki rute IPv6 keluar, kedua karena Windows justru mengutamakan IPv6 pada resolusi localhost.

## 4. Bukti Eksekusi Container dan Image
Container Nginx dijalankan dengan pemetaan port 8080 pada host. Log container memperlihatkan detail yang relevan dengan landasan teori bab ini.

![](img/bab2/media/9577bae2d6faf7d7c0e9b8048eff0f8e959249c1.png)

*Gambar 7. Log Nginx dan hasil curl pada port 8080.*

Baris OS: Linux 6.6.87.2-microsoft-standard-WSL2 pada log tersebut merupakan bukti empiris bahwa container berbagi kernel host. Nginx berjalan di atas userspace Debian, namun kernel yang dilaporkannya adalah kernel WSL2 milik host, bukan kernel milik container. Hal yang sama terkonfirmasi pada container Ubuntu 22.04 yang menampilkan PRETTY_NAME Ubuntu 22.04.5 LTS meskipun berjalan di atas kernel yang identik.

Selanjutnya dibangun image sendiri melalui Dockerfile berbasis nginx:1.26-alpine.

![](img/bab2/media/8323c6ae3da754e58d037106732573a65ae97614.png)

*Gambar 8. Proses docker build image pens-web:1.0.*

![](img/bab2/media/f8a4e1f64dba0908f589d0ad7bb87536f9290a67.png)

*Gambar 9. Image pens-web:1.0 diakses melalui 127.0.0.1:9090.*

## 5. Analisis Lapisan Image
![](img/bab2/media/51d229f65710ee46b343eb29a1d618ef036c0602.png)

*Gambar 10. Lapisan teratas pens-web:1.0 hasil docker history.*

Hanya empat lapisan teratas yang berumur 4 menit, yaitu CMD, EXPOSE, COPY, dan LABEL; seluruh lapisan di bawahnya berumur 19 bulan dan diwarisi utuh dari image dasar. Dari keempatnya, hanya COPY yang menambah data sebesar 24,6 kB, sedangkan tiga lainnya berukuran 0 B karena hanya berupa metadata. Angka 24,6 kB tersebut patut dicermati: berkas index.html hanya berisi dua baris atau sekitar 60 byte, sehingga selisihnya merupakan overhead metadata sistem berkas. Lapisan tidak pernah benar-benar gratis, sekecil apa pun isinya.

Sebagai catatan keterbatasan, pembanding yang digunakan adalah nginx:1.26 berbasis Debian, sedangkan image custom dibangun di atas varian Alpine. Selisih ukuran 279 MB berbanding 72,2 MB karena itu mencakup dua faktor sekaligus, yaitu perbedaan basis distribusi dan penambahan lapisan sendiri, bukan semata akibat instruksi pada Dockerfile.

## 6. Pembuktian Perbedaan EXPOSE dan Pemetaan Port
![](img/bab2/media/5848a82c51f6e5266c2466cde3cf5a0e3c3ac13a.png)

*Gambar 11. Container tanpa -p tidak dapat diakses meskipun EXPOSE 80 tercantum.*

Dua container dijalankan dari image yang sama persis. Container pens-app menggunakan opsi -p 9090:80 dan menampilkan kolom PORTS berisi 0.0.0.0:9090-\>80/tcp, sedangkan pens-noport dijalankan tanpa opsi tersebut dan hanya menampilkan 80/tcp tanpa panah pemetaan. Upaya akses melalui curl pada pens-noport gagal dengan pesan Could not connect to server, meskipun instruksi EXPOSE 80 tertulis pada Dockerfile yang sama.

Kesimpulannya, EXPOSE hanyalah metadata yang mendokumentasikan port aplikasi dan tidak membuka akses apa pun; yang benar-benar membentuk pemetaan dari alamat serta port host ke port container adalah opsi -p. Perbedaan pesan galat antara Could not connect to server pada kasus ini dan ERR_EMPTY_RESPONSE pada bagian 3.3 juga bersifat diagnostik: pesan pertama berarti tidak ada yang mendengarkan, pesan kedua berarti ada yang mendengarkan tetapi bukan proses yang dimaksud.

## 7. Risiko Keamanan dan Operasional
- Keanggotaan grup docker setara akses root. Anggota grup tersebut dapat menjalankan container privileged atau memasang filesystem host, sehingga grup docker bukan mekanisme least privilege.

- Publikasi port pada seluruh antarmuka. Keluaran docker ps menampilkan 0.0.0.0:8080-\>80/tcp dan \[::\]:8080-\>80/tcp, yang berarti layanan terbuka pada semua antarmuka host, bukan hanya loopback.

- Proses berjalan sebagai root di dalam container. Image nginx resmi menjalankan proses master sebagai root, sedangkan Dockerfile praktikum tidak menetapkan direktif USER.

- Identitas image hanya berupa tag. Tag bersifat dapat berpindah, sehingga nginx:1.26-alpine hari ini tidak dijamin menunjuk konten yang sama di kemudian hari.

- Menonaktifkan IPv6 sebagai solusi jaringan. Langkah tersebut menyelesaikan gejala pada lingkungan laboratorium, tetapi mengurangi kemampuan jaringan dan tidak layak diterapkan pada lingkungan produksi.

## 8. Rekomendasi untuk Lingkungan Mirip Produksi
- Mengikat publikasi port pada alamat spesifik, misalnya -p 127.0.0.1:8080:80, sesuai prinsip least exposure.

- Menetapkan direktif USER non-root pada Dockerfile serta menjalankan container dengan --read-only, --cap-drop=ALL, dan --security-opt=no-new-privileges.

- Mengikat base image pada digest, bukan tag, kemudian menjadwalkan rebuild berkala agar tetap memperoleh perbaikan keamanan.

- Menambahkan .dockerignore agar berkas rahasia dan artefak lokal tidak terkirim ke build context.

- Mengganti penonaktifan IPv6 dengan networkingMode=mirrored pada .wslconfig, atau menyediakan rute IPv6 yang benar pada lingkungan sebenarnya.

- Membatasi akses socket daemon dan menghindari pemasangan Docker socket ke dalam workload CI tanpa desain isolasi yang jelas.

Sebagai catatan reflektif, terdapat kesenjangan antara landasan teori dan langkah praktikum pada bab ini: teori menganjurkan proses non-root, pinning digest, serta penggunaan .dockerignore, sedangkan Dockerfile praktikum tidak menerapkan ketiganya. Kesenjangan tersebut dicatat di sini agar tidak terbawa sebagai kebiasaan ketika pola yang sama dipakai di luar laboratorium.

## 9. Jawaban Soal Evaluasi Mandiri
**1) Mengapa tag latest tidak dianjurkan untuk deployment yang reproducible?**

Tag merupakan nama yang dapat dipindahkan untuk menunjuk konten berbeda, sedangkan reproduksibilitas menuntut identitas konten yang tetap. Build hari ini dan bulan depan dengan tag yang sama dapat menghasilkan artefak berbeda tanpa perubahan pada Dockerfile. Identitas yang kuat diperoleh melalui digest kriptografis, sebagaimana terlihat pada keluaran penarikan hello-world yang mencantumkan digest sha256:5dd0d3e6e2559... secara eksplisit. Reproducible tidak berarti tidak pernah berubah, melainkan perubahan dilakukan secara sadar, terversi, dan dapat diverifikasi.

**2) Peran containerd dan runc dalam arsitektur Docker**

Docker daemon menerima permintaan dari client melalui API dan mengelola object seperti image, network, dan volume. Pengelolaan siklus hidup container didelegasikan kepada containerd, sedangkan pembuatan proses container sesuai OCI Runtime Specification dilakukan oleh runc sebagai low-level runtime. Pemisahan lapisan tersebut berguna untuk troubleshooting, karena kegagalan perintah dapat dilokalisasi ke konektivitas API, daemon, penarikan image, snapshot storage, runtime, atau proses aplikasi. Ketiga versi komponen ini terekam pada Gambar 1.

**3) Konsekuensi keamanan memasukkan user ke grup docker**

Docker daemon secara tradisional memiliki kewenangan tinggi pada host. Anggota grup docker dapat menjalankan container privileged maupun memasang filesystem host ke dalam container, sehingga secara praktis memperoleh kemampuan setara root tanpa melalui sudo dan tanpa jejak audit yang setara. Grup tersebut karena itu bukan penerapan least privilege. Mitigasi yang tersedia mencakup pembatasan akses socket daemon, autentikasi serta enkripsi pada API jarak jauh, dan penggunaan rootless mode dengan konsekuensi trade-off pada kontrol jaringan dan resource.

**4) Perbandingan lapisan nginx:1.26-alpine dan image custom**

Uraian lengkap disajikan pada bagian 5. Ringkasnya, image custom hanya menambahkan empat lapisan di atas image dasar, dan hanya satu di antaranya yang benar-benar membawa data. Seluruh lapisan lain digunakan bersama dengan image dasar melalui mekanisme copy-on-write, sehingga tidak diduplikasi pada penyimpanan.

**5) Kapan sebaiknya memilih VM daripada container?**

Virtual machine dipilih ketika dibutuhkan boundary isolasi berbasis hypervisor, misalnya untuk workload yang tidak saling dipercaya, kepatuhan yang mensyaratkan pemisahan kernel, sistem operasi yang berbeda dari host, atau aplikasi legacy yang bergantung pada kernel tertentu. Container berbagi kernel host sehingga boundary keamanannya tidak setara. Pada praktik modern keduanya lazim digabungkan, yaitu container dijalankan di dalam VM agar diperoleh unit deployment yang ringan sekaligus boundary infrastruktur yang lebih tegas.

## 10. Kesimpulan
Seluruh poin verifikasi Bab 2 terpenuhi: Docker Engine aktif dengan Client dan Server terdeteksi, perintah docker dapat dijalankan tanpa sudo, container Nginx dapat diakses melalui peramban, image pens-web:1.0 berhasil dibangun dan dijalankan, serta perbedaan EXPOSE dan -p dibuktikan secara empiris melalui dua container dari image yang sama. Nilai terbesar praktikum ini justru terletak pada tiga kegagalan yang muncul, karena masing-masing menuntut diagnosis berlapis dan tidak dapat diselesaikan dengan menyalin perintah.
