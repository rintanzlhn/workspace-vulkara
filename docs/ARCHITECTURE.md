# ARSITEKTUR SISTEM VULKARA

Dokumen ini mencatat arsitektur aplikasi Vulkara yang berjalan sekarang: **Flutter di branch `master`** repo app-vulkara (migrasi dari Kotlin selesai dan master beralih pada 2026-12-16). Versi Kotlin lama tersimpan sebagai sejarah di branch `kotlin` (`18bc966`), versi pembanding HTML di branch `webview` (`b430681`); keduanya tidak lagi dikembangkan. Isinya bahan Bab IV skripsi. Bila dokumen ini berbeda dengan kode, kode yang menang dan dokumen ini yang diperbaiki.

Vulkara adalah aplikasi edukasi mitigasi erupsi Gunung Anak Krakatau untuk siswa SMP. Isinya tiga menu: Video Materi (17 video pendek), Simulasi Animasi (11 bab keputusan dengan suara karakter), dan Game Edukasi (Tas Siaga dan Jalur Aman). Aplikasi tidak punya akun, admin, kuis, dan server sendiri.

---

## 1. Arsitektur sekarang: Flutter

Satu basis kode Flutter, target utama Android, plus build web untuk preview tampilan di https://vulkara.6666.web.id. Struktur feature-first. Tidak ada bottom navigation; navigasi memakai tombol Kembali di header dan tombol Kembali sistem. State management Riverpod (keputusan Rizky, sama seperti Juragan Kos).

```text
lib/
├── main.dart                  # entry point, ProviderScope, tema, rute awal Splash
├── core/
│   ├── theme/app_theme.dart   # palet biru samudra, ivory, lava; tema kedua game
│   ├── widgets/
│   │   ├── header_layar.dart  # header biru + tombol Kembali
│   │   ├── kartu_menu.dart    # kartu putih ikon emoji + judul + panah
│   │   └── tombol_utama.dart
│   └── utils/format.dart      # format durasi, ukuran MB, persen unduhan
├── data/
│   ├── katalog_video.dart     # 17 video: scene, judul, kategori, deskripsi, ukuran
│   ├── pengunduh_video.dart   # janji layanan unduh resumable .part, verifikasi ukuran
│   ├── pengunduh_video_io.dart# isi Android; mengenali video instalasi lama
│   ├── pengunduh_video_stub.dart # preview web: unduhan tidak tersedia
│   ├── skor_store.dart        # skor tertinggi 2 game (shared_preferences)
│   ├── skor_lama*.dart        # pembaca skor DataStore instalasi Kotlin lama
│   └── urai_datastore.dart    # pengurai file DataStore lama untuk migrasi skor
├── domain/
│   ├── logika_tas.dart        # pool, skor, bonus, target level (murni, teruji)
│   ├── logika_jalur.dart      # graf, pembangkitan, jaminan menang, skor
│   └── data_simulasi.dart     # 11 bab, pilihan, penjelasan, pitch pembicara
└── features/
    ├── splash/                # logo, unduh 3 video pertama, Lewati, Coba Lagi
    ├── beranda/               # banner slider + 3 kartu menu + catatan resmi
    ├── video/                 # kategori, daftar gaya YouTube, pemutar
    ├── simulasi/              # pilih skenario, panggung CustomPaint, chip, TTS
    └── game/                  # menu game, Tas Siaga, Jalur Aman
```

Paket (versi dipin persis di `pubspec.yaml`): `flutter_riverpod` 3.5.0 (state), `video_player` 2.14.1 (putar file lokal), `dio` 5.11.1 (unduh resumable header Range), `flutter_tts` 4.2.5 (suara karakter id-ID), `shared_preferences` 2.5.6 (skor tertinggi), `path_provider` 2.1.6 (folder dokumen aplikasi). Getar memakai `HapticFeedback` bawaan Flutter. Ikon launcher logo latar putih masuk zona aman ikon adaptif. Portrait terkunci, kecuali layar penuh pemutar video yang memaksa landscape.

Identitas Android: applicationId `com.rintan.vulkara` (sama persis versi Kotlin, termasuk build debug — akhiran `.flutter` masa pengecekan paritas sudah dilepas pada peralihan final), minSdk 26 (Android 8.0 ke atas), label "Vulkara". Izin hanya internet, status jaringan, dan getar.

Logika game dipisah dari tampilan. `domain/` murni Dart tanpa widget: aturan skor, pool barang, pembangkitan jalur, dan jaminan jalur bisa dimenangkan diuji unit test (75 test: logika Tas/Jalur, katalog, data simulasi, skor, pengunduh, widget Splash/Beranda/Video/Simulasi). Tiga adegan digambar `CustomPainter` (panggung simulasi, papan tas, peta jalur) dengan koordinat proporsional yang sama seperti HTML aslinya — bukan WebView.

## 2. Aliran data

Tidak ada API dan tidak ada database server. Satu-satunya unduhan adalah file MP4 dari repo workspace publik (owner `rintanzlhn`):

```text
https://raw.githubusercontent.com/rintanzlhn/workspace-vulkara/master/video/fix%20<scene>.mp4
```

Metadata 17 video (judul, kategori, deskripsi, durasi 15 detik, ukuran byte, thumbnail) terbundel di aplikasi, jadi daftar video tampil penuh tanpa internet. Tiga video pertama diunduh saat aplikasi pertama dibuka dari Splash (progress tampil sejak unduhan pertama, kesiapan dicek dari ukuran file yang persis katalog). Video lain diunduh saat pertama dibuka di pemutar. Setelah tersimpan, video diputar dari file lokal. Detail penyimpanan ada di `DATABASE.md`.

Suara simulasi memakai `flutter_tts` berbahasa Indonesia (id-ID), autoplay pembuka tiap bab, rate dan pitch per pembicara, chip terkunci selama bicara, tombol Suara aktif dan Ulangi suara. Tidak ada file audio di aplikasi. Di preview web, TTS mengikuti kemampuan browser dan unduhan video tidak tersedia (pesan jujur ditampilkan); preview hanya alat cek tampilan, bukan pengganti testing HP.

Level I, II, III di Pilih Skenario berfungsi sebagai titik mulai simulasi: Level I mulai bab Normal, Level II mulai bab Waspada, Level III mulai bab Siaga. Bab sebelum titik mulai dilewati; urutan dan teks bab sisanya sama persis.

## 3. Migrasi data instalasi lama

Skor tertinggi dan video terunduh dari instalasi Kotlin lama dimigrasikan, bukan mulai bersih. Syaratnya aplikasi Flutter dipasang menimpa instalasi lama dengan applicationId dan tanda tangan yang sama. Skor lama dibaca sekali dari file DataStore lama (`filesDir/datastore/skor_vulkara.preferences_pb`, satu tingkat di atas folder dokumen Flutter `filesDir/app_flutter`) lalu rekor yang lebih tinggi dibawa ke `shared_preferences`. Video lama di `filesDir/video/` yang ukurannya persis katalog dipakai di tempat tanpa diunduh ulang.

## 4. Yang tidak berubah dari versi Kotlin dan HTML

Migrasi mengganti teknologi, bukan produk:

1. Urutan 10 layar storyboard, tanpa bottom navigation, tanpa akun, admin, dan kuis.
2. Palet biru samudra `#0E4D92`, biru tua `#0A3566`, biru muda `#DCEEFF`, ivory `#FAF7F2`, lava `#C2410C`, oranye HTML `#E8590C`, dan tema krem kedua game.
3. Label ramah SMP persis seperti sebelumnya, termasuk status unduhan dan skor.
4. List video gaya YouTube, opening game persis HTML, HUD pil putih.
5. Logika simulasi dan game persis HTML: data, urutan, skor, timer, nyawa, pengacakan, syarat menang dan kalah, umpan balik, teks.
6. Video unduh-cache, 3 video pertama saat pertama dibuka, sisanya saat dibuka.
7. Skor tertinggi Tas Siaga dicatat saat misi v2 selesai; Jalur Aman setiap level selesai. Rekor hanya naik.
8. Ikon launcher logo latar putih, tidak terpotong masker ikon.

Dua perbaikan dari audit ikut masuk: progress bar Splash tampil sejak unduhan pertama, dan cek kesiapan Splash memakai verifikasi ukuran persis.

## 5. CI/CD dan preview

Dua workflow GitHub Actions: `testing.yml` (`flutter analyze --no-fatal-infos` dan `flutter test`) dan `build-apk-release.yml` (workflow debug dihapus 27 Des 2026 atas perintah user; sisakan testing + release). Push master menjalankan testing dulu; build release menyusul lewat `workflow_run` hanya bila testing commit yang sama lulus. Versi otomatis: versionCode dari nomor run, versionName `1.0-<commit pendek>`, artifact `vulkara-release-<commit>-<abi>`. Release ditandatangani 4 secret keystore yang diisi Rizky sendiri; tanpa secret, workflow release selesai dengan peringatan dan tanpa APK.

Preview web dibangun dari master (`flutter build web --release`) dan dionlinekan ke https://vulkara.6666.web.id untuk melihat tampilan dan testing tanpa install HP.
