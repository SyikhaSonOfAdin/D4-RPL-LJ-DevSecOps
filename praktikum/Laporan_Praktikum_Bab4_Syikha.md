**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**

***Program Studi D4 Teknik Informatika (RPL Lintas Jalur)***

*Mata Kuliah DevSecOps*

**LAPORAN PRAKTIKUM BAB 4**

**Web Service Container: Apache, Nginx, Reverse Proxy, dan TLS**

| **Nama**       | **:** | **Muchamad Syikha Akmal**                      |
|----------------|-------|------------------------------------------------|
| NRP            | :     | 3126640035                                     |
| Program Studi  | :     | D4 Teknik Informatika — RPL Lintas Jalur       |
| Lingkungan Uji | :     | WSL2 Ubuntu pada Windows, Docker Engine 29.8.0 |
| Tanggal        | :     | 3 Oktober 2026                                 |

## 1. Tujuan dan Ruang Lingkup
Praktikum Bab 4 membangun stack web service tiga lapis yang terdiri dari Nginx sebagai reverse proxy dan TLS termination, Apache httpd sebagai origin server untuk konten statis, dan Flask sebagai backend API. Seluruh langkah dikerjakan pada direktori ~/docker-lab/web-stack di dalam WSL2. Port publikasi diubah dari 8080 menjadi 8081 dan dari 8443 menjadi 8444, keduanya diikat pada 127.0.0.1, karena port 8080 pada host telah ditempati proses lain sebagaimana terdokumentasi pada laporan Bab 2.

## 2. Arsitektur Stack dan Diagram Alur
![](img/bab4/media/e96e27e3064a83cf68bcef0705fdd308c2c2885f.png)

*Gambar 1. Diagram empat lapisan stack web service: ingress, Docker host, internal network, dan bind mount.*

Diagram ini menggambarkan empat lapisan yang dibangun pada praktikum. Lapisan 1 adalah client eksternal yang mengirim trafik melalui port mapping host 8081 dan 8444. Lapisan 2 adalah Docker host yang menjalankan container proxy, tempat TLS termination, inspeksi, dan routing berbasis path URI terjadi secara berurutan. Lapisan 3 adalah internal network web-net yang menampung dua service container, yaitu flask-app dan apache-web, keduanya tidak memiliki published port. Lapisan 4 adalah bind mount dari host yang memasok sertifikat, konfigurasi Nginx, dan konten Apache ke dalam container proxy dan apache-web secara read-only.

Setiap elemen pada diagram ini memiliki padanan langsung pada langkah praktikum yang dikerjakan. Kotak TLS Termination pada Lapisan 2 adalah blok server 443 pada berkas nginx/conf/default.conf yang dibangun pada bagian 4. Panah Reverse Proxy Routing dengan label location /api/ dan location / adalah dua blok location pada berkas konfigurasi yang sama, dan kedua jalur ini dibuktikan secara terpisah pada bagian 5. Kotak Mount Direktori Sites pada Lapisan 4 adalah bind mount ./apache/sites ke /usr/local/apache2/htdocs, dan isinya adalah berkas index.html yang dibuat pada bagian 3.

## 3. Bukti Persiapan: Sertifikat, Konten, dan Konfigurasi
![](img/bab4/media/ffbd4bae7ac3e37f1143d99c284a7283eacff380.png)

*Gambar 2. Sertifikat TLS self-signed dengan masa berlaku 3 Oktober 2026 sampai 3 Oktober 2027.*

Sertifikat dibuat dengan openssl req menggunakan RSA 2048 bit dan masa berlaku 365 hari. Verifikasi subject dan tanggal melalui openssl x509 -noout -subject -dates mengonfirmasi CN=localhost dengan rentang notBefore dan notAfter yang sesuai perintah. Konten statis Apache disiapkan secara manual pada apache/sites/index.html karena naskah bab tidak menyediakan contoh berkas untuk direktori tersebut.

![](img/bab4/media/621567cdf9288ef7275712b321a5de9c02142040.png)

*Gambar 3. Konfigurasi Nginx dengan dua blok server: port 80 untuk HTTP dan port 443 untuk TLS.*

Konfigurasi Nginx disusun dengan dua blok server karena naskah bab hanya memberi contoh blok HTTP tanpa blok TLS, padahal poin verifikasi ketiga mewajibkan HTTPS berjalan di port 8443. Blok pertama menangani routing HTTP biasa dengan dua location, yaitu / menuju apache-web dan /api/ menuju flask-app. Blok kedua menambahkan listen 443 ssl beserta rujukan ke sertifikat dan private key hasil Gambar 2. Header proxy_set_header Host, X-Real-IP, X-Forwarded-For, dan X-Forwarded-Proto ditambahkan secara eksplisit pada kedua location agar backend menerima informasi asal request yang lengkap, sesuai anjuran landasan teori bab ini.

## 4. Bukti Eksekusi Stack
![](img/bab4/media/c9404c7db20d51b0111df08f5fe44b9f633bbb05.png)

*Gambar 4. Seluruh service berhasil dibangun dan dijalankan, 15/15 resource up.*

![](img/bab4/media/dfd68cca0ed4877b9589cce84f28641903c43c1e.png)

*Gambar 5. Hanya proxy yang memublikasikan port; apache-web dan flask-app tidak memiliki pemetaan ke host.*

Kolom PORTS pada Gambar 5 membuktikan penerapan prinsip least exposure yang dibahas pada landasan teori. Proxy menampilkan 127.0.0.1:8081-\>80/tcp dan 127.0.0.1:8444-\>443/tcp, sedangkan apache-web hanya menampilkan 80/tcp dan flask-app hanya menampilkan 5000/tcp, keduanya tanpa panah pemetaan sehingga tidak dapat dijangkau langsung dari host.

## 5. Analisis Masalah dan Diagnosis
### 5.1 Peringatan ServerName pada Apache
![](img/bab4/media/42acebd650444ccdfcb5ab7aeb13858ec17da870.png)

*Gambar 6. Log awal menampilkan peringatan AH00558 dari Apache, serta peringatan read-only dari entrypoint Nginx.*

Gejala: log apache-web menampilkan AH00558, yaitu peringatan bahwa Apache tidak dapat menentukan fully qualified domain name secara pasti dan menebak menggunakan alamat IP container 172.21.0.2. Diagnosis: image httpd resmi tidak menetapkan direktif ServerName secara default, sehingga Apache melakukan reverse DNS lookup yang gagal pada environment container dan jatuh ke alamat IP sebagai fallback. Peringatan ini tidak menghentikan service, tetapi mengindikasikan konfigurasi yang belum eksplisit.

Perbaikan dilakukan dengan menambahkan directive command pada service apache-web di compose.yaml, yang menyisipkan baris ServerName localhost ke httpd.conf sebelum proses httpd-foreground dijalankan, tanpa perlu membangun image turunan baru.

![](img/bab4/media/e983554277dcb10999c71e9e7a08c637d3bbf934.png)

*Gambar 7. Log setelah perbaikan tidak lagi menampilkan AH00558.*

Verifikasi pada Gambar 7 menunjukkan log apache-web setelah container dibangun ulang hanya memuat mpm_event:notice dan core:notice, tanpa satu pun baris AH00558. Perbaikan ini dipilih karena bersifat deklaratif di compose.yaml, dapat diulang, dan tidak menuntut Dockerfile terpisah untuk perubahan satu baris konfigurasi.

### 5.2 Peringatan read-only pada entrypoint Nginx
Pada Gambar 6 baris proxy-1 juga menampilkan pesan can not modify /etc/nginx/conf.d/default.conf (read-only file system?), identik dengan temuan pada Bab 3. Diagnosisnya sama: skrip entrypoint bawaan image Nginx berupaya menambahkan listener IPv6 secara otomatis ke berkas konfigurasi yang dipasang sebagai bind mount read-only. Kemunculan pesan yang sama pada dua bab berbeda menjadi bukti tambahan bahwa kontrol read-only pada bind mount konsisten diberlakukan oleh kernel di setiap praktikum yang memakainya, bukan kejadian kebetulan satu kali.

## 6. Pembuktian Routing dan Isolasi Backend
![](img/bab4/media/ae342a01e4a0958f46229ac778c5be31fdbc337a.png)

*Gambar 8. Proxy menjangkau Apache melalui nama service dan menerima halaman index.html.*

![](img/bab4/media/0de489fa7aded48d989a7b21ab9d3dd486055d90.png)

*Gambar 9. Permintaan ke /api/ diteruskan ke Flask dan mengembalikan JSON berisi header forwarded.*

Dua jalur routing dibuktikan terpisah. Permintaan ke / pada Gambar 8 diproses oleh location / dan diteruskan ke apache-web, mengembalikan konten HTML yang disiapkan pada bagian 3. Permintaan ke /api/ pada Gambar 9 diproses oleh location /api/ dan diteruskan ke flask-app, mengembalikan JSON yang mencantumkan header X-Forwarded-For dan Host persis seperti yang dikirim proxy. Nilai host_header yang konsisten menunjukkan angka 127.0.0.1 pada seluruh pengujian membuktikan bahwa proxy_set_header Host \$host bekerja sebagaimana dikonfigurasi.

![](img/bab4/media/662285d93d8c456a03d87310a49fe529bfe6f4b0.png)

*Gambar 10. Koneksi TLS berhasil dengan TLSv1.3, dan access log Nginx mencatat kedua request sebelumnya.*

Permintaan HTTPS ke port 8444 berhasil melakukan handshake TLSv1.3 dengan cipher TLS_AES_256_GCM_SHA384, dan subject sertifikat yang ditampilkan curl sesuai dengan Gambar 2. Opsi -k digunakan karena sertifikat self-signed tidak dipercaya oleh trust store curl secara default, bukan karena kesalahan konfigurasi TLS itu sendiri. access.log pada bagian bawah Gambar 10 mencatat dua request sebelumnya dengan format waktu, method, path, status, dan ukuran respons yang konsisten.

![](img/bab4/media/77acdf61a3bed4058d7afde33c1eeaa5f6d38545.png)

*Gambar 11. Flask dapat dijangkau dari dalam network oleh proxy, tetapi tidak dapat diakses langsung dari host.*

Pembuktian isolasi dilakukan dengan dua percobaan berlawanan terhadap service yang sama. Dari dalam container proxy, wget terhadap flask-app:5000 berhasil karena keduanya berada pada network web-net yang sama. Dari host, curl terhadap 127.0.0.1:5000 gagal dengan pesan Could not connect to server karena port tersebut memang tidak pernah dipublikasikan pada compose.yaml. Dua hasil yang berlawanan ini, pada backend yang sama, adalah bukti paling langsung bahwa segmentasi network benar-benar membatasi keterjangkauan, bukan sekadar klaim konfigurasi.

## 7. Risiko Keamanan dan Operasional
- Koneksi proxy ke backend tidak terenkripsi. Berdasarkan Gambar 3, proxy_pass pada kedua location menggunakan skema http, bukan https, sehingga trafik antara proxy dan apache-web maupun flask-app berjalan polos di dalam network Docker. Ini merupakan TLS termination murni, bukan end-to-end TLS.

- Private key TLS berada pada bind mount tanpa pembatasan permission eksplisit. Direktori ./certs dipasang read-only ke container, tetapi permission pada sisi host tidak diatur secara khusus, sehingga key berpotensi terbaca oleh proses lain pada host yang sama.

- Server pengembangan Flask digunakan sebagai runtime. Log pada Gambar 6 secara eksplisit memperingatkan bahwa server tersebut tidak ditujukan untuk deployment produksi.

- Forwarded header belum dibatasi oleh daftar proxy terpercaya. Konfigurasi saat ini mengasumsikan seluruh trafik datang dari Nginx karena backend tidak memiliki published port, tetapi aplikasi Flask sendiri belum memvalidasi bahwa header X-Forwarded-For hanya diterima dari sumber tepercaya.

- Sertifikat self-signed tidak memiliki mekanisme rotasi. Masa berlaku satu tahun dicatat pada Gambar 2, tetapi belum ada prosedur maupun pengingat otomatis untuk pembaruan sebelum kedaluwarsa.

## 8. Rekomendasi untuk Lingkungan Mirip Produksi
- Mengganti sertifikat self-signed dengan certificate authority terpercaya, idealnya otomatisasi melalui ACME/Let's Encrypt pada reverse proxy.

- Mempertimbangkan end-to-end TLS antara proxy dan backend untuk environment yang menuntut kerahasiaan trafik internal, meskipun menambah kompleksitas pengelolaan sertifikat internal.

- Menetapkan daftar proxy terpercaya secara eksplisit pada aplikasi backend, sehingga header forwarded hanya diterima dari alamat proxy yang sah, bukan diasumsikan dari topologi network semata.

- Mengganti server pengembangan Flask dengan WSGI server produksi seperti Gunicorn di belakang Nginx.

- Memisahkan private key dari direktori yang mudah diakses, menggunakan secret management atau permission host yang ketat, dan menjadwalkan rotasi sertifikat yang dapat diuji tanpa membangun ulang seluruh stack.

- Menambahkan directive ServerName dan konfigurasi dasar lain secara eksplisit sejak awal pada seluruh service, bukan menunggu warning muncul di log sebagaimana terjadi pada bagian 5.1.

## 9. Jawaban Soal Evaluasi Mandiri
**1) Mengapa reverse proxy tidak seharusnya menjalankan semua logic aplikasi?**

Reverse proxy beroperasi pada lapisan jaringan dan HTTP, tanpa konteks bisnis terhadap data yang diproses. Validasi input, autentikasi, otorisasi, dan pengelolaan sesi membutuhkan pemahaman terhadap aturan domain aplikasi yang hanya dimiliki backend. Pada praktikum ini, endpoint /api/ pada Flask yang menentukan struktur JSON dan logic aplikasi, sedangkan Nginx hanya meneruskan request berdasarkan path, sebagaimana terlihat pada Gambar 9.

**2) Apa perbedaan TLS termination dan end-to-end TLS?**

TLS termination menghentikan enkripsi pada reverse proxy, sehingga koneksi client-ke-proxy terenkripsi tetapi proxy-ke-backend berjalan polos, sebagaimana dikonfirmasi pada bagian 7 melalui skema http pada proxy_pass. End-to-end TLS mempertahankan enkripsi sampai ke backend itu sendiri, menuntut backend juga memiliki sertifikat dan menangani handshake TLS secara mandiri. Pilihan TLS termination pada praktikum ini tepat untuk skala laboratorium, tetapi meninggalkan jejak trafik polos di dalam network Docker yang perlu dipertimbangkan pada lingkungan dengan ancaman internal lebih tinggi.

**3) Bagaimana cara mengisolasi backend agar tidak langsung diakses dari host?**

Backend cukup didaftarkan pada network Compose tanpa deklarasi ports pada service tersebut. Pada compose.yaml praktikum ini, apache-web dan flask-app hanya memiliki networks: \[web-net\] tanpa published port, sehingga keduanya hanya dapat dijangkau oleh container lain pada network yang sama. Gambar 11 membuktikan hal ini secara langsung melalui dua percobaan akses yang berlawanan hasilnya terhadap backend yang identik.

**4) Apa konsekuensi menyimpan private key TLS di bind mount?**

Bind mount memberi container akses langsung ke berkas pada host tanpa enkripsi tambahan pada level filesystem. Siapa pun yang memiliki akses ke direktori host, atau proses lain yang berjalan dengan permission memadai, berpotensi membaca private key tersebut. Risiko ini dicatat secara eksplisit pada bagian 7, dan mitigasi yang masuk akal untuk skala produksi adalah secret management khusus, bukan sekadar bind mount read-only sebagaimana dipakai pada praktikum ini.

**5) Bandingkan log Nginx dan log Apache dari sisi format dan kegunaan debugging**

Access log Nginx pada Gambar 10 mencatat setiap request dengan format timestamp, method, path, versi protokol, status code, ukuran respons, dan user agent dalam satu baris terstruktur, memudahkan parsing otomatis. Log Apache pada Gambar 6 dan Gambar 7 lebih berorientasi pada event server itu sendiri, seperti status modul mpm_event dan peringatan konfigurasi AH00558, bukan pencatatan per request secara default pada mode foreground yang dipakai praktikum ini. Untuk debugging masalah routing atau trafik, access log Nginx lebih langsung berguna karena mencatat jalur permintaan; untuk debugging masalah startup atau konfigurasi server itu sendiri, log Apache seperti pada bagian 5.1 lebih informatif.

## 10. Status Verifikasi
| **Poin verifikasi**                                | **Status** | **Bukti**          |
|----------------------------------------------------|------------|--------------------|
| Proxy jangkau Apache lewat nama service            | Terpenuhi  | Gambar 8           |
| Endpoint /api diarahkan ke backend Flask           | Terpenuhi  | Gambar 9           |
| HTTPS self-signed berjalan di port 8444            | Terpenuhi  | Gambar 10          |
| Access log tersimpan di direktori host             | Terpenuhi  | Gambar 10          |
| Alur request client-proxy-backend dapat dijelaskan | Terpenuhi  | Gambar 1, 8, 9, 11 |

## 11. Kesimpulan
Seluruh poin verifikasi Bab 4 terpenuhi dengan bukti empiris, bukan sekadar klaim konfigurasi. Diagram arsitektur pada Gambar 1 terbukti sesuai dengan implementasi nyata: setiap kotak dan panah pada diagram memiliki padanan langsung pada berkas konfigurasi maupun hasil eksekusi yang didokumentasikan. Nilai terbesar praktikum ini terletak pada dua masalah yang ditemukan dan diselesaikan secara berurutan, yaitu peringatan ServerName pada Apache dan peringatan read-only pada entrypoint Nginx, karena keduanya menuntut pembacaan log secara cermat sebelum menyimpulkan penyebabnya. Catatan yang paling layak dibawa keluar dari laboratorium ini adalah bahwa reverse proxy yang baik bukan hanya soal meneruskan trafik dengan benar, melainkan juga soal menyembunyikan backend dari akses langsung, sebagaimana dibuktikan pada bagian 6 melalui dua hasil akses yang berlawanan terhadap service yang identik.
