# ARSITEKTUR SISTEM VULKARA

Dokumen ini mencatat arsitektur aplikasi Vulkara yang berjalan sekarang (Kotlin, master `18bc966`) dan arsitektur targetnya setelah diganti total ke Flutter. Isinya bahan acuan migrasi sekaligus bahan Bab IV skripsi. Bila dokumen ini berbeda dengan kode, kode yang menang dan dokumen ini yang diperbaiki.

Vulkara adalah aplikasi edukasi mitigasi erupsi Gunung Anak Krakatau untuk siswa SMP. Isinya tiga menu: Video Materi (17 video pendek), Simulasi Animasi (11 bab keputusan dengan suara karakter), dan Game Edukasi (Tas Siaga dan Jalur Aman). Aplikasi tidak punya akun, admin, kuis, dan server sendiri.

---

## 1. Arsitektur sekarang: Kotlin native

Satu modul `:app`, satu Activity, layar berupa Fragment yang ditumpuk. Tidak ada bottom navigation. Navigasi memakai tombol Kembali di header dan tombol Kembali sistem.

```text
app/src/main/java/com/rintan/vulkara/
├── MainActivity.kt            # wadah tunggal, inset safe-area, tumpukan fragment
├── ui/
│   ├── Ui.kt                  # komponen bersama: header, kartu menu, tombol, palet Warna
│   ├── SplashFragment.kt      # logo, unduh 3 video pertama, masuk Beranda
│   └── HomeFragment.kt        # Beranda: banner slider + 3 kartu menu
├── video/
│   ├── KategoriVideoFragment.kt
│   ├── DaftarVideoFragment.kt # daftar gaya YouTube
│   └── PemutarVideoFragment.kt# Media3 ExoPlayer, layar penuh landscape
├── simulasi/
│   ├── PilihSkenarioFragment.kt
│   ├── SimulasiFragment.kt    # alur bab, chip pilihan, TTS
│   ├── SimulasiCanvasView.kt  # adegan pantai digambar Canvas
│   └── SimulasiData.kt        # teks 11 bab, pilihan, penjelasan
├── game/
│   ├── GameMenuFragment.kt    # 2 kartu game + skor tertinggi
│   ├── TasSiagaFragment.kt    # fase opening, main, hasil
│   ├── TasCanvasView.kt
│   ├── TasData.kt + LogikaTas.kt
│   ├── JalurAmanFragment.kt
│   ├── JalurCanvasView.kt
│   └── JalurData.kt + LogikaJalur.kt
└── data/
    ├── VideoData.kt           # katalog 17 video terbundel di kode
    ├── PengunduhVideo.kt      # unduh MP4 resumable, verifikasi ukuran
    └── SkorStore.kt           # DataStore skor tertinggi 2 game
```

Toolchain: Gradle 8.13, AGP 8.13.2, Kotlin 2.0.21, JVM 17, compileSdk dan targetSdk 36, minSdk 26, applicationId `com.rintan.vulkara`. Dependensi utama: AndroidX (core-ktx 1.17.0, appcompat, material, fragment-ktx, recyclerview, viewpager2), Media3 ExoPlayer dan UI 1.8.0, OkHttp 4.12.0, DataStore Preferences 1.1.7, coroutines 1.8.1. Font sans sistem, portrait terkunci kecuali layar penuh pemutar video.

Logika game dipisah dari tampilan. `LogikaTas.kt` dan `LogikaJalur.kt` berisi aturan skor, pool barang, pembangkitan jalur, dan jaminan jalur bisa dimenangkan. Keduanya diuji unit test (`LogikaGameTest`, `VideoDataTest`, `KerangkaTest`). Canvas hanya menggambar keadaan dan menerima ketukan.

Ada juga branch `webview` (`b430681`) sebagai versi pembanding yang bisa dipasang berdampingan: applicationId `com.rintan.vulkara.webview`, nama "Vulkara WebView". Di branch itu simulasi dan kedua game memakai file HTML asli di WebView, skor tertinggi tidak disimpan, dan layar Pilih Skenario tidak ada. Beranda dan Video Materi sama dengan master. Branch ini bukan acuan migrasi, hanya pembanding tampilan dan logika HTML.

## 2. Aliran data sekarang

Tidak ada API dan tidak ada database server. Satu-satunya unduhan adalah file MP4 dari repo workspace publik:

```text
https://raw.githubusercontent.com/rzkyfhrzi21/workspace-vulkara/master/video/fix%20<scene>.mp4
```

Metadata 17 video (judul, kategori, deskripsi, durasi 15 detik, ukuran byte, thumbnail) terbundel di aplikasi, jadi daftar video tampil penuh tanpa internet. Tiga video pertama diunduh saat aplikasi pertama dibuka dari Splash. Video lain diunduh saat pertama dibuka di pemutar. Setelah tersimpan, video diputar dari file lokal. Detail penyimpanan ada di `DATABASE.md`.

Suara simulasi memakai TextToSpeech bawaan Android berbahasa Indonesia. Tidak ada file audio di aplikasi.

## 3. Arsitektur target: Flutter

Targetnya satu basis kode Flutter untuk Android, dengan desain dan logika yang sama persis dengan versi Kotlin master. Struktur folder mengikuti pola feature-first seperti proyek Juragan Kos, disesuaikan isi Vulkara:

```text
lib/
├── main.dart                  # entry point, ProviderScope, tema, rute awal Splash
├── core/
│   ├── theme/
│   │   └── app_theme.dart     # palet biru samudra, ivory, lava; radius; tipografi
│   ├── widgets/
│   │   ├── header_layar.dart  # header biru + tombol Kembali
│   │   ├── kartu_menu.dart    # kartu putih ikon emoji + judul + panah
│   │   └── tombol_utama.dart
│   └── utils/
│       └── format.dart        # format durasi, ukuran MB, persen unduhan
├── data/
│   ├── katalog_video.dart     # 17 video: scene, judul, kategori, deskripsi, ukuran
│   ├── pengunduh_video.dart   # unduh resumable .part, verifikasi ukuran
│   └── skor_store.dart        # skor tertinggi 2 game
├── domain/
│   ├── logika_tas.dart        # pool, skor, bonus, target level (murni, teruji)
│   ├── logika_jalur.dart      # graf, pembangkitan, jaminan menang, skor
│   └── data_simulasi.dart     # 11 bab, pilihan, penjelasan, pitch pembicara
└── features/
    ├── splash/                # logo, unduh 3 video pertama, Lewati, Coba Lagi
    ├── beranda/               # banner slider + 3 kartu menu + catatan resmi
    ├── video/                 # kategori, daftar gaya YouTube, pemutar
    ├── simulasi/              # pilih skenario, panggung CustomPaint, chip, TTS
    └── game/                 # menu game, Tas Siaga, Jalur Aman
```

Aturan pemisahannya sama dengan Kotlin: `domain/` murni Dart tanpa widget, supaya aturan skor dan pembangkitan jalur bisa diuji unit test dan dikutip ke skripsi. Tiga adegan yang sekarang digambar Canvas (panggung simulasi, grid dan slot tas, peta jalur) menjadi `CustomPainter` dengan koordinat proporsional yang sama.

Pilihan paket yang diusulkan, menunggu persetujuan Rizky sebelum dipasang:

| Kebutuhan | Paket usulan | Alasan |
|---|---|---|
| State | `flutter_riverpod` | Sama dengan Juragan Kos, satu pola untuk semua proyek |
| Putar video lokal | `video_player` | Cukup untuk file lokal, kontrol dibuat sendiri agar sama dengan desain |
| Unduh resumable | `dio` | Header Range, progress, dan batal unduhan tersedia |
| Suara karakter | `flutter_tts` | Bahasa id-ID, rate, dan pitch per pembicara |
| Skor tertinggi | `shared_preferences` | Dua angka saja, tidak perlu database |
| Folder file video | `path_provider` | Folder dokumen aplikasi, setara filesDir Android |
| Getar | `vibration` atau `HapticFeedback` bawaan | Umpan balik tas penuh dan jalur tertutup |

## 4. Yang tidak berubah saat migrasi

Migrasi mengganti teknologi, bukan produk. Hal berikut wajib sama persis dan menjadi syarat selesai tiap paket kerja:

1. Urutan 10 layar storyboard, tanpa bottom navigation, tanpa akun, admin, dan kuis.
2. Palet biru samudra `#0E4D92`, biru tua `#0A3566`, ivory `#FAF7F2`, lava `#C2410C`, dan tema krem kedua game.
3. Label ramah SMP persis seperti sekarang, termasuk status unduhan dan skor.
4. List video gaya YouTube, opening game persis HTML, HUD pil putih.
5. Logika simulasi dan game persis HTML dan Kotlin: data, urutan, skor, timer, nyawa, pengacakan, syarat menang dan kalah, umpan balik, teks.
6. Video unduh-cache dari URL yang sama, 3 video pertama saat pertama dibuka, sisanya saat dibuka.
7. Skor tertinggi dicatat setiap level selesai, tidak harus tamat.
8. Ikon launcher logo latar putih, tidak terpotong masker ikon.

Dua kejanggalan versi Kotlin perlu keputusan sadar sebelum migrasi, dicatat di `DECISIONS.md`: progress bar Splash tidak tampil pada unduhan pertama, dan pilihan Level I, II, III di Pilih Skenario tidak memengaruhi jalannya simulasi.

## 5. CI/CD

Sekarang ada tiga workflow GitHub Actions dengan pola yang sama di semua proyek mobile Rizky: `testing.yml` (unit test dan lint), `build-apk-debug.yml`, dan `build-apk-release.yml`. Push master menjalankan testing dulu. Build debug dan release hanya berjalan bila testing commit yang sama lulus. Versi otomatis: versionCode dari nomor run, versionName memuat commit pendek, nama artifact memuat commit. Release ditandatangani 4 secret keystore yang diisi Rizky sendiri. Tanpa secret, workflow release selesai dengan peringatan dan tanpa APK.

Versi Flutter memakai pola yang sama persis, perintahnya diganti `flutter test`, `flutter analyze`, dan `flutter build apk`. Detail paket kerjanya ada di plan migrasi `docs/superpowers/plans/2026-12-16-migrasi-flutter-vulkara.md`.
