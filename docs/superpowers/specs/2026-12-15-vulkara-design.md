# Spec Desain Vulkara

Tanggal: 2026-12-15
Status: menunggu review Rizky
Sumber: brainstorming Superpowers 2026-12-15, storyboard Tabel 3.3,
Bab II Landasan Teori, deskripsi 17 scene, 3 game HTML di `docs/`.

## 1. Ringkasan

Vulkara adalah aplikasi Android Kotlin edukasi mitigasi erupsi Gunung
Anak Krakatau untuk siswa SMP, metode ADDIE, tanpa akun dan tanpa admin.
Isi: Video Materi (17 video animasi), Simulasi Animasi, dan Game Edukasi
(Tas Siaga, Jalur Aman). Aplikasi bukan alat peringatan dini; status resmi
tetap dari PVMBG/MAGMA Indonesia, BNPB/BPBD, dan BMKG, dan catatan itu
tampil di Beranda.

Slogan: "Kenali bahaya, siapkan diri, utamakan keselamatan."

## 2. Keputusan yang sudah dikunci

- Pendekatan: XML Views + Canvas custom (bukan Jetpack Compose).
- Palet: biru royal dari referensi Pinterest, kartu putih membulat besar,
  aksen oranye lava. Tanpa maskot; splash/menu memakai logo versi
  putih/transparan di atas biru royal + ilustrasi vektor gunung/laut/asap.
- Game dan simulasi ditulis ulang native Kotlin dengan Android Canvas,
  bukan WebView. **Logika ketiga HTML sama persis dulu**: data, urutan
  adegan/level, skor, timer, nyawa, pengacakan, syarat menang/kalah,
  umpan balik, dan teks tidak diubah/diringkas. Yang berubah hanya mesin
  gambar (DOM/SVG menjadi custom View + `onDraw(Canvas)`) dan penyesuaian
  portrait. Bila storyboard bentrok dengan alur HTML, logika HTML menang
  dan storyboard disesuaikan lalu dilaporkan.
- Daftar cek paritas: `DAFTAR_CEK_PARITAS_HTML_KE_KOTLIN.md` di folder ini.
- Materi teks berasal dari deskripsi scene saja.
- Hanya skor tertinggi tiap game yang disimpan (DataStore, tanpa
  SQLite/Room). Progres video tidak disimpan. Hasil simulasi tidak
  disimpan (simulasi memang tanpa skor).
- Skor tertinggi Tas Siaga = **skor saat tamat** tertinggi yang pernah
  dicapai (skor HTML-nya ditimpa tiap level, tidak kumulatif; yang
  dibandingkan antarpermainan adalah skor akhir saat tamat). Skor
  tertinggi Jalur Aman = total kumulatif tertinggi saat permainan selesai.
- Mode kerja Brief Agents penuh: `feat/<slug>` -> merge `master` ->
  CI/CD APK. `AGENTS.md` dipertahankan dan ikut ter-push (memuat sintaks
  penulisan kode Kotlin). `@agents/`, `CLAUDE.md`, `GEMINI.md` lokal/
  gitignore.
- Pengujian manual di HP adalah **langkah akhir** pengujian, sesudah
  unit test dan build CI lulus.

## 3. Repo

- `rzkyfhrzi21/app-vulkara` (privat): repo kode. Root repo adalah root
  proyek Android (`settings.gradle.kts`, `app/`, `gradle/` di root).
  `applicationId`/`namespace` `com.rintan.vulkara`, minSdk 26,
  target/compileSdk 36, AGP 8.13.2, Kotlin 2.0.21.
- `rzkyfhrzi21/workspace-vulkara`: repo workspace. Isi: `docs/` (Bab II,
  logo, storyboard, 3 HTML, spec, plan), `video/` (17 MP4 `fix 1` s.d.
  `fix 17`, total 324,7 MB, ikut ter-push), `AGENTS.md`. Folder
  `apk-vulkara/` di laptop adalah repo kode yang bersarang dan di-gitignore
  di root workspace (`apk-vulkara/`, bukan `apk-vulkara/*`, supaya tidak
  menjadi gitlink).
- Hosting unduhan video aplikasi: **GitHub Releases di repo workspace**
  (keputusan Rizky 2026-12-15, menggantikan rencana repo publik terpisah).
  Konsekuensinya repo workspace harus publik agar aset Releases bisa
  diunduh aplikasi tanpa token; seluruh isi workspace (termasuk `docs/`
  dan Bab II) ikut terlihat publik. Tag release dan nama aset ditetapkan
  saat implementasi pengunduh (usulan: tag `video-v1`, aset `fix-01.mp4`
  s.d. `fix-17.mp4`).

## 4. Layar (urutan storyboard Tabel 3.3)

Navigasi tombol kembali + judul di tiap layar. Tidak ada bottom
navigation. Tiap layar portrait.

1. **Splash Screen** — ilustrasi/logo, judul "Edukasi Video Bencana Erupsi
   Krakatau", slogan, indikator halaman. Di belakang layar aplikasi
   mengecek 3 video pertama (lihat §5).
2. **Beranda (Home)** — judul, banner informasi (slider) + indikator titik,
   label "Menu Utama", tiga tombol menu besar atas-ke-bawah:
   **Video Materi -> Simulasi Animasi -> Game Edukasi**, catatan sumber
   resmi (MAGMA Indonesia, BNPB/BPBD, BMKG) di paling bawah.
3. **Kategori Video** — tombol kembali + judul "Video Materi", tiga kartu
   kategori atas-ke-bawah dengan gambar mini: Sebelum Erupsi, Saat Erupsi,
   Setelah Erupsi.
4. **Daftar Video** — tombol kembali + judul kategori, daftar kartu video
   atas-ke-bawah: thumbnail, judul, durasi, deskripsi singkat, status
   unduhan (Terunduh / Unduh + ukuran).
5. **Pemutar Video** — tombol kembali + judul video, area pemutar, bilah
   durasi + kontrol putar/jeda + layar penuh, judul dan deskripsi scene di
   bawahnya, tombol hapus unduhan.
6. **Pilih Skenario Simulasi** — sesuai storyboard: gambar lokasi, pilihan
   Level II lalu Level III, tombol Mulai Simulasi. Catatan paritas: HTML
   simulasi tidak punya pilihan ini (alurnya linear 11 bab mulai Normal
   Level I). Layar ini menjadi pintu masuk tanpa mengubah logika di dalam
   simulasi; pemetaan persisnya (mis. Level II/III hanya label skenario
   awal) ditetapkan saat implementasi dan dilaporkan bila bentrok.
7. **Simulasi Animasi** — area animasi Canvas, narasi situasi, tombol
   pilihan tindakan, penanda urutan keputusan. Mengikuti HTML apa adanya:
   11 bab linear, status Normal (I) -> Waspada (II) -> Siaga (III) ->
   erupsi, ketuk benda/tempat/tindakan yang tepat lalu animasi menampilkan
   akibatnya, radius larangan 2 km/5 km, titik kumpul, karakter Rintan
   (hoodie pink) dan Rizal (hoodie biru). Suara karakter memakai
   TextToSpeech Android bahasa Indonesia sebagai padanan suara browser.
8. **Menu Game Edukasi** — tombol kembali + judul, kartu Game 1: Tas Siaga
   di atas, kartu Game 2: Jalur Aman di bawahnya, masing-masing menampilkan
   skor tertinggi tersimpan.
9. **Game Tas Siaga** — grid barang yang diketuk, area tas, skor. Logika
   persis HTML: waktu terbatas, tas muat 8 barang, ketuk untuk
   memasukkan/mengeluarkan, barang penting vs pengecoh, penjelasan tiap
   barang, level dan skor sesuai HTML.
10. **Game Jalur Aman** — peta skematik Canvas, pilihan jalur evakuasi +
    titik kumpul, penghitung waktu dan skor. Logika persis HTML: 5 level,
    3 nyawa, ketuk titik berkedip untuk bergerak, garis merah awan panas
    turun, rintangan acak (lahar, abu, macet, jalan rusak/tertutup, pohon
    tumbang), jemput warga untuk bonus tetapi langkah melambat.

## 5. Video Materi dan unduhan

- Pemetaan kategori: **Sebelum Erupsi** scene 1-6, **Saat Erupsi** scene
  7-11, **Setelah Erupsi** scene 12-17 (rangkuman 16 dan penutup 17 di
  akhir kategori Setelah).
- Judul scene: 1 Pengenalan Gunung Anak Krakatau; 2 Memantau Informasi
  Resmi; 3 Menyiapkan Tas Darurat; 4 Menyediakan Alat Pelindung Diri;
  5 Mengenali Jalur Evakuasi; 6 Mengamankan Aset; 7 Erupsi Terjadi, Segera
  Mengungsi; 8 Menghindari Area Berisiko; 9 Melindungi Diri dari Abu
  Vulkanik; 10 Berlindung di dalam Ruangan; 11 Waspada Informasi Palsu;
  12 Mengurangi Paparan Abu; 13 Membersihkan Lingkungan dengan Aman;
  14 Mewaspadai Banjir Lahar Dingin; 15 Memeriksa Kondisi Pangan;
  16 Rangkuman; 17 Penutup.
- Metadata dibundel di aplikasi: judul, deskripsi singkat, deskripsi
  panjang (dari deskripsi scene), durasi, ukuran file, thumbnail. Daftar
  video selalu tampil penuh walau offline. Thumbnail dan durasi diambil
  dari file MP4 di repo workspace.
- Ukuran video: per file 12,4-34,9 MB, total 324,7 MB. Tiga video pertama
  total 61,2 MB.
- Pertama dibuka: splash mengecek scene 1-3. Belum ada -> layar unduhan
  awal dengan progress per video dan total, ada tombol Lewati. Gagal/
  offline -> pesan jelas + tombol Coba Lagi; pengguna tetap bisa masuk
  Beranda, simulasi dan game jalan tanpa video.
- Video lain diunduh saat dibuka (progress di layar pemutar), selesai
  langsung diputar dari cache lokal. Berikutnya selalu dari cache tanpa
  internet.
- Unduhan tahan putus: file sementara `.part`, resume bila koneksi putus,
  ukuran akhir diverifikasi, file rusak dihapus dan ditawarkan unduh
  ulang, penyimpanan penuh memberi pesan tanpa crash.
- Pemutar Media3/ExoPlayer dari file lokal; unduhan OkHttp.
- Pemakaian pertama membutuhkan internet. Redaksi offline Bab II §2.8
  perlu disesuaikan klien agar tidak bertabrakan saat sidang.

## 6. Arsitektur

- Satu Activity + Fragment per layar storyboard, XML Views, RecyclerView
  untuk daftar kategori/video/game, custom Canvas View untuk simulasi dan
  dua game.
- Paket per fitur: `video`, `simulasi`, `game`, `data` (metadata scene,
  DataStore skor, pengunduh video).
- Tanpa SQLite/Room, tanpa akun, tanpa admin. Pengelolaan konten di luar
  aplikasi: metadata dibundel saat build, file video lewat GitHub
  Releases repo workspace.
- Game/simulasi berhenti sementara saat aplikasi ke latar; tombol keluar
  selalu tersedia.

## 7. CI/CD

Pola Ruang BK, tiga workflow terpisah: testing, APK debug, APK release.
Push `master` menjalankan testing dulu; kedua build hanya jalan bila
testing untuk commit yang sama lulus. Build manual juga menjalankan
testing dulu di run yang sama. Versi otomatis per build (versionCode dari
run number, versionName dan nama artefak memuat commit, versi tampil di
aplikasi). Release signed dari keystore yang dibuat dan diisi sendiri
oleh Rizky ke GitHub Secrets; Muse tidak pernah meminta file/password
keystore.

## 8. Pengujian

Urutan: unit test -> build CI -> **testing manual di HP sebagai langkah
akhir**.

- Unit test: logika game/simulasi hasil porting dibandingkan ke daftar cek
  paritas HTML, metadata 17 scene, pengunduh (resume, verifikasi ukuran,
  file rusak).
- Black-box sesuai Bab II: mode offline, unduhan putus, skor/umpan balik,
  tombol keluar, versi Android, ukuran layar, aksesibilitas.
- Testing manual di HP oleh Rizky di akhir; hasil yang belum teruji di HP
  dilaporkan apa adanya, tidak diklaim teruji.

## 9. Di luar kode / belum selesai

- Repo workspace dijadikan publik + release video dibuat (tag/aset §3).
- Thumbnail + durasi 17 video dari file MP4 (dikerjakan Muse dari VPS).
- Logo versi transparan/putih dari `docs/logo.png` (2000x2000, RGB, belum
  transparan) untuk latar biru royal.
- Keystore + GitHub Secrets oleh Rizky.
- Penyesuaian redaksi Bab II: offline §2.8 dan use case admin (tidak ada
  admin di aplikasi). Kelas/sekolah penelitian belum disebut.
