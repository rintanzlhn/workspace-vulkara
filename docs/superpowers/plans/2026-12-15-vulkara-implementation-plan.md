# Implementation Plan Vulkara

Tanggal: 2026-12-15
Spec: `docs/superpowers/specs/2026-12-15-vulkara-design.md` (disetujui Rizky)
Paritas HTML: `docs/superpowers/specs/DAFTAR_CEK_PARITAS_HTML_KE_KOTLIN.md`

## Aturan kerja

- Semua pekerjaan kode di repo `app-vulkara`, branch `feat/<slug>`, merge
  ke `master`, `master` memicu CI/CD APK. Revisi kembali lewat `feat`.
- Logika ketiga HTML sama persis dulu. Setiap porting game/simulasi
  diverifikasi terhadap daftar cek paritas sebelum merge.
- Tidak ada commit/push di luar alur feat -> master yang disetujui.
- Pengujian manual di HP adalah langkah akhir, sesudah unit test dan
  build CI lulus. Tidak ada klaim teruji di HP sebelum Rizky mencobanya.
- Keystore dibuat dan diisi sendiri oleh Rizky ke GitHub Secrets.

## Paket 0 — Persiapan aset dan hosting

Branch: tidak ada (workspace + GitHub), dikerjakan Muse kecuali yang
ditandai Rizky.

1. Ekstrak thumbnail + durasi 17 MP4 dari repo workspace; hasil metadata
   (judul, kategori, durasi, ukuran, nama aset) ditulis sebagai data siap
   pakai untuk Paket 2.
2. Olah `docs/logo.png` menjadi versi transparan dan versi putih untuk
   latar biru royal, plus ikon launcher.
3. (Rizky) Jadikan `workspace-vulkara` publik.
4. Buat GitHub Release di repo workspace (usulan tag `video-v1`) dengan
   aset `fix-01.mp4` s.d. `fix-17.mp4`; verifikasi satu aset bisa diunduh
   tanpa token.
5. Commit spec + daftar paritas + plan ini ke repo workspace.

Selesai bila: metadata 17 video lengkap, logo siap, URL unduhan video
terverifikasi publik.

## Paket 1 — Kerangka aplikasi dan Beranda

Branch: `feat/kerangka-beranda`

1. Dependensi: Media3 (ExoPlayer), OkHttp, DataStore, RecyclerView,
   ViewPager2 (banner slider). Versi mengikuti katalog proyek yang ada.
2. Tema biru royal, kartu putih membulat besar, aksen oranye lava; font
   sans ramah SMP, teks minimal 14sp.
3. Satu Activity + navigasi Fragment dengan tombol kembali + judul.
4. Splash (layar 1): logo putih, judul, slogan, indikator halaman;
   pengecekan 3 video pertama disambungkan di Paket 2.
5. Beranda (layar 2): banner slider + indikator titik, label Menu Utama,
   tiga tombol menu vertikal Video Materi -> Simulasi Animasi -> Game
   Edukasi, catatan sumber resmi MAGMA/BNPB-BPBD/BMKG.
6. Layar placeholder untuk tiga menu agar navigasi utuh.
7. Unit test kerangka + build debug lokal/CI.

Selesai bila: aplikasi terbuka ke Splash -> Beranda, tiga tombol
bernavigasi, tampilan sesuai palet dan storyboard.

## Paket 2 — Video Materi dan unduhan

Branch: `feat/video-materi`

1. Data metadata 17 scene dibundel (judul, deskripsi singkat/panjang dari
   deskripsi scene, kategori, durasi, ukuran, thumbnail, nama aset).
   Kategori: Sebelum 1-6, Saat 7-11, Setelah 12-17.
2. Layar Kategori Video (3) dan Daftar Video (4) dengan status
   Terunduh / Unduh + ukuran.
3. Pengunduh OkHttp: file `.part`, resume, progress, verifikasi ukuran
   akhir, file rusak dihapus + tawar unduh ulang, penyimpanan penuh
   memberi pesan. Unit test untuk resume/verifikasi/kerusakan.
4. Unduhan awal scene 1-3 dari Splash: progress per video + total 61,2 MB,
   tombol Lewati, gagal/offline -> pesan + Coba Lagi, tetap bisa masuk
   Beranda.
5. Pemutar (layar 5): Media3 dari file cache, putar/jeda, bilah durasi,
   layar penuh, judul + deskripsi scene, tombol hapus unduhan.
6. Unit test metadata (17 scene, pemetaan kategori) dan pengunduh.

Selesai bila: daftar tampil offline, video belum terunduh terunduh dengan
progress lalu diputar dari cache, unduhan putus bisa dilanjutkan.

## Paket 3 — Porting Simulasi Animasi

Branch: `feat/simulasi-animasi`

1. Bedah ulang HTML simulasi terhadap daftar cek paritas; tulis unit test
   logika bab/keputusan lebih dulu (TDD untuk logika murni).
2. Layar Pilih Skenario (6) sebagai pintu masuk; pemetaan Level II/III
   ditetapkan tanpa mengubah logika HTML, dilaporkan ke Rizky bila
   bentrok.
3. Custom Canvas View: adegan pantai/rumah/gunung, radius 2 km/5 km,
   titik kumpul, karakter, abu; 11 bab linear Normal (I) -> Waspada (II)
   -> Siaga (III) -> erupsi; ketuk benda/tempat/tindakan, animasi akibat,
   narasi, penanda urutan keputusan.
4. TextToSpeech bahasa Indonesia untuk suara karakter, bisa dimatikan.
5. Verifikasi paritas baris demi baris terhadap daftar cek.

Selesai bila: seluruh bab dan keputusan sama seperti HTML, daftar cek
paritas simulasi tercentang semua.

## Paket 4 — Porting Game Tas Siaga

Branch: `feat/game-tas-siaga`

1. Unit test logika dari HTML: kapasitas tas 8, timer, daftar barang +
   penjelasan, level, skor (ditimpa tiap level).
2. Layar Menu Game (8) dengan kartu Tas Siaga + Jalur Aman dan skor
   tertinggi tersimpan.
3. Custom Canvas View Tas Siaga (layar 9): grid barang, area tas, skor,
   umpan balik penjelasan tiap barang.
4. DataStore: skor tertinggi Tas Siaga = skor saat tamat tertinggi.

Selesai bila: mekanik dan skor sama seperti HTML, skor tertinggi tampil
di menu game sesudah tamat.

## Paket 5 — Porting Game Jalur Aman

Branch: `feat/game-jalur-aman`

1. Unit test logika dari HTML: 5 level, 3 nyawa, pengacakan rintangan,
   bonus jemput warga + perlambatan, timer, skor kumulatif.
2. Custom Canvas View Jalur Aman (layar 10): peta skematik, titik
   berkedip, garis merah awan panas, rintangan acak, pilihan jalur +
   titik kumpul, waktu dan skor.
3. DataStore: skor tertinggi Jalur Aman = total kumulatif tertinggi.

Selesai bila: mekanik, nyawa, dan skor sama seperti HTML, daftar cek
paritas kedua game tercentang semua.

## Paket 6 — CI/CD APK

Branch: `feat/cicd-apk`

1. Tiga workflow pola Ruang BK: testing, APK debug, APK release.
2. Push `master`: testing dulu, build debug + release hanya bila testing
   commit yang sama lulus. Build manual menjalankan testing dulu di run
   yang sama.
3. Versi otomatis: versionCode dari run number, versionName + nama
   artefak memuat commit, versi tampil di aplikasi.
4. Release signed dari empat secret keystore yang diisi Rizky.
5. Verifikasi: satu run penuh hijau, artefak debug + release terunduh.

Selesai bila: push master menghasilkan APK debug dan release hanya
sesudah testing lulus.

## Paket 7 — Pengujian akhir

1. Black-box sesuai Bab II: mode offline, unduhan putus, skor/umpan
   balik, tombol keluar, versi Android, ukuran layar, aksesibilitas.
2. Perbaikan temuan lewat `feat/<slug>` seperti biasa.
3. **Testing manual di HP oleh Rizky sebagai langkah akhir.** Laporan
   akhir menyebutkan apa yang teruji di HP dan apa yang belum.

## Di luar plan ini

- Redaksi Bab II (offline §2.8, use case admin) dan kelas/sekolah
  penelitian: bagian klien.
- Production branch: hanya atas perintah Rizky, di luar plan awal.
