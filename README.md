<p align="center">
  <img src="docs/logo.png" alt="Logo Vulkara" width="220">
</p>

<h1 align="center">Vulkara</h1>

<p align="center"><strong>Kenali bahaya, siapkan diri, utamakan keselamatan.</strong></p>

Vulkara adalah aplikasi belajar tentang erupsi Gunung Anak Krakatau. Isinya mengajak kita mengenal apa yang perlu disiapkan sebelum erupsi, apa yang dilakukan saat erupsi terjadi, dan bagaimana tetap aman sesudahnya. Aplikasi ini dibuat untuk masyarakat umum, dan pengujiannya dilakukan bersama siswa SMP.

## Fitur utama

- **Video Materi** — 17 video pendek yang dibagi tiga bagian: **Sebelum Erupsi**, **Saat Erupsi**, dan **Setelah Erupsi**. Ditutup dengan rangkuman dan penutup.
- **Simulasi Animasi** — belajar mengambil keputusan yang aman saat status gunung berubah, dari Normal, Waspada, Siaga, sampai erupsi. Setiap pilihan ada akibatnya, dan ada suara yang membacakan ceritanya.
- **Game Tas Siaga** — menemukan 11 barang yang benar untuk tas siaga dari 17 pilihan.
- **Game Jalur Aman: Mode Ekstrem** — berlari ke titik kumpul melewati 4 level berbeda: tas siaga, banjir lahar, hujan abu, dan tsunami. Petanya diacak setiap main, nyawanya 3.
- **Kara si Gunung Siaga** — maskot gunung kecil yang menemani belajar di dalam aplikasi.

Skor tertinggi dari kedua game tersimpan di HP, jadi bisa dilihat lagi kapan pun.

## Isi repo ini

Repo ini adalah ruang kerja pendamping aplikasi Vulkara. Isinya dokumen dan video, bukan kode aplikasi.

| Folder / berkas | Isinya |
| --- | --- |
| `docs/` | Dokumen proyek: arsitektur, daftar halaman, keputusan desain, bahan skripsi, dan gambar pendukung. |
| `video/` | 17 berkas video materi (`fix 1.mp4` sampai `fix 17.mp4`) yang diunduh oleh aplikasi. |
| `AGENTS.md` | Catatan aturan kerja untuk pengembangan proyek ini. |

## Cara video dipakai aplikasi

Video tidak ikut terbawa di dalam aplikasi, supaya ukuran aplikasi tetap ringan. Saat aplikasi pertama dibuka, tiga video pertama disiapkan lebih dulu: satu video **Sebelum**, satu video **Saat**, dan satu video **Setelah** erupsi. Video lainnya cukup ketuk tombol **Unduh** pada videonya. Sesudah terunduh, video tersimpan di HP dan bisa ditonton kapan pun tanpa internet.

Karena itu, pemakaian pertama butuh internet untuk menyiapkan video. Sesudahnya, belajar bisa jalan terus meski sedang tidak ada sinyal.

## Teknologi

- **Flutter** dengan **Riverpod** untuk mengelola keadaan aplikasi.
- Target utama **Android**.
- Pengujian dan pembuatan aplikasi berjalan otomatis lewat **GitHub Actions**: aplikasi hanya dibuat kalau pengujiannya lulus.
- Versi rilis dibuat terpisah per jenis prosesor HP (**split-per-ABI**), jadi ukuran unduhannya jauh lebih ringan.

## Catatan penting

Vulkara adalah aplikasi belajar, **bukan alat peringatan dini**. Untuk status resmi Gunung Anak Krakatau dan gunung api lain di Indonesia, selalu ikuti informasi dari **PVMBG / MAGMA Indonesia**, **BNPB / BPBD**, dan **BMKG**. Saat keadaan darurat, utamakan keselamatan dan ikuti arahan petugas di lapangan.

## Kredit

- Aplikasi ini dibuat untuk mendukung skripsi **Rintan Zulhaini** dengan metode pengembangan **ADDIE**.
- Maskot Kara adalah gambar buatan AI bergaya 3D, dibuat khusus untuk aplikasi ini.
- Tokoh pendamping Rintan dan Rizal diambil dari tangkapan gambar video materi.
