# PENYIMPANAN DATA VULKARA

Vulkara tidak punya database. Tidak ada SQLite, Room, MySQL, dan server. Aplikasi menyimpan tepat dua hal di perangkat: skor tertinggi dua game dan file video yang sudah diunduh. Dokumen ini mencatat bentuknya di aplikasi Flutter yang berjalan sekarang (master, migrasi selesai 2026-12-16; versi Kotlin lama di branch `kotlin`), supaya tidak ada yang mengarang tabel.

---

## 1. Ringkasan penyimpanan

| Data | Bentuk sekarang (Flutter) |
|---|---|
| Skor tertinggi Tas Siaga dan Jalur Aman | `shared_preferences`, 2 kunci int |
| File video terunduh | folder dokumen aplikasi dari `path_provider` (`filesDir/app_flutter`), subfolder `video/`, nama `scene-<nn>.mp4` |
| File unduhan belum selesai | `scene-<nn>.mp4.part` di folder sama |
| Katalog 17 video | terbundel di kode Dart (`lib/data/katalog_video.dart`) plus thumbnail di `assets/thumbnail/` |
| Teks simulasi dan game | terbundel di kode Dart (`lib/domain/`) |

## 2. Skor tertinggi

Dua kunci, keduanya Int, nilai awal 0:

| Kunci | Isi | Kapan ditulis |
|---|---|---|
| `skor_tertinggi_tas_siaga` | Skor misi Tas Siaga Bencana v2 terbaik | Saat 11 barang benar terkumpul dan misi selesai. Kunci lama dipertahankan agar rekor versi sebelumnya tetap terbaca. |
| `skor_tertinggi_jalur_aman` | Total skor kumulatif Jalur Aman Mode Ekstrem terbaik | Setiap menang level dari 4 levelnya, dari total kumulatif sampai level itu. Kunci lama dipertahankan agar rekor versi sebelumnya tetap terbaca. |

Aturan timpa sama untuk keduanya: hanya ditulis bila nilai baru lebih besar dari rekor lama. Rekor tidak pernah turun. Selesai satu level Jalur Aman lalu keluar tetap tercatat. Menu Game membaca keduanya. Nilai 0 ditampilkan sebagai belum ada skor.

Nama kunci sama persis dengan versi Kotlin agar dokumen dan kode lama tetap bisa dicocokkan. Skor instalasi Kotlin lama dimigrasikan sekali pada pembacaan pertama: file DataStore lama (`filesDir/datastore/skor_vulkara.preferences_pb`) diurai dan rekor yang lebih tinggi dibawa masuk, ditandai kunci internal `migrasi_skor_kotlin_selesai` supaya tidak diulang. Ini hanya bekerja bila aplikasi Flutter dipasang menimpa instalasi lama dengan applicationId dan tanda tangan yang sama.

## 3. File video dan unduhan

Sumber unduhan adalah file MP4 di repo workspace publik, tanpa token:

```text
https://raw.githubusercontent.com/rintanzlhn/workspace-vulkara/master/video/fix%20<scene>.mp4
```

Scene ditulis tanpa nol di depan pada URL, misalnya `fix%201.mp4` sampai `fix%2017.mp4`. Nama file di perangkat memakai dua digit: `scene-01.mp4` sampai `scene-17.mp4` di subfolder `video/` folder dokumen aplikasi. Folder ini bukan cache sistem, jadi file tidak dibersihkan Android saat ruang menipis. Tidak ada tombol hapus unduhan di aplikasi. Video instalasi Kotlin lama di `filesDir/video/` yang ukurannya persis katalog dikenali dan dipakai di tempat tanpa diunduh ulang. Di preview web unduhan tidak tersedia (browser tidak punya folder file aplikasi); layar video menampilkan pesan jujur.

Aturan unduhan yang berlaku:

1. Unduhan ditulis ke file `.part` lebih dulu. Ukuran `.part` yang sudah ada menjadi titik lanjut lewat header `Range: bytes=<sudah>-`.
2. Server membalas 206 berarti lanjutkan dari titik itu. Server membalas 200 berarti tulis ulang dari nol.
3. File `.part` yang lebih besar dari ukuran harapan dihapus dan unduhan mulai dari nol.
4. Selesai unduh, ukuran file dicek persis sama dengan ukuran byte di katalog. Tidak ada hash dan ETag. Ukuran tidak cocok berarti `.part` dihapus dan unduhan dinyatakan gagal.
5. Ukuran cocok berarti `.part` diganti nama menjadi `.mp4`. Video dianggap terunduh hanya bila file `.mp4` ada dan ukurannya persis.
6. Koneksi putus di tengah jalan mempertahankan `.part`, jadi percobaan berikutnya melanjutkan, bukan mengulang.
7. Tiga video pertama diunduh berurutan dari Splash saat pertama dibuka, dengan tombol Lewati dan Coba Unduh Lagi. Video lain diunduh saat pertama dibuka di pemutar, lalu diputar dari file lokal. Tidak ada streaming.

Cek kesiapan di Splash dan daftar video sama ketatnya dengan pemutar: file ada dan ukurannya persis katalog. Progress bar Splash tampil sejak unduhan pertama.

## 4. Katalog video terbundel

Metadata ini hidup di dalam aplikasi, bukan diunduh. Daftar video karena itu tampil penuh tanpa internet. Semua video berdurasi 15 detik.

| Scene | Kategori | Judul | Ukuran byte |
|---|---|---|---:|
| 1 | Sebelum Erupsi | Pengenalan Gunung Anak Krakatau | 27.073.916 |
| 2 | Sebelum Erupsi | Memantau Informasi Resmi | 18.589.488 |
| 3 | Sebelum Erupsi | Menyiapkan Tas Darurat | 18.541.647 |
| 4 | Sebelum Erupsi | Menyediakan Alat Pelindung Diri | 18.026.832 |
| 5 | Sebelum Erupsi | Mengenali Jalur Evakuasi | 25.077.925 |
| 6 | Sebelum Erupsi | Mengamankan Aset | 22.241.064 |
| 7 | Saat Erupsi | Erupsi Terjadi, Segera Mengungsi | 36.568.014 |
| 8 | Saat Erupsi | Menghindari Area Berisiko | 18.708.522 |
| 9 | Saat Erupsi | Melindungi Diri dari Abu Vulkanik | 16.080.212 |
| 10 | Saat Erupsi | Berlindung di dalam Ruangan | 13.015.896 |
| 11 | Saat Erupsi | Waspada Informasi Palsu | 15.039.516 |
| 12 | Setelah Erupsi | Mengurangi Paparan Abu | 16.892.010 |
| 13 | Setelah Erupsi | Membersihkan Lingkungan dengan Aman | 17.883.199 |
| 14 | Setelah Erupsi | Mewaspadai Banjir Lahar Dingin | 23.935.322 |
| 15 | Setelah Erupsi | Memeriksa Kondisi Pangan | 19.412.830 |
| 16 | Setelah Erupsi | Rangkuman | 15.661.078 |
| 17 | Setelah Erupsi | Penutup | 17.665.184 |

Total 340.412.655 byte, sekitar 340 MB bila semua terunduh. Tiga video pertama total 64.205.051 byte, sekitar 64 MB. Format tampil di aplikasi: MB adalah byte dibagi 1.000.000, tanpa desimal untuk 10 MB ke atas. Thumbnail tiap scene terbundel sebagai gambar 480x270. Deskripsi panjang tiap scene terbundel di katalog dan tampil di pemutar.

## 5. Yang tidak disimpan

Daftar ini sama pentingnya, supaya tidak ada penyimpanan yang tidak pernah diminta:

- Tidak ada akun, login, admin, dan data pengguna.
- Progres dan posisi tonton video tidak disimpan.
- Status unduhan tidak disimpan terpisah. Status diturunkan dari ada tidaknya file dan kecocokan ukurannya.
- Hasil dan progres simulasi tidak disimpan. Simulasi tidak punya skor.
- Pilihan skenario Level I, II, III tidak disimpan.
- Keadaan suara aktif atau mati tidak disimpan.
- Level, nyawa, total skor berjalan, susunan tas, dan rute game yang sedang dimainkan tidak disimpan. Proses aplikasi mati berarti mulai lagi dari Splash.
- Tidak ada pengaturan pengguna apa pun.

Izin Android yang dipakai hanya internet, status jaringan, dan getar, dinyatakan di `android/app/src/main/AndroidManifest.xml`.
