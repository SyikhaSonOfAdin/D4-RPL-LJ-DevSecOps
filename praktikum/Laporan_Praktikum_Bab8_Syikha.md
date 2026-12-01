**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**

Departemen Teknik Informatika dan Komputer

*Program Studi D4 Teknik Informatika (RPL Lanjut Jenjang)*

**LAPORAN PRAKTIKUM**

**BAB 8**

*Hardening Container, Secrets, Trivy, dan Private Registry*

|                       |     |                                                                                                                                        |
|-----------------------|-----|----------------------------------------------------------------------------------------------------------------------------------------|
| **Nama**              | :   | Muchamad Syikha Akmal                                                                                                                  |
| **NRP**               | :   | 3126640035                                                                                                                             |
| **Program Studi**     | :   | D4 Teknik Informatika (RPL Lanjut Jenjang)                                                                                             |
| **Mata Kuliah**       | :   | DevSecOps                                                                                                                              |
| **Lingkungan Uji**    | :   | WSL 2 Ubuntu pada Windows, Docker Engine 29.8.0, Docker Compose 5.5.1, python:3.11.16-slim (Debian 13.7), Trivy 0.74.0, registry 3.1.1 |
| **Tanggal Praktikum** | :   | 16 sampai 17 November 2026                                                                                                             |

## 1. Tujuan dan Ruang Lingkup
Praktikum ini mengamankan perjalanan sebuah image dari dibangun sampai didistribusikan. Ada empat lapisan yang masing-masing menutup celah berbeda: build (Dockerfile multi-stage dengan user non-root), runtime (Compose dengan filesystem read-only, tanpa capability, dan batas resource), pemindaian (Trivy dengan security gate), dan distribusi (private registry ber-TLS dengan autentikasi). Aplikasi yang dipakai sengaja sederhana, yaitu Flask dengan dua endpoint, karena yang diuji adalah cara mengemas dan menjalankannya. Setiap kontrol dibuktikan lewat negative test, bukan sekadar ditulis di berkas konfigurasi.

Seluruh langkah mengikuti cheatsheet Bab 8 (bab-08-cs.md), yang lebih aman daripada contoh di modul. Contoh modul menjalankan registry:2 lewat HTTP tanpa autentikasi dan memakai tag image tanpa versi, sehingga bertentangan dengan materi bab itu sendiri.

## 2. Persiapan
Seluruh pekerjaan dilakukan di ~/docker-lab/bab-8.

### 2.1 Direktori dan berkas lingkungan
![](img/bab8/media/image1.png)

*Gambar 1. Struktur direktori dibuat dengan satu perintah mkdir -p, lalu reports/.gitkeep disiapkan.*

![](img/bab8/media/image2.png)

*Gambar 2. .env.example berisi identitas registry sintetis, disalin menjadi .env dengan izin 600.*

![](img/bab8/media/image3.png)

*Gambar 3. .gitignore menahan .env, secret aktif, private key, htpasswd, arsip image, dan laporan.*

![](img/bab8/media/image4.png)

*Gambar 4. .dockerignore mencegah secret, aset registry, dan laporan ikut terkirim ke builder.*

### 2.2 Aplikasi, Dockerfile, Compose, dan skrip
![](img/bab8/media/image5.png)

*Gambar 5. requirements.txt dengan versi dipatok: Flask 3.1.3 dan gunicorn 26.1.0.*

![](img/bab8/media/image6.png)

*Gambar 6. app.py: endpoint / melaporkan UID, GID, dan keberadaan secret tanpa membuka nilainya; /health bernilai 503 bila secret hilang.*

![](img/bab8/media/image7.png)

*Gambar 7. Dockerfile awal: multi-stage, python:3.11.16-slim, user numerik 10001, HEALTHCHECK, dan gunicorn pada port 8080.*

![](img/bab8/media/image8.png)

*Gambar 8. compose.yaml: hardening runtime aplikasi (user, read_only, tmpfs, cap_drop, no-new-privileges, limit, secret) dan registry TLS.*

![](img/bab8/media/image9.png)

*Gambar 9. generate-registry-assets.sh: membuat sertifikat self-signed dan akun registry bcrypt.*

![](img/bab8/media/image10.png)

*Gambar 10. scan-image.sh: laporan Trivy, SBOM CycloneDX, scan konfigurasi dan secret, serta security gate.*

![](img/bab8/media/image11.png)

*Gambar 11. push-registry.sh: login, push, pull, dan verifikasi registry, hanya bila gate PASS.*

![](img/bab8/media/image12.png)

*Gambar 12. verify-hardening.sh: negative test terhadap identitas, filesystem, capability, secret, limit, dan registry.*

### 2.3 Secret aplikasi
Secret dibuat acak dengan openssl rand dan diberi izin 600. Keberadaannya dibuktikan tanpa membuka isinya: ls -l menunjukkan izin 600 (hanya pemilik yang dapat membaca dan menulis), dan wc -c menunjukkan 65 byte, yaitu 64 karakter heksadesimal ditambah satu baris baru.

![](img/bab8/media/image13.png)

*Gambar 13. Secret dibuat ulang, izin 600, dan panjangnya diverifikasi tanpa menampilkan nilainya.*

### 2.4 Validasi statis
Sebelum ada container yang berjalan, keempat skrip diperiksa dengan bash -n, app.py dengan py_compile, dan compose.yaml dengan docker compose config. Semuanya selesai tanpa keluaran, yang sekaligus membuktikan kelengkapan berkas yang tangkapan layarnya terpotong di atas.

![](img/bab8/media/image14.png)

*Gambar 14. Izin eksekusi skrip dan validasi statis: seluruhnya bersih.*

### 2.5 Sertifikat, akun registry, dan kepercayaan Docker
![](img/bab8/media/image15.png)

*Gambar 15. generate-registry-assets.sh: kunci RSA 3072 bit, htpasswd bcrypt, dan status PASS.*

![](img/bab8/media/image16.png)

*Gambar 16. Sertifikat self-signed (subject sama dengan issuer), berlaku 16 November 2026 sampai 16 November 2027, dengan SAN localhost dan 127.0.0.1.*

Docker Engine di WSL 2 termasuk Docker Engine native Linux, sehingga sertifikat dipasang di /etc/docker/certs.d/localhost:5000/ca.crt, bukan di jalur Docker Desktop. Docker lalu dijalankan ulang agar sertifikat dibaca.

![](img/bab8/media/image17.png)

*Gambar 17. Sertifikat registry dipasang ke trust store Docker Engine, lalu Docker dijalankan ulang.*

## 3. Runtime yang Diperkeras
Setelah penyesuaian jaringan dan kepemilikan berkas (bagian 9), kedua service berjalan dan port terpublikasi hanya pada alamat loopback.

![](img/bab8/media/image18.png)

*Gambar 18. Aplikasi dan registry berjalan; port terpetakan ke 127.0.0.1:8088 dan 127.0.0.1:5000.*

![](img/bab8/media/image19.png)

*Gambar 19. Respons aplikasi: uid dan gid bernilai 10001, secret_mounted bernilai true.*

## 4. Negative Test Hardening
verify-hardening.sh tidak memeriksa apakah sebuah opsi tertulis, melainkan mencoba melanggarnya. Menulis ke root filesystem harus ditolak, capability efektif harus nol, secret tidak boleh muncul di environment, dan registry harus menolak akses tanpa login. Kesebelas kontrol lulus.

![](img/bab8/media/image20.png)

*Gambar 20. verify-hardening.sh: 11 dari 11 kontrol PASS.*

Konfigurasi efektif juga diambil langsung dari Docker. Nilainya sesuai rancangan: CapDrop ALL, Privileged false, ReadonlyRootfs true, SecurityOpt no-new-privileges, tmpfs /tmp noexec dan nosuid sebesar 64 MB, Memory dan MemorySwap 268435456 byte (256 MiB tanpa swap tambahan), NanoCpus 500000000 (0,5 core), PidsLimit 100, dan PortBindings 127.0.0.1:8088. Mounts hanya berisi secret bertipe bind dengan ReadOnly true, tanpa docker.sock. Konfigurasi image menunjukkan User 10001:10001 tanpa secret di Env.

![](img/bab8/media/image21.png)

*Gambar 21. HostConfig container dan Config image yang disimpan sebagai bukti di folder reports.*

NetworkMode hanya mencantumkan bab-8_app-net karena Docker hanya menampilkan jaringan pertama di kolom ini; jaringan edge-net tetap terpasang. GPG_KEY pada Env image adalah ID kunci publik yang dipakai image resmi Python untuk memverifikasi unduhan, bukan secret.

## 5. Pemindaian Trivy dan Security Gate
### 5.1 Pemindaian pertama: BLOCKED
Pemindaian pertama menemukan 12 kerentanan HIGH yang sudah memiliki perbaikan, tanpa CRITICAL. Gate menolak dengan status BLOCKED. Hasil ini bukan kegagalan lab, melainkan gate yang bekerja: image yang rentan tidak boleh lolos ke registry. Status tidak diubah secara manual.

![](img/bab8/media/image22.png)

*Gambar 22. Pemindaian pertama: Debian 13.7 dengan 87 paket dan dependensi Python, berakhir BLOCKED.*

![](img/bab8/media/image23.png)

*Gambar 23. Triase paket OS: 8 temuan HIGH pada apt, libpcre2, openssl, dan zlib1g, seluruhnya sudah ditambal Debian.*

![](img/bab8/media/image24.png)

*Gambar 24. Triase paket Python: 4 temuan HIGH pada jaraco.context dan wheel, yaitu alat instalasi bawaan, bukan dependensi aplikasi.*

Tidak satu pun temuan berasal dari kode atau dependensi aplikasi; Flask dan gunicorn bersih. Seluruhnya berasal dari base image yang dibangun sebelum tambalan terbit, contoh nyata bahwa image menjadi rentan seiring waktu walaupun kodenya tidak berubah. Satu temuan juga menunjukkan pentingnya membaca hasil scanner secara kritis: judul CVE-2026-76844 pada zlib1g menyebut webpack-dev-middleware, pustaka JavaScript yang tidak berhubungan dengan zlib, yang kemungkinan besar merupakan metadata keliru di database Trivy.

### 5.2 Perbaikan image
Dockerfile diubah di dua tempat. Pada stage builder, pip, setuptools, dan wheel di virtualenv diperbarui sebelum dependensi dipasang. Pada stage runtime, paket OS ditambal dengan apt-get upgrade, daftar paket apt dihapus agar image tidak membengkak, dan alat instalasi Python sistem diperbarui. Langkah ini berada sebelum USER 10001 karena apt memerlukan root.

![](img/bab8/media/image25.png)

*Gambar 25. Dockerfile setelah perbaikan: pembaruan alat instalasi di builder serta tambalan OS dan Python sistem di runtime.*

Image dibangun ulang, diuji ulang dengan verify-hardening.sh sebagai uji regresi, lalu dipindai lagi. Temuan turun dari 12 menjadi 1: seluruh temuan OS hilang, wheel 0.48.0 tercatat bersih, dan yang tersisa adalah setuptools 70.3.0 (CVE-2025-47273, diperbaiki pada 78.1.1). Salinan ini tidak tersentuh oleh pembaruan di dua lokasi tadi; lokasinya tidak ditelusuri lebih lanjut.

![](img/bab8/media/image26.png)

*Gambar 26. Pemindaian ulang: tersisa satu temuan, setuptools 70.3.0.*

### 5.3 Pengecualian yang terdokumentasi
CVE-2025-47273 hanya dapat dieksploitasi bila setuptools dipakai mengunduh paket dari package index yang tidak tepercaya, sedangkan aplikasi tidak pernah memakai setuptools saat berjalan. Risiko ini diterima secara resmi lewat .trivyignore yang mencantumkan alasan, pemilik, dan tanggal kedaluwarsa 31 Desember 2026. Setelah tanggal itu gate kembali memblokir, sehingga risiko tidak terlupakan. Cara ini sesuai prinsip modul bahwa pengecualian yang sah memiliki owner, alasan, scope, dan tanggal kedaluwarsa.

![](img/bab8/media/image27.png)

*Gambar 27. .trivyignore berisi alasan, pemilik, batas tinjau, dan CVE dengan masa berlaku.*

![](img/bab8/media/image28.png)

*Gambar 28. Lokasi berkas pengecualian diberikan ke Trivy melalui variabel TRIVY_IGNOREFILE pada service trivy.*

Pemindaian berikutnya lulus. Baris tentang temuan yang disembunyikan membuktikan pengecualian terbaca, sedangkan temuan itu tetap tercatat di laporan lengkap trivy-image.json.

![](img/bab8/media/image29.png)

*Gambar 29. Security gate lulus; laporan, SBOM, dan checksum berhasil dibuat.*

![](img/bab8/media/image30.png)

*Gambar 30. gate-status.txt berisi PASS, dan kelima laporan lolos verifikasi checksum SHA-256.*

Checksum dibuat di akhir scan-image.sh, hanya setelah gate PASS, sehingga tidak pernah terbentuk selama gate masih BLOCKED. Checksum membuktikan bahwa laporan tidak berubah sejak dibuat, bukan bahwa laporan itu asli. Ada dua keterbatasan: gate-status.txt, berkas yang menentukan boleh tidaknya push, tidak termasuk dalam daftar checksum; dan berkas checksum disimpan di sebelah berkas yang dilindunginya, sehingga pihak yang mampu mengubah laporan juga mampu menghitung ulang checksum.

## 6. Private Registry
Akses anonim ke endpoint /v2/ ditolak dengan HTTP 401. Setelah gate lulus, push-registry.sh login, mendorong sembilan layer, menarik kembali image, lalu memverifikasi katalog dan tag. Bukti terpenting adalah digest saat push dan saat pull yang identik (sha256:c4b0b3b3...). Image yang diambil dari registry sama persis bit demi bit dengan image yang lolos gate. Kredensial dihapus kembali dengan logout di akhir skrip.

![](img/bab8/media/image31.png)

*Gambar 31. HTTP 401 untuk akses anonim, lalu push, pull, katalog, tag, dan digest terverifikasi.*

## 7. Bukti Secret Tidak Masuk Image
Riwayat seluruh layer image ditampilkan, lalu dicari kata secret secara otomatis; tidak ada yang ditemukan. Riwayat itu juga memperlihatkan perbaikan pada bagian 5.2 sebagai layer tersendiri. Pemeriksaan kedua menjalankan image tanpa Compose: berkas /run/secrets/app_secret dan direktori /secrets tidak ada, sehingga secret hanya hadir saat container dijalankan dengan Compose.

![](img/bab8/media/image32.png)

*Gambar 32. docker history: tidak ada jejak secret di seluruh layer image.*

![](img/bab8/media/image33.png)

*Gambar 33. Image dijalankan tanpa Compose: berkas secret tidak ada di dalam image.*

Hasil ini membuktikan berkas secret tidak tersimpan di image, tetapi belum membuktikan seluruh riwayat build bebas secret. Pembuktian itu tetap memerlukan laporan secret scanner (trivy-secret.txt) dan audit build context.

## 8. Rekapitulasi Hasil Pengujian
| **Kontrol**                                  | **Status**                    | **Bukti**           |
|----------------------------------------------|-------------------------------|---------------------|
| Validasi statis skrip, aplikasi, dan Compose | Terpenuhi                     | Gambar 14           |
| Sertifikat TLS dengan SAN localhost          | Terpenuhi                     | Gambar 16           |
| User non-root (UID 10001)                    | Terpenuhi                     | Gambar 19 dan 20    |
| Root filesystem read-only, tmpfs terkontrol  | Terpenuhi                     | Gambar 20           |
| Capability nol dan NoNewPrivs                | Terpenuhi                     | Gambar 20           |
| Secret sebagai file, tidak di environment    | Terpenuhi                     | Gambar 20           |
| Tanpa Docker socket                          | Terpenuhi                     | Gambar 20 dan 21    |
| Limit memori, CPU, PID, dan swap             | Terpenuhi                     | Gambar 21           |
| Healthcheck                                  | Terpenuhi                     | Gambar 20           |
| Scan lengkap, SBOM, dan checksum             | Terpenuhi                     | Gambar 29 dan 30    |
| Security gate                                | Terpenuhi dengan pengecualian | Gambar 27 sampai 30 |
| Registry menolak akses anonim (401)          | Terpenuhi                     | Gambar 31           |
| Push, pull, katalog, tag, dan digest         | Terpenuhi                     | Gambar 31           |
| Secret tidak masuk image                     | Terpenuhi                     | Gambar 32 dan 33    |

## 9. Masalah yang Ditemui dan Diagnosisnya
Seluruh langkah mengikuti cheatsheet apa adanya, tetapi empat masalah tetap muncul. Polanya sama: setiap kontrol keamanan benar bila berdiri sendiri, tetapi bertabrakan bila digabung. Cheatsheet sendiri menyatakan bahwa hardening yang membuat fungsi sah gagal bukan konfigurasi yang selesai.

### 9.1 Port tidak terpublikasi pada jaringan internal
Gejala: curl ke 127.0.0.1:8088 gagal tersambung, padahal ports tertulis di compose.yaml. Diagnosis: kolom PORTS hanya menampilkan 8080/tcp tanpa pemetaan ke host. Jaringan app-net dan registry-net bertanda internal: true, dan Docker diam-diam mengabaikan publikasi port bagi container yang hanya tersambung ke jaringan internal, karena jaringan itu memang tidak punya jalur ke host.

![](img/bab8/media/image34.png)

*Gambar 34. Gejala: PORTS hanya 8080/tcp, curl gagal tersambung, dan registry dalam kondisi Restarting (bagian 9.2).*

Perbaikan: jaringan edge-net yang tidak internal ditambahkan. Percobaan pertama belum berhasil karena edge-net baru didefinisikan di bagian networks tingkat atas, sedangkan Compose tidak membuat jaringan yang tidak dipakai service mana pun.

![](img/bab8/media/image35.png)

*Gambar 35. edge-net baru tertulis di bagian networks tingkat atas.*

![](img/bab8/media/image36.png)

*Gambar 36. edge-net tidak dibuat dan PORTS masih tanpa pemetaan; registry sudah berjalan setelah perbaikan 9.2.*

![](img/bab8/media/image37.png)

*Gambar 37. edge-net ditambahkan pada daftar networks milik service app dan registry.*

Setelah itu edge-net dibuat dan port terpublikasi (Gambar 18). Konsekuensinya, container kini juga memiliki jalur keluar ke internet melalui edge-net, sehingga ada pertukaran antara isolasi jaringan dan akses dari host.

### 9.2 Registry gagal membaca htpasswd
Gejala: registry terus dijalankan ulang (Restarting). Diagnosis: log menunjukkan panic dengan pesan open /auth/htpasswd: permission denied. Berkas htpasswd dan domain.key berizin 600 dan dimiliki user host (UID 1000). Registry berjalan sebagai root di dalam container, tetapi cap_drop: ALL mencabut CAP_DAC_OVERRIDE, yaitu kemampuan root membaca berkas milik pengguna lain. Perbaikan: kepemilikan kedua berkas dipindahkan ke root dengan izin tetap 600, sehingga root membacanya sebagai pemilik tanpa memerlukan capability apa pun. chmod 644 dan cap_add DAC_OVERRIDE sengaja tidak dipakai karena keduanya melemahkan hardening.

![](img/bab8/media/image38.png)

*Gambar 38. Log registry: permission denied pada /auth/htpasswd, lalu kepemilikan berkas dipindahkan ke root.*

### 9.3 Secret tidak dapat dibaca aplikasi
Gejala: verify-hardening.sh berhenti pada FAIL Secret tidak dapat dibaca aplikasi. Diagnosis: secret Compose tanpa Swarm berupa bind mount yang membawa pemilik dan izin dari host (1000:1000, izin 600), sedangkan aplikasi berjalan sebagai UID 10001. Perbaikan: kepemilikan secret dipindahkan ke 10001:10001 dengan izin tetap 600, dan tidak perlu menjalankan ulang container karena bind mount langsung melihat pemilik baru.

![](img/bab8/media/image39.png)

*Gambar 39. verify-hardening.sh berhenti pada pemeriksaan secret.*

![](img/bab8/media/image40.png)

*Gambar 40. Pemilik secret di dalam container 1000:1000, dipindahkan ke 10001:10001, lalu terbukti dapat dibaca.*

Temuan penting: sebelum perbaikan, aplikasi tetap melaporkan secret_mounted true (Gambar 19 diambil dalam kondisi yang sama). Fungsi is_file() di app.py hanya memeriksa keberadaan berkas, bukan kemampuan membacanya, sedangkan verify-hardening.sh memakai test -r yang lebih ketat. Negative test menangkap celah yang tidak terlihat dari indikator aplikasi.

### 9.4 Trivy kehabisan ruang sementara
Gejala: unduhan database kerentanan (134 MiB) gagal dengan pesan no space left on device. Diagnosis: yang penuh bukan disk laptop, melainkan /tmp di container Trivy. Service trivy bersifat read_only dengan satu-satunya lokasi tulis berupa tmpfs 64 MB. Memperbesar tmpfs menjadi 256 MB juga gagal: unduhan selesai 100 persen, tetapi pustaka pengunduh membuat salinan kedua di /tmp sebelum diekstrak.

![](img/bab8/media/image41.png)

*Gambar 41. Unduhan database terhenti di sekitar 47 persen karena tmpfs 64 MB penuh.*

![](img/bab8/media/image42.png)

*Gambar 42. tmpfs service trivy diperbesar menjadi 256 MB.*

![](img/bab8/media/image43.png)

*Gambar 43. Unduhan selesai 100 persen, tetapi gagal saat menulis salinan kedua.*

Perbaikan: berkas sementara Trivy dipindahkan ke volume trivy-cache yang berada di disk, melalui variabel TMPDIR=/root/.cache. Cara ini tidak menebak ukuran, tidak memakai RAM, dan tidak mengurangi read_only maupun tmpfs, karena Trivy menulis ke volume yang memang disediakan untuknya.

![](img/bab8/media/image44.png)

*Gambar 44. TMPDIR diarahkan ke volume trivy-cache, lalu pemindaian berjalan penuh.*

## 10. Risiko Keamanan dan Operasional
- Secret sempat ditampilkan ke layar dengan cat saat persiapan, sehingga terekam di tangkapan layar. Secret lalu dibuat ulang, dan keberadaannya dibuktikan cukup dengan ls -l dan wc -c. Pelajarannya: izin 600 melindungi berkas, tetapi tidak dapat menarik kembali nilai yang sudah tampil di layar.

- Registry memakai sertifikat self-signed dan autentikasi basic htpasswd. Setiap akun memiliki akses ke seluruh repository, tanpa otorisasi per repository.

- Penambahan edge-net memberi container jalur keluar ke internet, sehingga isolasi jaringan internal tidak lagi utuh.

- apt-get upgrade di Dockerfile membuat hasil build kurang dapat direproduksi, karena paket yang terpasang bergantung pada hari build dijalankan.

- Pengecualian CVE adalah risiko yang diterima secara sadar. Bila tanggal kedaluwarsa diabaikan dan pengecualian diperpanjang tanpa tinjauan, gate kehilangan maknanya.

- gate-status.txt tidak dilindungi checksum maupun tanda tangan. Perlindungannya hanya berupa disiplin untuk tidak mengubahnya secara manual.

- Arsip image pens-web-1.0.tar dan laporan di folder reports memuat informasi sensitif tentang isi image, sehingga dikecualikan dari repository dan harus dilindungi.

- Keanggotaan grup docker setara dengan akses administratif ke host, sehingga praktikum ini hanya layak dijalankan di laptop lab.

## 11. Rekomendasi untuk Lingkungan Mirip Produksi
- Patok base image berdasarkan digest dan bangun ulang secara terjadwal setiap ada tambalan, sebagai pengganti apt-get upgrade di Dockerfile.

- Kurangi isi image runtime: hapus pip, setuptools, dan wheel yang tidak dipakai saat berjalan, atau gunakan base image distroless. Temuan setuptools pada laporan ini tidak akan ada bila alat itu tidak ikut dikemas.

- Tandatangani image dan sertakan provenance (misalnya dengan cosign), dan verifikasi tanda tangan sebelum deploy.

- Gunakan registry dengan otorisasi per repository dan pemindaian bawaan, serta sertifikat dari CA tepercaya.

- Simpan secret di secret manager atau secret Swarm dan Kubernetes yang mendukung pengaturan pemilik dan izin, sebagai pengganti bind mount dengan chown manual.

- Batasi jalur keluar container dengan aturan egress yang eksplisit, bukan jaringan terbuka seperti edge-net.

- Masukkan gate-status.txt ke daftar checksum, dan simpan checksum serta tanda tangan di luar mesin build, misalnya di log pipeline CI.

## 12. Jawaban Soal Evaluasi Mandiri
- Mengapa root di container tetap berbahaya? Container berbagi kernel dengan host. Bila ada celah escape, mount yang terlalu luas, atau capability berlebih, root di container dapat menjadi root di host. Karena itu aplikasi pada praktikum ini berjalan sebagai UID 10001 dengan capability nol (Gambar 20).

- Kelemahan secret di environment variable? Nilainya terlihat lewat docker inspect dan /proc, diwariskan ke proses anak, dan mudah ikut tercetak ke log atau laporan kesalahan. verify-hardening.sh memastikan secret tidak muncul di environment (Gambar 20).

- Kapan CVE harus segera diperbaiki? Ditimbang dari ketersediaan perbaikan, keterjangkauan jalur rentan, ketersediaan exploit, eksposur layanan, dan kontrol kompensasi. Pada praktikum ini, sebelas temuan diperbaiki karena tambalannya tersedia, sedangkan setuptools diterima sementara karena jalur rentannya tidak dipakai, dengan masa berlaku yang jelas (Gambar 27).

- Registry biasa dibandingkan registry dengan gate? Registry biasa menerima image apa pun dari pemilik kredensial. Dengan gate, hanya image yang lulus pemindaian yang dipromosikan. Pada lab ini gate berada di skrip push, bukan di registry, sehingga registry tetap menerima push langsung dari siapa pun yang memiliki kredensial.

- Mengapa Docker socket setara akses administratif? Socket adalah pintu ke API daemon Docker yang berjalan sebagai root. Siapa pun yang dapat mengaksesnya dapat membuat container privileged yang memasang seluruh filesystem host. Karena itu container aplikasi tidak memasang socket (Gambar 20), dan Trivy memindai arsip image alih-alih memakai socket.

## 13. Keterbatasan Pengujian
- Lokasi salinan setuptools 70.3.0 tidak ditelusuri; risikonya diterima lewat pengecualian.

- Docker Bench for Security dan uji batas PID dengan percobaan membuat lebih dari 100 proses belum dijalankan.

- Berkas contoh secrets/app_secret.txt.example tidak dibuat, dan cleanup belum dijalankan saat laporan disusun.

- Setiap pengujian dijalankan satu kali. Pada WSL 2, limit resource berlaku terhadap mesin virtual Linux, bukan seluruh resource Windows.

## 14. Kesimpulan
Image pens-web:1.0 berhasil dibangun dengan user non-root dan dijalankan dengan runtime yang diperkeras, dan kesebelas kontrol terbukti lewat negative test. Security gate bekerja sesuai rancangan: menolak image dengan 12 kerentanan HIGH, lalu meloloskannya setelah sebelas temuan diperbaiki dan satu temuan diterima dengan pengecualian yang terdokumentasi. Image yang sama persis kemudian didistribusikan melalui registry ber-TLS dengan autentikasi, dan secret terbukti tidak tersimpan di dalam image. Empat masalah selama praktikum menunjukkan bahwa kontrol keamanan perlu diuji bersama-sama pada platform yang dipakai, dan bahwa perbaikannya harus menjaga fungsi tanpa melemahkan hardening.
