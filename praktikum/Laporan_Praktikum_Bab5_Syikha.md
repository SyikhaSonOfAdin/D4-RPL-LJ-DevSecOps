**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA**

***Program Studi D4 Teknik Informatika (RPL Lintas Jalur)***

*Mata Kuliah DevSecOps*

**LAPORAN PRAKTIKUM BAB 5**

**Database Service di Docker: PostgreSQL, pgAdmin, Backup dan Restore**

| **Nama**       | **:** | **Muchamad Syikha Akmal**                      |
|----------------|-------|------------------------------------------------|
| NRP            | :     | 3126640035                                     |
| Program Studi  | :     | D4 Teknik Informatika — RPL Lintas Jalur       |
| Lingkungan Uji | :     | WSL2 Ubuntu pada Windows, Docker Engine 29.8.0 |
| Tanggal        | :     | 10 Oktober 2026                                |

## 1. Tujuan dan Ruang Lingkup
Praktikum ini menjalankan PostgreSQL dan pgAdmin dalam satu stack Compose, sekaligus menguji perilaku init script terhadap volume yang sudah terisi dan membuktikan backup-restore lewat pengujian nyata, bukan sekadar menjalankan perintah. Seluruh langkah dikerjakan di ~/docker-lab/bab-5 pada WSL2, dengan port 5432 dan 5050 diikat ke 127.0.0.1 seperti kebiasaan sejak Bab 2.

## 2. Bukti Persiapan dan Eksekusi Awal
![](img/bab5/media/ea2e9ec67da2aa51325f1655a8790a7fe545807b.png)

*Gambar 1. Struktur direktori kerja Bab 5 dengan subdirektori init dan backup.*

![](img/bab5/media/9c42d447dd3ca9585cf2b8c17bcd4c6a89a0217c.png)

*Gambar 2. Berkas compose.yaml dengan dua service, postgres-db dan pgadmin, serta volume pg-data.*

Healthcheck postgres-db memakai pg_isready, dan kedua service dipublikasikan ke 127.0.0.1 saja, berbeda dari naskah asli yang membuka ke semua antarmuka.

![](img/bab5/media/fc2e025f3dd645e0e547d4a6a8d68953bcdd1a1c.png)

*Gambar 3. Init script 01-schema.sql dan docker compose up menampilkan proses inisialisasi cluster PostgreSQL.*

Gambar 3 menunjukkan PostgreSQL mengatur locale en_US.utf8, encoding UTF8, dan memperbaiki hak akses direktori data. Semua ini hanya terjadi karena volume pg-data masih kosong saat container pertama kali dijalankan.

## 3. Analisis Masalah dan Diagnosis
### 3.1 Kesalahan nama container pada docker exec
![](img/bab5/media/1e5704f9b53ad96518af4b97d14a796047415b29.png)

*Gambar 4. Perintah docker exec -it postgres-db gagal, lalu berhasil setelah nama container diperbaiki.*

Perintah docker exec -it postgres-db psql ... gagal dengan pesan No such container. Sebabnya, Compose v2 menambahkan prefix nama direktori project ke nama container, sehingga nama sebenarnya bab-5-postgres-db-1, bukan postgres-db seperti di naskah. Setelah dicek lewat docker ps dan nama yang benar dipakai, perintah berhasil.

![](img/bab5/media/16de038f189464fb8f0d1537cd901b8166a29d2b.png)

*Gambar 5. Tabel students terdaftar melalui pemanggilan psql dengan nama container yang benar.*

### 3.2 Perbedaan docker exec dan docker compose exec
Perbedaan ini ditemukan langsung di praktikum. docker exec bekerja di level container dan tidak mengenal konsep service Compose, sehingga wajib memakai nama container hasil penamaan otomatis. docker compose exec justru membaca compose.yaml, mencocokkan nama service, lalu menerjemahkannya sendiri ke nama container sesungguhnya. Karena itu docker compose exec postgres-db langsung bisa dipakai tanpa perlu tahu nama container aslinya.

### 3.3 Pembuktian init script hanya berjalan sekali
![](img/bab5/media/5e7f17ba737c6cc86887b46996b64bd042c191ab.png)

*Gambar 6. Baris tambahan pada init script tidak muncul setelah container di-restart.*

Satu baris INSERT ditambahkan ke init/01-schema.sql, lalu container di-restart. SELECT tetap menunjukkan dua baris lama, bukan tiga. Ini membuktikan image resmi PostgreSQL hanya menjalankan berkas initdb.d saat volume data kosong — karena volume di praktikum ini sudah terisi, proses inisialisasi dilewati pada restart berikutnya.

### 3.4 Kegagalan koneksi pgAdmin akibat kesalahan referensi alamat
![](img/bab5/media/fa314291dc3da074d8889a392963a7c88305f410.png)

*Gambar 7. Percobaan koneksi awal menggunakan 127.0.0.1 gagal; perbaikan menggunakan nama service postgres-db berhasil.*

Pendaftaran server pgAdmin dengan host 127.0.0.1 gagal dengan connection refused. Sebabnya, pgAdmin berjalan di container sendiri (bab-5-pgadmin-1), sehingga 127.0.0.1 yang dipanggilnya merujuk ke dirinya sendiri, bukan ke host. Perbaikannya mengganti host menjadi nama service postgres-db dengan port internal 5432, bukan port yang sudah dipetakan ke host.

![](img/bab5/media/f3d7be25767a564cf7991023aec85450cf22cdc9.png)

*Gambar 8. pgAdmin berhasil terkoneksi, menampilkan struktur database labdb lengkap dengan tabel students dan grafik aktivitas transaksi.*

## 4. Backup dan Restore
![](img/bab5/media/20b5bcc150c3204ad54c279a5f3fe40fc3247754.png)

*Gambar 9. Proses pg_dump menghasilkan berkas labdb.dump berukuran 3118 byte pada direktori host.*

pg_dump dijalankan lewat docker compose exec dengan opsi -Fc, menghasilkan berkas di direktori backup yang sudah di-bind mount ke host. Berkas tercatat milik root karena ditulis oleh proses di dalam container, bukan oleh pengguna host.

![](img/bab5/media/945204a7a237bab96c3756f248d30c817981e309.png)

*Gambar 10. pg_restore terhadap database labdb sendiri menghasilkan data yang identik dengan sebelum restore.*

Restore pertama dilakukan ke database labdb sendiri, sumber backup yang sama. Hasilnya dua baris data identik dengan sebelum restore — perintah berjalan tanpa galat, tapi ini belum bukti kuat, sebab dump yang rusak sebagian pun bisa tampak berhasil kalau dipulihkan ke tempat yang datanya sudah sama.

![](img/bab5/media/1013fd2bb427bcd321ee8d4ed87ff0c3bac33f36.png)

*Gambar 11. Restore ke database labdb_restore_test yang baru dibuat, dengan jumlah baris yang sama persis dengan labdb.*

Pengujian kedua memulihkan dump ke database baru, labdb_restore_test, yang sebelumnya kosong. Hasil count(\*) di kedua database sama-sama dua baris. Karena database tujuan benar-benar kosong sebelumnya, hasil ini jauh lebih meyakinkan — tidak ada data lama yang bisa menutupi kegagalan restore sebagian.

## 5. Pembuktian Constraint
![](img/bab5/media/ceb1f38d3868c9b048a77c878f2c836b24beffeb.png)

*Gambar 12. Percobaan menyisipkan NRP duplikat ditolak oleh unique constraint.*

Menyisipkan NRP yang sudah ada memicu galat duplicate key violates unique constraint. Ini membuktikan constraint UNIQUE pada kolom nrp benar-benar ditegakkan oleh basis data, bukan sekadar tertulis di skema.

## 6. Risiko Keamanan dan Operasional
- Password database tertulis plaintext di compose.yaml lewat POSTGRES_PASSWORD dan PGADMIN_DEFAULT_PASSWORD, dan bisa terbaca lewat riwayat version control atau konfigurasi efektif Compose.

- Berkas backup di host tercatat milik root (Gambar 9), sehingga pengguna biasa butuh hak tambahan untuk mengelolanya — perlu diperhitungkan dalam prosedur cadangan.

- Hanya satu berkas backup tersimpan, tanpa penjadwalan atau retensi. Restore memang terbukti berhasil sekali, tapi belum mencerminkan backup berkala ala produksi.

- Akun labuser dipakai untuk operasi sehari-hari sekaligus tindakan administratif seperti membuat database baru — tidak ada pemisahan peran migrasi, runtime, dan backup.

- Port PostgreSQL tetap dipublikasikan ke host meski diikat ke 127.0.0.1, menambah permukaan serangan dibanding menjaganya sepenuhnya di network internal Compose.

## 7. Rekomendasi untuk Lingkungan Mirip Produksi
- Pindahkan kredensial ke Compose secrets atau secret manager eksternal, bukan environment variable plaintext.

- Jadwalkan backup otomatis dengan retensi jelas, lengkap dengan uji restore berkala ke instance terpisah seperti di bagian 4.

- Pisahkan role PostgreSQL per fungsi — migrasi, runtime read-write, runtime read-only, dan backup — masing-masing dengan privilege terbatas.

- Hentikan publikasi port PostgreSQL ke host bila tidak perlu akses langsung dari luar, dan andalkan aplikasi yang berada di network internal yang sama.

- Tetapkan Recovery Point Objective dan Recovery Time Objective dahulu, baru tentukan frekuensi backup — bukan sebaliknya.

- Uji upgrade versi PostgreSQL di salinan data dahulu, sebab pergantian tag image bisa membawa perbedaan major version yang tidak kompatibel.

## 8. Jawaban Soal Evaluasi Mandiri
**1) Mengapa init script tidak dijalankan ulang saat volume lama masih ada?**

PostgreSQL hanya menjalankan berkas initdb.d saat PGDATA masih kosong — tanda cluster belum pernah diinisialisasi. Begitu volume sudah berisi data, proses ini dilewati di setiap start berikutnya, seperti terbukti pada Gambar 6: baris tambahan di init script tidak pernah muncul walau container di-restart.

**2) Apa risiko menaruh password database pada docker-compose.yml?**

Password plaintext di compose.yaml bisa terekspos lewat riwayat version control, hasil docker compose config, proses yang berjalan di host, atau log yang tidak sengaja mencatat environment variable. Praktikum ini sendiri memakai POSTGRES_PASSWORD dan PGADMIN_DEFAULT_PASSWORD plaintext (Gambar 2) — wajar untuk lab, tapi tidak layak dibawa ke produksi tanpa secret management yang lebih baik.

**3) Bagaimana cara membuktikan backup dapat dipulihkan?**

Restore ke database sumber sendiri (Gambar 10) belum cukup meyakinkan, karena data lama bisa menutupi kegagalan sebagian. Bukti yang lebih kuat datang dari memulihkan backup ke database baru yang kosong, lalu membandingkan jumlah baris — seperti Gambar 11, yang menunjukkan count(\*) identik antara labdb dan labdb_restore_test.

**4) Apa bedanya logical backup pg_dump dan backup filesystem volume mentah?**

pg_dump menghasilkan representasi logis data yang portable antar versi dan platform PostgreSQL, serta bisa dipulihkan selektif ke database tertentu. Backup filesystem mentah menyalin berkas fisik apa adanya — lebih cepat untuk volume besar, tapi menuntut database benar-benar konsisten saat disalin, dan hanya bisa dipulihkan ke versi PostgreSQL yang kompatibel secara biner.

**5) Apa dampak docker compose down -v terhadap database?**

Opsi -v menghapus named volume di compose.yaml, termasuk pg-data yang menyimpan seluruh data PostgreSQL. Berbeda dari down biasa yang hanya menghapus container dan network, down -v bersifat destruktif dan menghapus permanen database labdb serta labdb_restore_test — kecuali backup sudah disimpan di luar volume, seperti labdb.dump di bind mount ./backup yang ikut selamat.

## 9. Status Verifikasi
| **Poin verifikasi**                                   | **Status** | **Bukti**     |
|-------------------------------------------------------|------------|---------------|
| PostgreSQL berjalan dengan volume pg-data             | Terpenuhi  | Gambar 2, 3   |
| Tabel students dibuat otomatis dari init script       | Terpenuhi  | Gambar 5      |
| pgAdmin dapat login dan terkoneksi ke database        | Terpenuhi  | Gambar 7, 8   |
| Backup menghasilkan file dump di direktori host       | Terpenuhi  | Gambar 9      |
| Restore sudah diuji, bukan hanya diasumsikan berhasil | Terpenuhi  | Gambar 10, 11 |

## 10. Kesimpulan
![](img/bab5/media/7c7e036cb6bc288774b61b40abc78278339bad86.png)

*Gambar 13. Pembersihan container, network, dan penghentian stack setelah seluruh bukti terkumpul.*

Seluruh poin verifikasi Bab 5 terpenuhi dengan bukti yang bisa ditelusuri, bukan sekadar klaim. Dua masalah yang muncul selama praktikum — kesalahan nama container pada docker exec dan kegagalan koneksi pgAdmin akibat alamat loopback — terselesaikan lewat diagnosis bertahap: membaca galat dengan cermat, mengecek status sebenarnya lewat docker ps, lalu menguji ulang dengan perbaikan. Nilai terbesar praktikum ini ada pada pembuktian ganda restore: memulihkan ke tempat asal saja tidak cukup, sementara restore ke database baru yang kosong memberi jaminan jauh lebih kuat bahwa backup benar-benar bisa dipulihkan.
