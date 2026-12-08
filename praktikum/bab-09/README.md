**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**

Departemen Teknik Informatika dan Komputer

*Program Studi D4 Teknik Informatika (RPL Lanjut Jenjang)*

**LAPORAN PRAKTIKUM**

**BAB 9**

*Identity and Access Management dengan Keycloak, OIDC, dan RBAC*

|                       |     |                                                                                                                                                                            |
|-----------------------|-----|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Nama**              | :   | Muchamad Syikha Akmal                                                                                                                                                      |
| **NRP**               | :   | 3126640035                                                                                                                                                                 |
| **Program Studi**     | :   | D4 Teknik Informatika (RPL Lanjut Jenjang)                                                                                                                                 |
| **Mata Kuliah**       | :   | DevSecOps                                                                                                                                                                  |
| **Lingkungan Uji**    | :   | WSL 2 Ubuntu pada Windows, Docker Engine dan Docker Compose v2, Keycloak 26.7.2, postgres:17.11-alpine3.24, python:3.11.16-slim, Flask 3.1.3, Authlib 1.7.2, Google Chrome |
| **Tanggal Praktikum** | :   | 8 Desember 2026                                                                                                                                                            |

## 1. Tujuan dan Ruang Lingkup

Praktikum ini memusatkan autentikasi dan otorisasi aplikasi pada satu penyedia identitas, yaitu Keycloak. Aplikasi Flask tidak lagi menyimpan atau memeriksa password. Aplikasi hanya mengarahkan user ke Keycloak, menerima token yang ditandatangani, lalu menegakkan hak akses per endpoint berdasarkan role di dalam token. Stack terdiri atas tiga service: PostgreSQL sebagai basis data Keycloak, Keycloak 26.7.2, dan aplikasi Flask yang diperkeras.

Keberhasilan tidak diukur dari login yang berhasil saja. Yang dibuktikan adalah penolakan yang konsisten: redirect URI asing ditolak, permintaan tanpa PKCE ditolak, password grant ditolak, user tanpa role admin ditolak, dan basis data tidak dapat dijangkau dari host. Seluruh langkah mengikuti cheatsheet Bab 9 (bab-09-cs.md). Selama praktikum ditemukan empat masalah, dan tiga di antaranya berasal dari cheatsheet itu sendiri. Keempatnya dicatat apa adanya beserta penelusuran dan perbaikannya.

## 2. Konsep Singkat

### 2.1 Realm

Realm adalah domain identitas yang terisolasi di dalam Keycloak. Setiap realm memiliki user, role, client (aplikasi terdaftar), sesi, dan kunci penandatangan token sendiri. Realm master dipakai khusus untuk administrasi Keycloak, sedangkan aplikasi lab memakai realm devsecops-lab. User di satu realm tidak dikenal oleh realm lain.

### 2.2 Alur Authorization Code dengan PKCE

Alur login yang dipakai aplikasi adalah sebagai berikut:

- User membuka aplikasi. Karena belum ada sesi, aplikasi mengarahkan browser ke Keycloak dengan membawa client_id, redirect_uri, state, nonce, dan code_challenge (PKCE S256).

- User mengetik password di halaman Keycloak, bukan di aplikasi. Aplikasi tidak pernah menerima password.

- Bila password benar, Keycloak mengembalikan browser ke /callback dengan sebuah authorization code yang sekali pakai dan berumur sangat pendek.

- Aplikasi menukar code itu dengan token langsung ke Keycloak (back-channel), dengan menyertakan client_secret dan code_verifier. Code yang tercegat di browser tidak dapat ditukar oleh penyerang karena ia tidak memiliki keduanya.

- Aplikasi memverifikasi tanda tangan, issuer, audience, dan masa berlaku token, lalu memutuskan 200 atau 403 berdasarkan role.

### 2.3 Pembagian tanggung jawab

Keycloak memiliki basis data sendiri yang menyimpan user beserta password dalam bentuk hash, role, pemberian role ke user, konfigurasi client, sesi SSO, dan kunci penandatangan. Keycloak hanya menerbitkan identitas dan role. Penegakan hak akses tetap dilakukan aplikasi, dalam lab ini melalui dekorator require_role.

| **Komponen**   | **Tanggung jawab**                                                                 |
|----------------|------------------------------------------------------------------------------------|
| Keycloak       | Autentikasi, penyimpanan user dan role, penerbitan token bertanda tangan, sesi SSO |
| PostgreSQL     | Penyimpanan persisten seluruh data Keycloak; tidak dipublikasikan ke host          |
| Aplikasi Flask | Memulai login, memverifikasi token, menegakkan role per endpoint (otorisasi)       |

## 3. Persiapan

Seluruh pekerjaan dilakukan di ~/docker-lab/bab-09 dengan subdirektori app, realm, scripts, dan reports.

![](img/10e521191a26f265e132b1f9e6ae6afba7474864.png)

*Gambar 1. Direktori lab dibuat, posisi kerja dipastikan, dan tidak ada container lain yang berjalan.*

![](img/606bbde959aeb9678897ec59c196a9b967656b11.png)

*Gambar 2. .gitignore menahan .env dan isi reports agar kredensial dan evidence tidak ikut ter-commit; reports/.gitkeep menjaga folder tetap ada.*

![](img/e7e8f6651ad01bf0cd6a48c7a0bde24d815812e5.png)

*Gambar 3. .dockerignore mencegah .env, reports, dan berkas lain yang tidak perlu ikut terkirim ke builder image.*

Sebelumnya berkas .env sempat dibuat manual dengan nano. Padahal generate-env.sh sengaja menolak menimpa .env yang sudah ada, sehingga berkas itu dipindahkan menjadi .env.example. Dengan begitu skrip dapat membuat .env baru berisi secret acak.

![](img/c3450b67d236ab122effbd32368d5c391d982a5e.png)

*Gambar 4. Berkas .env buatan manual dipindahkan menjadi .env.example (izin 600) agar generate-env.sh dapat membuat .env baru.*

## 4. Berkas Lab

![](img/529f811185fea4889fd6bf85799d6bc42070f906.png)

*Gambar 5. Realm devsecops-lab: brute force protection aktif, role viewer dan admin, client flask-app bersifat confidential, hanya Standard Flow, Direct Access Grant mati, redirect URI eksak, dan PKCE S256.*

![](img/b185f256e88c6b75b0c381613e8d95543fc1977a.png)

*Gambar 6. requirements.txt dan app.py: Authlib mendaftarkan Keycloak melalui discovery, dengan scope openid profile email roles dan code challenge S256; cookie sesi HttpOnly dan SameSite Lax.*

![](img/224594f2783b93fce4566f19a73b2aefbba6f984.png)

*Gambar 7. Dockerfile multi-stage: dependensi dipasang di stage builder, runtime berjalan sebagai UID 10001 tanpa shell login, dilengkapi HEALTHCHECK ke /healthz.*

![](img/270d052a6f28073149fbb55837cd9d29c0360a93.png)

*Gambar 8. compose.yaml: service db dengan seluruh capability dibuang kecuali yang diperlukan PostgreSQL, serta Keycloak yang mengimpor realm saat start.*

![](img/b8930c0691f0bd38d2e02bc94d1ed9ed356504fb.png)

*Gambar 9. generate-env.sh: menolak menimpa .env, membuat secret acak 24 byte heksadesimal dengan openssl, lalu mengatur izin 600.*

![](img/8634422553b31d07115df77690a7300e4a2aef02.png)

*Gambar 10. validate-lab.sh: memeriksa kebijakan realm (client, redirect, PKCE, role, pemetaan user) serta hardening Dockerfile dan Compose secara statis.*

![](img/661da86ea68bf865686199f2d1edda04dc5fb5fb.png)

*Gambar 11. negative-tests.sh: menguji akses tanpa sesi, redirect URI tidak terdaftar, permintaan tanpa PKCE, dan password grant.*

![](img/69d0fb87225e27d48b4349a20a750d8ea011e49d.png)

*Gambar 12. collect-evidence.sh: mengumpulkan status, log, discovery, dan checksum, lalu gagal bila client secret ditemukan di dalam reports.*

## 5. Secret dan Validasi Statis

Secret dibuat oleh skrip dan dibuktikan keberadaannya tanpa membuka nilainya. Perintah sed mengganti setiap nilai dengan REDACTED sehingga hanya nama variabel yang tampil.

![](img/87090b9624a74864402d436765b38ef42766473c.png)

*Gambar 13. generate-env.sh berhasil, .env berizin 600, dan isinya ditampilkan dalam bentuk tersensor.*

![](img/5623650ec1dd3ace28526cd047338392ea84c7c7.png)

*Gambar 14. validate-lab.sh PASS, lalu daftar service dan image hasil interpolasi Compose diperiksa.*

## 6. Menjalankan Stack

Perintah pull gagal untuk image devsecops-bab09-flask:1.0. Hal ini wajar karena image tersebut dibuat sendiri dari Dockerfile dan tidak ada di registry mana pun. Image publik tetap berhasil ditarik, lalu image aplikasi dibangun dengan build.

![](img/94407b41b190d0eb48218283746e3823c944941a.png)

*Gambar 15. Pull gagal hanya untuk image lokal; image aplikasi kemudian dibangun dengan sukses.*

![](img/7b431639d52c52701ab271d364b5a97f64650bfe.png)

*Gambar 16. Stack dijalankan dan log Keycloak menyatakan realm devsecops-lab berhasil diimpor. Kolom PORTS hanya berisi 5000/tcp, 8080/tcp, dan 9000/tcp tanpa pemetaan ke host.*

## 7. Masalah 1: Port Tidak Terpublikasi

### 7.1 Gejala dan penelusuran

Untuk menunggu Keycloak siap, dijalankan loop yang memanggil endpoint health/ready di port 9000 setiap tiga detik. Loop tidak pernah selesai, padahal log Keycloak sudah menyatakan server berjalan. Karena curl dijalankan dalam mode senyap, kegagalan tidak menampilkan pesan apa pun dan terminal hanya diam. Loop dihentikan dengan Ctrl+C dan dicoba ulang dengan hasil yang sama.

![](img/88b0057f38ae09084faacf4b0f781c26fdda9eb6.png)

*Gambar 17. Loop penunggu Keycloak tidak pernah selesai dan dihentikan dua kali dengan Ctrl+C.*

Penelusuran kembali ke keluaran docker compose ps (Gambar 16) menunjukkan kolom PORTS tidak memuat pemetaan 127.0.0.1 ke port container. Artinya port tidak dipublikasikan ke host. Penelusuran ulang compose.yaml menemukan penyebabnya: ketiga service hanya terhubung ke jaringan iam-net yang bernilai internal: true. Docker mengabaikan konfigurasi ports pada jaringan internal tanpa peringatan apa pun. Masalah ini identik dengan yang ditemukan pada Bab 8.

### 7.2 Pertimbangan solusi

Cara paling singkat adalah menghapus internal: true. Cara ini ditolak. Port binding hanya mengatur arah masuk, sehingga tanpa ports pun basis data tetap tidak dapat dijangkau dari luar. Sebaliknya, internal mengatur arah keluar: tanpa internal, Docker memberi jaringan gateway dan NAT sehingga setiap container, termasuk db, dapat memulai koneksi ke internet. Bila ada container yang berhasil dibobol, isi basis data identitas dapat dikirim keluar.

| **Pilihan**     | **Port ke host** | **db ke internet** | **Prinsip**                         |
|-----------------|------------------|--------------------|-------------------------------------|
| Hapus internal  | Berfungsi        | Bisa               | Semua container mendapat akses sama |
| Tambah edge-net | Berfungsi        | Tidak bisa         | Hanya yang perlu diberi akses       |

Solusi yang dipilih adalah jaringan kedua bernama edge-net yang tidak bersifat internal, hanya untuk keycloak dan app. Service db tetap hanya berada di iam-net. Pada service keycloak, edge-net ditulis dalam format map karena bagian networks-nya memuat aliases, sedangkan pada app ditulis dalam format daftar.

![](img/ae1231d4cd0bba46457dd51db7d80a0b5d09bcdf.png)

*Gambar 18. Perubahan compose.yaml: edge-net ditambahkan pada keycloak (baris 65), app (baris 87), dan deklarasi jaringan (baris 101).*

![](img/1d81d8004091a8c867594a7c170b9dc31c377917.png)

*Gambar 19. Setelah up ulang, jaringan edge-net dibuat dan port terpetakan ke 127.0.0.1:5000, 8080, dan 9000, sedangkan db tetap tanpa pemetaan.*

Port 8443 tetap tampil karena dideklarasikan dengan EXPOSE di image Keycloak. EXPOSE hanya bersifat dokumentasi dan tidak membuka port ke host. Port 8080 melayani HTTP (halaman login, admin console, endpoint OIDC), 8443 untuk HTTPS, dan 9000 untuk management (health dan metrics). Port management sengaja dipisah agar informasi operasional tidak ikut terbuka bersama halaman login.

## 8. Masalah 2: Aplikasi Gagal Boot

Setelah port terbuka, container app justru berstatus Restarting. Log menunjukkan ModuleNotFoundError karena pustaka requests tidak ada. Integrasi Flask milik Authlib mengimpor modul requests_client yang membutuhkan requests, tetapi Authlib memperlakukannya sebagai dependensi opsional sehingga tidak ikut terpasang. Daftar dependensi di cheatsheet hanya memuat Flask, Authlib, dan gunicorn. Masalah ini sebenarnya sudah ada sejak awal, hanya tertutup oleh masalah port.

![](img/d55663cdb92c0ab8c3fcabcc10d495f6cc76b679.png)

*Gambar 20. Container app terus restart karena gunicorn gagal memuat app.py: modul requests tidak ditemukan.*

![](img/d7fe5676f75aca681f7bb2daacc32db78135f321.png)

*Gambar 21. requests==2.32.5 ditambahkan ke requirements.txt.*

![](img/6c315aeb68aedb89941f03e34b14ac435960eb36.png)

*Gambar 22. Image aplikasi dibangun ulang dan container app berjalan kembali.*

Masalah ini lolos dari validate-lab.sh karena py_compile hanya memeriksa sintaks, bukan ketersediaan modul yang diimpor. Validasi yang lebih kuat adalah menjalankan impor di dalam image hasil build, sehingga dependensi yang hilang ketahuan sebelum container dijalankan.

## 9. Verifikasi Layanan dan Login Pertama

![](img/aab55822c67ef4788c617255d23b125c8f5ff08c.png)

*Gambar 23. Loop penunggu kini selesai seketika, /healthz bernilai UP, dan dokumen discovery menunjukkan issuer serta seluruh endpoint OIDC realm devsecops-lab.*

![](img/03cab6ad96e032aba753a87f302cce0c405b2fd6.png)

*Gambar 24. Halaman aplikasi sebelum login: belum ada sesi lokal.*

![](img/4201740a4116928516388b93bbd07d4fc0e39e93.png)

*Gambar 25. Login mahasiswa1 berhasil, tetapi daftar roles kosong.*

![](img/8d7b402d62549e9069bbc110974bb4a5de3a50fa.png)

*Gambar 26. Akses /admin oleh mahasiswa1 ditolak dengan 403. Hasilnya benar, tetapi karena roles kosong, /viewer pun akan ditolak.*

## 10. Masalah 3: Negative Test PKCE

Negative test pertama menghasilkan satu kegagalan: permintaan tanpa PKCE menghasilkan HTTP 302, sedangkan skrip mengharapkan 400.

![](img/6f22914dad86a3f10a5a2dc0dc9db4c381d03ef0.png)

*Gambar 27. Empat tes lulus, satu tes PKCE dinyatakan gagal karena status 302.*

Penolakan sebenarnya terjadi, hanya disampaikan dengan cara berbeda. Menurut RFC 6749 bagian 4.1.2.1, bila redirect URI tidak sah, server otorisasi tidak boleh mengarahkan ke alamat tersebut dan harus menampilkan halaman error (400), seperti pada tes redirect URI asing. Bila redirect URI sah tetapi permintaannya salah, server mengembalikan browser ke aplikasi dengan parameter error. Lokasi redirect diperiksa untuk membuktikannya.

![](img/c99992e86439cb5db99c835d4a745f0188f3d9b1.png)

*Gambar 28. Redirect mengarah ke /callback dengan error=invalid_request dan pesan Missing parameter: code_challenge_method. PKCE memang diwajibkan.*

![](img/169a3116c31e0c6f10db49a863ffa5ef63ba51a8.png)

*Gambar 29. Blok uji PKCE diubah agar memeriksa lokasi redirect yang memuat error=invalid_request, bukan kode status.*

## 11. Masalah 4: Roles Kosong

app.py membaca role dari klaim realm_access di dalam ID token (userinfo hasil Authlib). Pemeriksaan di admin console menunjukkan bahwa mapper realm roles pada client scope roles hanya mengisi access token, sedangkan opsi Add to ID token dalam keadaan Off. Jadi Keycloak sudah menerbitkan role, tetapi menaruhnya di token yang tidak dibaca aplikasi.

![](img/0a36804b319e23e0a696efcd2f3470f2340224a3.png)

*Gambar 30. Login ke admin console sebagai kcadmin pada realm master.*

![](img/cb362a2ea3cb79ba59e7e8fb42048ba9e3a9f000.png)

*Gambar 31. Client scope roles di realm devsecops-lab, yang deskripsinya menyebut penambahan role ke access token.*

![](img/159d29c7a3df230250abf563797e44b115694d03.png)

*Gambar 32. Daftar mapper pada client scope roles: audience resolve, client roles, dan realm roles.*

![](img/2efc281c4dc60b12ec4266dbba2b13b5d1e34d94.png)

*Gambar 33. Mapper realm roles dengan klaim realm_access.roles: Add to access token On, tetapi Add to ID token Off. Inilah akar masalahnya.*

![](img/b27178c690d01274872c08b2e96bbe9bf25ba465.png)

*Gambar 34. Opsi Add to ID token diubah menjadi On.*

![](img/bec6ef9b4fadb7a3ffe0a4737863e3df1cd6ed07.png)

*Gambar 35. Setelah logout SSO dan login ulang, roles mahasiswa1 berisi viewer.*

![](img/75d72808e3517ea773dc68c06f35378c9dc7c1ee.png)

*Gambar 36. Akses /viewer oleh mahasiswa1 diterima.*

Perbaikan lewat admin console ini tidak tersimpan di kode. Bila volume dihapus dan realm diimpor ulang, roles akan kosong kembali. Perbaikan permanen adalah mendefinisikan protocol mapper realm roles dengan opsi ID token aktif langsung di berkas realm JSON.

## 12. Pengujian RBAC Lengkap

![](img/b0b40f66ee0bf86d0d37880dccef3c7c82dc492a.png)

*Gambar 37. Login adminlab: roles berisi admin dan viewer.*

![](img/d5e1442a40ab71b2b75088ee091723fa1bf15d01.png)

*Gambar 38. Akses /admin oleh adminlab diterima.*

![](img/531046f1f24f135cb595f22a9441159031dab310.png)

*Gambar 39. Akses /viewer oleh adminlab diterima.*

Matriks hak akses yang terbukti:

| **User**   | **Roles**     | **/viewer**  | **/admin**   |
|------------|---------------|--------------|--------------|
| Tanpa sesi |               | 302 ke login | 302 ke login |
| mahasiswa1 | viewer        | 200          | 403          |
| adminlab   | admin, viewer | 200          | 200          |

![](img/e1e2078fa630e86a5e66955ca465aa68ed4eb2a2.png)

*Gambar 40. Negative test setelah perbaikan skrip: kelima tes lulus dan jumlah kegagalan 0.*

## 13. Hardening dan Persistensi

![](img/9bd13262453d2ff95ee07e419da7a300a4ad8652.png)

*Gambar 41. Container app berjalan sebagai UID 10001, root filesystem read-only, seluruh capability dibuang, batas 100 PID dan 256 MiB memori; penulisan ke / gagal sedangkan /tmp tetap dapat ditulis. Basis data memuat dua realm (master dan devsecops-lab), lalu Keycloak di-restart.*

![](img/dbf657cd4d04c3b8a25586af3d1d1e2798e23276.png)

*Gambar 42. Setelah restart, dokumen discovery realm devsecops-lab tetap tersedia karena realm tersimpan di PostgreSQL, bukan di memori container.*

## 14. Evidence dan Cleanup

![](img/7b89b69652f383f49f73dfe75f4797f53aae6971.png)

*Gambar 43. collect-evidence.sh PASS: tidak ada client secret di folder reports, lalu manifest SHA-256 seluruh evidence dibuat.*

![](img/40fc23b40661f924957b75ca91077e573498bd2e.png)

*Gambar 44. Container, kedua jaringan, volume basis data Keycloak, dan image aplikasi dihapus.*

## 15. Tabel Verifikasi

| **Kode** | **Kontrol**                     | **Hasil**   | **Bukti**                                                        |
|----------|---------------------------------|-------------|------------------------------------------------------------------|
| IAM-01   | PostgreSQL tanpa port host      | PASS        | db hanya 5432/tcp (Gambar 19)                                    |
| IAM-02   | Keycloak dan app hanya loopback | PASS        | 127.0.0.1 (Gambar 19)                                            |
| IAM-03   | Realm terimpor                  | PASS        | Log import (Gambar 16)                                           |
| IAM-04   | Redirect URI eksak              | PASS        | HTTP 400 (Gambar 40)                                             |
| IAM-05   | PKCE S256 diwajibkan            | PASS        | error=invalid_request (Gambar 28)                                |
| IAM-06   | Direct Access Grant mati        | PASS        | Ditolak (Gambar 40)                                              |
| IAM-07   | State dan nonce diverifikasi    | Tidak diuji | Callback rusak belum dicoba                                      |
| IAM-08   | Viewer dapat membaca            | PASS        | 200 (Gambar 36)                                                  |
| IAM-09   | Viewer bukan admin              | PASS        | 403 (Gambar 26)                                                  |
| IAM-10   | Admin mendapat akses minimum    | PASS        | 200 dan 200 (Gambar 38, 39)                                      |
| IAM-11   | Token tidak menjadi evidence    | PASS        | Pemeriksaan secret (Gambar 43)                                   |
| IAM-12   | Aplikasi diperkeras             | PASS        | id dan inspect (Gambar 41)                                       |
| IAM-13   | State persisten                 | PASS        | Discovery setelah restart (Gambar 42)                            |
| IAM-14   | Logout dipahami                 | Sebagian    | Logout SSO dipakai, perbandingan dengan logout lokal belum diuji |

## 16. Analisis dan Rekomendasi

- Tiga dari empat masalah berasal dari cheatsheet: jaringan internal yang mematikan port, dependensi requests yang hilang, dan mapper role yang tidak mengisi ID token. Validasi statis lolos untuk ketiganya karena hanya memeriksa penulisan, bukan perilaku saat berjalan.

- Negative test harus memahami standar yang diuji. Ekspektasi 400 untuk PKCE keliru menurut RFC 6749; pemeriksaan yang benar adalah keberadaan parameter error pada redirect.

- Pasang mapper realm roles dengan opsi ID token langsung di realm JSON, atau ubah aplikasi agar memverifikasi dan membaca access token, sehingga perbaikan tidak hilang saat realm diimpor ulang.

- Tambahkan uji impor di dalam image (misalnya menjalankan python untuk mengimpor app) ke validate-lab.sh agar dependensi yang hilang ketahuan saat build.

- Loop penunggu sebaiknya diberi batas percobaan agar tidak menunggu tanpa akhir bila layanan tidak pernah siap.

- Untuk produksi: ganti start-dev dan HTTP dengan HTTPS melalui reverse proxy TLS, ganti admin sementara kcadmin dengan akun admin permanen, simpan secret di secret manager, dan batasi egress keycloak serta app secara eksplisit.

## 17. Jawaban Soal Evaluasi

- Perbedaan autentikasi dan otorisasi? Autentikasi memastikan siapa user, yang dalam lab ini dilakukan Keycloak lewat password. Otorisasi menentukan apa yang boleh dilakukan user tersebut, yang dilakukan aplikasi berdasarkan role: mahasiswa1 terautentikasi tetapi tidak berwenang membuka /admin (Gambar 26).

- Mengapa Authorization Code Flow lebih aman daripada meminta password langsung? Password hanya diketik di Keycloak sehingga aplikasi tidak pernah menyimpan atau melihatnya. Browser hanya membawa code sekali pakai, sedangkan token ditukar lewat back-channel dengan client secret dan PKCE. Password grant sendiri dimatikan dan terbukti ditolak (Gambar 40).

- Apa yang dicek saat memvalidasi JWT? Tanda tangan terhadap kunci publik dari jwks_uri, algoritma yang diizinkan, issuer, audience, masa berlaku (exp, iat, nbf), nonce untuk ID token, serta keberadaan klaim yang dibutuhkan seperti role. Kasus roles kosong menunjukkan bahwa token yang sah belum tentu memuat klaim yang dibaca aplikasi.

- Bagaimana SSO mengurangi beban tetapi menambah risiko? User cukup login sekali untuk banyak aplikasi, dan pencabutan akses terpusat. Namun Keycloak menjadi titik tunggal: bila diretas atau mati, seluruh aplikasi terdampak. Karena itu basis datanya diisolasi tanpa jalur keluar dan Keycloak perlu dijalankan lebih dari satu instance di produksi.

- Strategi logout yang benar? Logout lokal hanya menghapus sesi aplikasi, sehingga login berikutnya langsung berhasil tanpa password karena sesi SSO di Keycloak masih hidup. Logout yang benar menghapus sesi lokal sekaligus memanggil end_session_endpoint Keycloak, dan masa berlaku access token dibuat pendek (300 detik pada realm ini) karena token yang sudah terbit tidak otomatis dicabut.

## 18. Keterbatasan Pengujian

- Uji callback dengan state acak (IAM-07) dan perbandingan logout lokal dengan logout SSO (IAM-14) belum dijalankan.

- Perbaikan mapper dilakukan lewat admin console sehingga tidak ikut tercatat di realm JSON dan checksum sumber.

- Setiap pengujian dijalankan satu kali pada satu instance Keycloak dalam mode pengembangan melalui HTTP.

## 19. Kesimpulan

Keycloak berhasil menjadi penyedia identitas terpusat bagi aplikasi Flask melalui Authorization Code Flow dengan PKCE. Aplikasi tidak pernah menerima password dan hanya menegakkan role yang tertera di token. Matriks RBAC terbukti: mahasiswa1 dapat membaca tetapi ditolak di endpoint admin, sedangkan adminlab diizinkan di keduanya. Seluruh negative test lulus, aplikasi berjalan dengan hardening yang terverifikasi, dan realm tetap ada setelah Keycloak di-restart. Empat masalah selama praktikum menunjukkan bahwa konfigurasi yang lolos validasi statis belum tentu benar saat berjalan, dan bahwa setiap perbaikan perlu menjaga prinsip least privilege, seperti memilih edge-net alih-alih membuka seluruh jaringan.
