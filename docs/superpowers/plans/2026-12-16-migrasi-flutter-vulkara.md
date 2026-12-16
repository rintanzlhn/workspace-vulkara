# Migrasi Flutter Vulkara Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Mengganti total aplikasi Vulkara Kotlin menjadi Flutter dengan desain, label, dan logika yang sama persis dengan master Kotlin `18bc966`.

**Architecture:** Satu basis kode Flutter, target utama Android plus build web untuk preview online di `vulkara.6666.web.id`, struktur feature-first. Logika game dan data simulasi murni Dart di `lib/domain/`, penyimpanan dan unduhan di `lib/data/`, layar di `lib/features/`, tema dan komponen bersama di `lib/core/`. Tiga adegan Canvas Kotlin menjadi CustomPainter. Acuan paritas adalah `docs/ARSITEKTUR.md`, `docs/DAFTAR_HALAMAN.md`, `docs/DATABASE.md`, dan `docs/DECISIONS.md` di repo workspace.

**Tech Stack:** Flutter, Dart, flutter_riverpod, video_player, dio, flutter_tts, shared_preferences, path_provider.

## Global Constraints

- Acuan desain dan logika: Kotlin master `18bc966` dan 3 HTML game di repo workspace `docs/`.
- Palet: biru samudra `#0E4D92`, biru tua `#0A3566`, biru muda `#DCEEFF`, ivory `#FAF7F2`, lava `#C2410C`, teks `#1C2B3A`, redup `#5B6B7F`, oranye HTML game `#E8590C`.
- 10 layar storyboard, tanpa bottom navigation, tanpa akun, admin, dan kuis.
- Label UI ramah SMP disalin persis dari versi Kotlin, termasuk status unduhan dan skor.
- URL video: `https://raw.githubusercontent.com/rintanzlhn/workspace-vulkara/master/video/fix%20<scene>.mp4` (owner repo workspace pindah ke akun klien rintanzlhn, tetap publik, Rizky collaborator dengan akses push terverifikasi API; URL lama rzkyfhrzi21 masih membalas 200).
- Skor tertinggi dicatat setiap level selesai, hanya naik, kunci `skor_tertinggi_tas_siaga` dan `skor_tertinggi_jalur_aman`.
- Setiap revisi memakai skill Antislop dan Superpowers.
- Keystore dan 4 secret GitHub diisi Rizky sendiri. Jangan pernah meminta file atau password keystore.
- Testing manual di HP adalah langkah akhir. Build hijau belum berarti selesai.
- Keputusan Rizky 2026-12-16 19:40 WIB (`docs/DECISIONS.md` bagian 4): repo sama app-vulkara, branch `kotlin` dari master `18bc966` menyimpan versi Kotlin Canvas (sudah dibuat dan ter-push), branch `webview` tetap, Flutter dikerjakan di branch `flutter` dari master sesudah branch `kotlin` aman.
- State management Riverpod. Level I, II, III berfungsi sebagai titik mulai simulasi.
- Preview web online di `vulkara.6666.web.id` untuk melihat tampilan dan testing tanpa install HP atau lokal. Prasyarat: domain `6666.web.id` selesai masuk Cloudflare dan nameserver berubah (sedang dikerjakan Rizky). Jangan sentuh nginx atau tunnel sebelum nameserver aktif.
- Skor tertinggi dan video terunduh instalasi Kotlin lama dimigrasikan, bukan mulai bersih.
- Simulasi dan kedua game dari HTML5 menjadi Flutter native: CustomPaint plus animasi Flutter, logika persis HTML, bukan WebView.
- Langkah penutup wajib: sesudah paritas Flutter terbukti dan master beralih, file MD yang mengandung Kotlin (ARSITEKTUR, DAFTAR_HALAMAN, DATABASE, DECISIONS) diperbarui menjadi Flutter, sejarah Kotlin cukup disebut sebagai branch `kotlin`, lalu commit dan push ke repo workspace.

---

## Peta file

```text
lib/main.dart
lib/core/theme/app_theme.dart
lib/core/widgets/header_layar.dart
lib/core/widgets/kartu_menu.dart
lib/core/widgets/tombol_utama.dart
lib/core/utils/format.dart
lib/data/katalog_video.dart
lib/data/pengunduh_video.dart
lib/data/skor_store.dart
lib/domain/data_simulasi.dart
lib/domain/logika_tas.dart
lib/domain/logika_jalur.dart
lib/features/splash/splash_page.dart
lib/features/beranda/beranda_page.dart
lib/features/video/kategori_video_page.dart
lib/features/video/daftar_video_page.dart
lib/features/video/pemutar_video_page.dart
lib/features/simulasi/pilih_skenario_page.dart
lib/features/simulasi/simulasi_page.dart
lib/features/simulasi/panggung_simulasi.dart
lib/features/game/menu_game_page.dart
lib/features/game/tas_siaga_page.dart
lib/features/game/papan_tas.dart
lib/features/game/jalur_aman_page.dart
lib/features/game/peta_jalur.dart
test/logika_tas_test.dart
test/logika_jalur_test.dart
test/katalog_video_test.dart
test/data_simulasi_test.dart
.github/workflows/testing.yml
.github/workflows/build-apk-debug.yml
.github/workflows/build-apk-release.yml
```

Aset yang disalin dari repo Kotlin dan workspace: thumbnail 17 scene, logo putih dan logo berwarna latar putih untuk ikon, tanpa mengubah file HTML dan MP4.

---

### Task 0: Keputusan dan kerangka proyek

**Files:**
- Create: proyek Flutter di branch `flutter` repo app-vulkara
- Modify: `pubspec.yaml`, `android/app/build.gradle.kts`, `android/app/src/main/AndroidManifest.xml`

**Interfaces:**
- Consumes: jawaban Rizky atas pertanyaan terbuka `DECISIONS.md` bagian 4.
- Produces: proyek Flutter yang ter-build debug, applicationId debug berakhiran `.flutter` agar bisa dipasang berdampingan dengan versi Kotlin, nama aplikasi Vulkara, portrait terkunci, izin internet dan getar.

- [x] **Step 1: Keputusan Rizky tercatat**

Sudah dijawab Rizky 2026-12-16 19:40 WIB dan dicatat di `DECISIONS.md` nomor 19, 23-30. Branch `kotlin` sudah dibuat dari master `18bc966` dan ter-push sebagai penyimpan Kotlin; branch `webview` tetap di `b430681`.

- [ ] **Step 2: Buat branch dan scaffold**

Run: dari master (sesudah branch `kotlin` aman ter-push) `git checkout -b flutter` lalu `flutter create --org com.rintan --project-name vulkara .` di folder repo terpisah, salin hasilnya ke branch tanpa menimpa folder `.github` lama sebelum Task 8.
Expected: `flutter analyze` bersih pada proyek bawaan.

- [ ] **Step 3: Pasang dependensi yang disetujui**

Run: `flutter pub add flutter_riverpod video_player dio flutter_tts shared_preferences path_provider`
Expected: `pubspec.yaml` memuat keenam paket, `flutter pub get` sukses.

- [ ] **Step 4: Atur identitas aplikasi**

applicationId `com.rintan.vulkara` dengan akhiran `.flutter` pada build debug, label Vulkara, ikon logo latar putih masuk zona aman, portrait terkunci.
Run: `flutter build apk --debug`
Expected: APK debug jadi dan bisa dipasang berdampingan dengan versi Kotlin.

- [ ] **Step 5: Commit**

Run: `git add -A && git commit -m "feat(flutter): kerangka proyek migrasi Vulkara"`

### Task 1: Tema dan komponen bersama

**Files:**
- Create: `lib/core/theme/app_theme.dart`, `lib/core/widgets/header_layar.dart`, `lib/core/widgets/kartu_menu.dart`, `lib/core/widgets/tombol_utama.dart`, `lib/core/utils/format.dart`
- Test: `test/format_test.dart`

**Interfaces:**
- Consumes: palet dan ukuran komponen dari `DAFTAR_HALAMAN.md` bagian 2.
- Produces: `WarnaVulkara` berisi konstanta warna, `HeaderLayar({required String judul})`, `KartuMenu({required String emoji, required Color warnaIkon, required String judul, required String subjudul, required VoidCallback onTap, bool terpilih})`, `TombolUtama({required String label, required VoidCallback onTap, Color warna})`, `formatUkuranMb(int byte)`, `formatDurasi(int detik)`.

- [ ] **Step 1: Tulis test format yang gagal**

Test `formatUkuranMb(27073916)` menghasilkan `27 MB` dan `formatDurasi(15)` menghasilkan `0:15`, sama dengan tampilan Kotlin.
Run: `flutter test test/format_test.dart`
Expected: FAIL karena fungsi belum ada.

- [ ] **Step 2: Implementasi tema, komponen, dan format**

Warna persis palet global. Kartu menu radius 20, kotak ikon 64, judul 19, subjudul 14, lingkaran panah 34, keadaan terpilih garis biru 2 dan centang. Header biru samudra, tombol Kembali bergaris putih, judul putih bold 18.
Run: `flutter test test/format_test.dart && flutter analyze`
Expected: PASS dan analyze bersih.

- [ ] **Step 3: Commit**

Run: `git add lib/core test/format_test.dart && git commit -m "feat(flutter): tema biru samudra dan komponen bersama"`

### Task 2: Data katalog, unduhan, dan skor

**Files:**
- Create: `lib/data/katalog_video.dart`, `lib/data/pengunduh_video.dart`, `lib/data/skor_store.dart`
- Test: `test/katalog_video_test.dart`, `test/skor_store_test.dart`

**Interfaces:**
- Consumes: tabel katalog `DATABASE.md` bagian 4, aturan unduhan bagian 3, aturan skor bagian 2.
- Produces: `class VideoScene {int scene; String judul; String kategori; String deskripsi; int ukuranByte; String get url; String get namaFile;}`, `const katalogVideo` berisi 17 scene, `PengunduhVideo.sudahTerunduh(VideoScene)`, `PengunduhVideo.unduh(VideoScene, {void Function(double persen)? onProgress})` yang resumable dan memverifikasi ukuran, `SkorStore.catatTasLevel(int)`, `SkorStore.catatJalurTotal(int)`, `SkorStore.skorTas()`, `SkorStore.skorJalur()`.

- [ ] **Step 1: Tulis test katalog dan skor yang gagal**

Test katalog berisi 17 scene, kategori terbagi 6, 5, 6, URL scene 1 dan 17 benar, nama file `scene-01.mp4` dan `scene-17.mp4`, total byte 340412655. Test skor: mencatat 50 lalu 30 menghasilkan rekor tetap 50, mencatat 70 menghasilkan 70.
Run: `flutter test test/katalog_video_test.dart test/skor_store_test.dart`
Expected: FAIL karena kelas belum ada.

- [ ] **Step 2: Implementasi katalog, pengunduh, dan skor**

Katalog disalin dari `VideoData.kt` termasuk deskripsi panjang dan ukuran byte persis. Pengunduh menulis `.part`, header Range dari ukuran `.part`, lanjut hanya pada balasan 206, verifikasi ukuran persis, gagal ukuran menghapus `.part`, putus koneksi mempertahankan `.part`. Skor memakai shared_preferences dengan kunci yang sama dan aturan hanya naik. Migrasi data lama: baca skor DataStore instalasi Kotlin dan kenali file video cache lama di folder aplikasi yang sama (applicationId dan signing sama pada peralihan final), salin atau pakai di tempat tanpa unduh ulang; video yang ukurannya persis katalog dianggap sudah terunduh.
Run: `flutter test test/katalog_video_test.dart test/skor_store_test.dart`
Expected: PASS.

- [ ] **Step 3: Commit**

Run: `git add lib/data test/katalog_video_test.dart test/skor_store_test.dart && git commit -m "feat(flutter): katalog video, pengunduh resumable, skor tertinggi"`

### Task 3: Splash dan Beranda

**Files:**
- Create: `lib/features/splash/splash_page.dart`, `lib/features/beranda/beranda_page.dart`, `lib/main.dart`
- Modify: `pubspec.yaml` untuk aset logo dan thumbnail

**Interfaces:**
- Consumes: `PengunduhVideo` dan `katalogVideo` dari Task 2, komponen Task 1.
- Produces: rute awal Splash yang masuk Beranda, Beranda dengan banner 3 halaman dan 3 kartu menu menuju halaman Task 4, 5, dan 6.

- [ ] **Step 1: Implementasi Splash**

Logo putih, judul, slogan, progress unduhan 3 video pertama tampil sejak awal, status persen, tombol Lewati dan Coba Unduh Lagi, label persis `DAFTAR_HALAMAN.md`. Cek kesiapan memakai verifikasi ukuran persis sesuai keputusan Task 0.
Run: `flutter analyze`
Expected: bersih.

- [ ] **Step 2: Implementasi Beranda**

Judul VULKARA, slogan, banner slider geser manual 3 halaman berisi teks persis, indikator titik, `Mau belajar apa hari ini?`, tiga kartu menu, catatan sumber resmi, teks versi.
Run: `flutter build apk --debug`
Expected: APK jadi, Splash dan Beranda tampil sama dengan versi Kotlin saat dicek manual.

- [ ] **Step 3: Commit**

Run: `git add lib/features/splash lib/features/beranda lib/main.dart pubspec.yaml assets && git commit -m "feat(flutter): splash unduh video awal dan beranda"`

### Task 4: Video Materi

**Files:**
- Create: `lib/features/video/kategori_video_page.dart`, `lib/features/video/daftar_video_page.dart`, `lib/features/video/pemutar_video_page.dart`

**Interfaces:**
- Consumes: `katalogVideo`, `PengunduhVideo`, komponen Task 1.
- Produces: alur Kategori ke Daftar ke Pemutar, pemutar file lokal dengan layar penuh landscape.

- [ ] **Step 1: Implementasi kategori dan daftar gaya YouTube**

Tiga kartu kategori dengan label persis. Baris daftar tanpa kartu: thumbnail 16:9 kiri, lencana nomor, badge `0:15`, judul maks 2 baris, status hijau atau redup persis label Kotlin. Status disegarkan saat kembali dari pemutar.
Run: `flutter analyze`
Expected: bersih.

- [ ] **Step 2: Implementasi pemutar**

Video terunduh langsung berputar dari file lokal. Belum terunduh menampilkan status dan persen unduhan, gagal menampilkan tombol Coba Unduh Lagi. Kontrol putar, jeda, bilah durasi. Tombol `Tonton Layar Penuh` memaksa landscape dan menyembunyikan bilah sistem, Kembali keluar layar penuh dulu, posisi putar tidak reset. Deskripsi scene tampil di bawah pemutar.
Run: `flutter build apk --debug`
Expected: APK jadi.

- [ ] **Step 3: Commit**

Run: `git add lib/features/video && git commit -m "feat(flutter): video materi gaya YouTube dan pemutar layar penuh"`

### Task 5: Simulasi Animasi dan TTS

**Files:**
- Create: `lib/domain/data_simulasi.dart`, `lib/features/simulasi/pilih_skenario_page.dart`, `lib/features/simulasi/simulasi_page.dart`, `lib/features/simulasi/panggung_simulasi.dart`
- Test: `test/data_simulasi_test.dart`

**Interfaces:**
- Consumes: teks 11 bab dari `SimulasiData.kt` dan HTML simulasi, komponen Task 1.
- Produces: `class BabSimulasi` berisi badge, pembuka, misi, pilihan benar dan salah beserta penjelasan dan efek, penutup, kebutuhan jawaban; daftar 11 bab; halaman simulasi dengan TTS id-ID.

- [ ] **Step 1: Tulis test data simulasi yang gagal**

Test jumlah bab 11, kebutuhan jawaban berurutan 0, 1, 1, 2, 4, 1, 1, 1, 1, 1, 1, bab terakhir satu pilihan benar, rangkuman 5 poin.
Run: `flutter test test/data_simulasi_test.dart`
Expected: FAIL karena data belum ada.

- [ ] **Step 2: Salin data dan implementasi panggung**

Teks disalin persis, tidak diringkas. Panggung CustomPaint menggambar langit, laut, pasir, gunung, cincin radius 2 km dan 5 km, rumah, dermaga, perahu, bendera titik kumpul, Rintan dan Rizal, lencana status, hujan abu saat erupsi. Gerakan halus mengikuti refresh layar.
Run: `flutter test test/data_simulasi_test.dart`
Expected: PASS.

- [ ] **Step 3: Implementasi alur bab dan TTS**

Pilih Skenario tiga kartu Level I, II, III berfungsi sebagai titik mulai: Level I mulai bab Normal, Level II mulai bab Waspada, Level III mulai bab Siaga; bab sebelum titik mulai dilewati, urutan dan teks bab sisanya sama persis. Panel titik kemajuan, avatar pembicara, narasi, misi, chip pilihan. TTS bahasa Indonesia rate dan pitch per pembicara sama dengan Kotlin, autoplay pembuka tiap bab, chip terkunci selama bicara, tombol Suara aktif dan Ulangi suara berperilaku sama, tombol lanjut muncul setelah penutup selesai dibacakan.
Run: `flutter analyze && flutter build apk --debug`
Expected: bersih dan APK jadi.

- [ ] **Step 4: Commit**

Run: `git add lib/domain/data_simulasi.dart lib/features/simulasi test/data_simulasi_test.dart && git commit -m "feat(flutter): simulasi 11 bab dengan suara karakter"`

### Task 6: Tas Siaga

**Files:**
- Create: `lib/domain/logika_tas.dart`, `lib/features/game/menu_game_page.dart`, `lib/features/game/tas_siaga_page.dart`, `lib/features/game/papan_tas.dart`
- Test: `test/logika_tas_test.dart`

**Interfaces:**
- Consumes: aturan Tas Siaga `DECISIONS.md` dan audit logika Kotlin, `SkorStore` Task 2.
- Produces: `buatPoolTas(int level, Random acak)` berisi tepat 8 barang penting, `hitungSkorTas(List<Barang> isi, double sisaDetik)` menghasilkan skor akhir dan bonus, halaman menu game dan Tas Siaga tiga fase.

- [ ] **Step 1: Tulis test logika yang gagal**

Test pool tiap level berisi tepat 8 penting dan jumlah tampil 12, 15, 18. Test skor: isi 8 penting dengan sisa 10 detik menghasilkan 80 tambah bonus 25. Test target level 40, 55, 65 dan waktu 30, 22, 16.
Run: `flutter test test/logika_tas_test.dart`
Expected: FAIL karena logika belum ada.

- [ ] **Step 2: Implementasi logika dan halaman**

Opening persis HTML. Main: pil HUD level, skor, waktu; bar lava; grid barang 3 kolom; area tas 8 slot; ketuk masuk dan keluar dengan animasi meluncur; tas penuh bergetar. Timer tick 0,25 detik. Hasil: rincian poin dan alasan, barang tertinggal, kartu tip, tombol lanjut dan Main dari Awal. Skor dicatat setiap level selesai.
Run: `flutter test test/logika_tas_test.dart && flutter analyze`
Expected: PASS dan bersih.

- [ ] **Step 3: Commit**

Run: `git add lib/domain/logika_tas.dart lib/features/game/menu_game_page.dart lib/features/game/tas_siaga_page.dart lib/features/game/papan_tas.dart test/logika_tas_test.dart && git commit -m "feat(flutter): game Tas Siaga paritas HTML"`

### Task 7: Jalur Aman

**Files:**
- Create: `lib/domain/logika_jalur.dart`, `lib/features/game/jalur_aman_page.dart`, `lib/features/game/peta_jalur.dart`
- Test: `test/logika_jalur_test.dart`

**Interfaces:**
- Consumes: graf, level, dan aturan rintangan dari audit logika Kotlin, `SkorStore` Task 2.
- Produces: `buatSusunanJalur(int level, Random acak)` yang menjamin rute menang tercepat tidak lebih dari 72 persen waktu level, `hitungSkorLevelJalur(...)` dan `bintangJalur(int skorLevel)`, halaman Jalur Aman tiga fase.

- [ ] **Step 1: Tulis test logika yang gagal**

Test graf 11 titik dan 16 jalur. Test susunan 200 kali acak per level selalu punya rute menang dalam batas jaminan. Test bintang: 250 menghasilkan 3, 170 menghasilkan 2, di bawahnya 1. Test skor menang memakai rumus skor jalur tambah 100 tambah bonus waktu, titik, dan warga.
Run: `flutter test test/logika_jalur_test.dart`
Expected: FAIL karena logika belum ada.

- [ ] **Step 2: Implementasi logika dan halaman**

Opening persis HTML termasuk kartu Yang bikin sulit. Main: pil HUD nyawa, waktu, skor; peta CustomPaint koordinat viewBox 340x420, titik berkedip, garis awan panas turun kontinu, ikon rintangan dan warga, kartu pesan, legenda. Aturan rintangan, penalti, jemput warga, nyawa 3, skor kumulatif persis Kotlin. Hasil menang dan gagal persis label Kotlin. Skor dicatat setiap menang level.
Run: `flutter test test/logika_jalur_test.dart && flutter analyze`
Expected: PASS dan bersih.

- [ ] **Step 3: Commit**

Run: `git add lib/domain/logika_jalur.dart lib/features/game/jalur_aman_page.dart lib/features/game/peta_jalur.dart test/logika_jalur_test.dart && git commit -m "feat(flutter): game Jalur Aman paritas HTML"`

### Task 8: CI/CD tiga workflow

**Files:**
- Modify: `.github/workflows/testing.yml`, `.github/workflows/build-apk-debug.yml`, `.github/workflows/build-apk-release.yml`

**Interfaces:**
- Consumes: pola workflow Kotlin sekarang.
- Produces: testing menjalankan `flutter test` dan `flutter analyze`, build debug dan release hanya setelah testing commit sama lulus, artifact `vulkara-debug-<commit>` dan `vulkara-release-<commit>`, versi otomatis memuat commit.

- [ ] **Step 1: Tulis ulang tiga workflow**

Trigger dan gerbang testing sama persis pola lama. Release memakai 4 secret keystore yang sama, tanpa secret selesai dengan peringatan dan tanpa APK. Push branch flutter menjalankan testing dan build debug agar bisa dicek berdampingan.
Run: push branch flutter, pantau run lewat API Actions.
Expected: testing dan build debug hijau, artifact debug tersedia.

- [ ] **Step 2: Preview web vulkara.6666.web.id**

Build web Flutter (`flutter build web`) dionlinekan ke `vulkara.6666.web.id` untuk preview tampilan dan testing tanpa install HP. Gerbangnya prasyarat Rizky: domain `6666.web.id` selesai masuk Cloudflare dan nameserver berubah. Sebelum itu jangan sentuh nginx atau tunnel. Di web, unduhan video dan TTS mengikuti kemampuan browser; preview adalah alat cek tampilan, bukan pengganti testing HP akhir.
Expected: sesudah nameserver aktif, `https://vulkara.6666.web.id` menampilkan Beranda Flutter.

- [ ] **Step 3: Commit**

Run: `git add .github/workflows && git commit -m "ci(flutter): testing, build debug, build release pola sama"`

### Task 9: Paritas, black-box, dan peralihan

**Files:**
- Modify: `docs/BLACK_BOX_VULKARA.md` di repo workspace bila checklist berubah
- Modify: `docs/DECISIONS.md` untuk menandai migrasi selesai

**Interfaces:**
- Consumes: seluruh Task 0 sampai 8.
- Produces: bukti paritas desain dan logika, keputusan peralihan master.

- [ ] **Step 1: Cek paritas layar per layar**

Bandingkan APK Flutter dan Kotlin berdampingan di HP: 10 layar, label, warna, opening game, list video, suara simulasi, skor per level, unduhan video, layar penuh. Catat selisih sebagai daftar revisi, perbaiki memakai Antislop dan Superpowers.
Expected: tidak ada selisih yang belum diputuskan Rizky.

- [ ] **Step 2: Black-box dan testing HP akhir**

Jalankan checklist `docs/BLACK_BOX_VULKARA.md` pada APK Flutter. Rizky testing manual di HP sebagai langkah akhir.
Expected: semua butir lulus atau kegagalannya dicatat apa adanya.

- [ ] **Step 3: Perbarui dokumen MD dari Kotlin ke Flutter (penutup wajib)**

Sesudah paritas terbukti dan master beralih: ARSITEKTUR.md, DAFTAR_HALAMAN.md, DATABASE.md, DECISIONS.md di repo workspace diperbarui menjadi keadaan Flutter (arsitektur, halaman, penyimpanan, keputusan), sejarah Kotlin cukup disebut sebagai branch `kotlin`. Lalu commit dan push ke repo workspace `rintanzlhn/workspace-vulkara`.
Expected: tidak ada lagi dokumen yang menggambarkan Kotlin sebagai versi berjalan.

- [ ] **Step 4: Peralihan atas perintah Rizky**

Merge branch flutter ke master hanya atas perintah eksplisit Rizky, applicationId debug akhiran dilepas, versi Kotlin dan webview berhenti dikembangkan. Redaksi Bab II disesuaikan bersama klien sesuai `DECISIONS.md` bagian 3.
Run: `git checkout master && git merge flutter` setelah perintah Rizky.
Expected: master berisi Flutter, Actions hijau, artifact release siap bila secret keystore terisi.

## Gerbang berikutnya

Keputusan sudah lengkap (DECISIONS.md bagian 4) dan branch `kotlin` sudah aman ter-push. Gerbang berikutnya adalah perintah Rizky memulai Task 0 Step 2 (scaffold Flutter di branch `flutter`). Preview web menunggu nameserver `6666.web.id` aktif di Cloudflare, itu tidak menghalangi Task 0 sampai 7.
