# DECISIONS VULKARA

Catatan keputusan yang sudah diambil Rizky untuk Vulkara. Tujuannya menghentikan diskusi ulang saat migrasi ke Flutter: keputusan berlabel Beku tidak dibuka kembali tanpa alasan baru dan persetujuan Rizky.

**Terakhir diperbarui:** 2026-12-16

---

## 1. Keputusan beku

| # | Topik | Keputusan | Alasan | Konsekuensi |
|---|---|---|---|---|
| 1 | Pengguna | Siswa SMP, bahasa label ramah dan edukatif | Skripsi klien Rintan Zulhaini, metode ADDIE | Semua label UI memakai bahasa hangat untuk anak SMP |
| 2 | Layar | 10 layar storyboard Tabel 3.3, tombol Kembali plus judul, tanpa bottom navigation | Storyboard klien | Urutan Splash, Beranda, Video, Simulasi, Game tidak diubah |
| 3 | Beranda | Banner slider, label `Mau belajar apa hari ini?`, tiga tombol vertikal Video Materi, Simulasi Animasi, Game Edukasi, catatan sumber resmi | Storyboard dan revisi testing HP | Catatan PVMBG, MAGMA Indonesia, BNPB/BPBD, BMKG selalu tampil |
| 4 | Palet | Biru samudra `#0E4D92`, biru tua `#0A3566`, ivory `#FAF7F2`, lava `#C2410C` | Audit Antislop 16 Des 2026, biru royal lama dinilai jelek dan kontras tombol gagal | Semua layar non-game memakai palet ini, kontras teks lulus WCAG AA |
| 5 | Ikon | Logo versi background putih, diskala masuk zona aman ikon adaptif | Ikon lama logo putih di atas biru dan teks terpotong | Gunung dan teks VULKARA utuh di masker lingkaran dan squircle |
| 6 | Video | 17 video, kategori Sebelum scene 1-6, Saat 7-11, Setelah 12-17, Rangkuman dan Penutup di akhir Setelah | Materi deskripsi scene klien | Metadata dan thumbnail terbundel, daftar tampil offline |
| 7 | Hosting video | File MP4 di repo workspace publik, diunduh aplikasi sendiri dari URL raw GitHub | Perintah Rizky, video sebagai link yang dipanggil aplikasi | Repo workspace harus publik, docs ikut terlihat publik |
| 8 | Unduhan | 3 video pertama saat pertama dibuka dengan Lewati dan Coba Lagi, sisanya unduh-cache saat dibuka, resumable, verifikasi ukuran | Total video sekitar 340 MB, terlalu besar dibundel semua | Pemakaian pertama butuh internet, sesudah itu video lokal |
| 9 | Pemutar | Putar dari file lokal, layar penuh memaksa landscape tanpa rotate manual, tanpa tombol hapus unduhan | Revisi testing HP Rizky | Posisi putar tidak reset saat rotasi |
| 10 | List video | Layout mirip YouTube: thumbnail 16:9 kiri, judul dan status teks kecil kanan, badge durasi di thumbnail | Revisi Rizky, kartu lama dinilai jelek | Tanpa kartu putih besar dan pil status |
| 11 | Simulasi | Alur linear 11 bab Normal, Waspada, Siaga, erupsi, ketuk pilihan, animasi akibat, radius 2 km dan 5 km, titik kumpul, tanpa skor | HTML simulasi asli | Teks bab disalin persis, tidak diringkas |
| 12 | Suara | Suara karakter TextToSpeech bahasa Indonesia, autoplay tiap bab, mute langsung diam, ulangi membacakan dari awal | HTML memakai suara browser, Kotlin memakai TTS Android | Flutter memakai flutter_tts dengan perilaku sama |
| 13 | Tas Siaga | Tas muat 8, waktu terbatas, barang penting dan pengecoh, penjelasan tiap barang, skor +10, +4, -6 plus bonus, skor tidak kumulatif | HTML Tas Siaga asli | Angka level dan target persis HTML |
| 14 | Jalur Aman | 5 level, 3 nyawa, graf 11 titik dan 16 jalur, garis awan panas turun, rintangan acak, jemput warga bonus tetapi langkah melambat, skor kumulatif | HTML Jalur Aman asli | Pembangkitan jalur wajib menjamin ada rute menang |
| 15 | Paritas HTML | Logika, data, urutan, skor, timer, nyawa, pengacakan, syarat menang dan kalah, umpan balik, dan teks sama persis HTML. Opening game juga persis HTML | Perintah Rizky saat konversi Kotlin | Bila storyboard bentrok dengan HTML, logika HTML menang dan storyboard disesuaikan |
| 16 | Skor tertinggi | Dicatat setiap level selesai di kedua game, tidak harus tamat, hanya naik tidak pernah turun | Perintah Rizky 16 Des 2026, menggantikan aturan lama skor saat tamat | Selesai level 1 lalu keluar tetap tampil di menu game |
| 17 | Penyimpanan | Hanya skor tertinggi dan file video. Tanpa SQLite, Room, akun, admin, kuis | Kebutuhan aplikasi memang sesederhana itu | Detail di DATABASE.md |
| 18 | Gerakan | Animasi halus mengikuti refresh layar, interpolasi berbasis waktu | Revisi testing HP, gerakan lama patah-patah | Timer permainan tetap tick 0,25 detik, gambarnya yang dihaluskan |
| 19 | Dua versi | Master Canvas native dan branch webview HTML bisa dipasang berdampingan sebagai pembanding | Perintah Rizky 16 Des 2026 | Versi webview skor tidak disimpan, bukan acuan migrasi |
| 20 | CI/CD | Tiga workflow: testing, build debug, build release. Testing dulu, build hanya bila testing commit sama lulus. Versi otomatis memuat commit | Pola Ruang BK yang sudah terbukti | Keystore dan 4 secret diisi Rizky sendiri, tidak pernah diminta |
| 21 | Revisi | Setiap revisi memakai skill Antislop dan Superpowers | Perintah Rizky 16 Des 2026 | Sub-skill Antislop dipilih sesuai jenis revisi |
| 22 | Testing HP | Testing manual di HP adalah langkah akhir pengujian | Keputusan Rizky | Build hijau belum berarti selesai sebelum dicek di HP |
| 23 | Migrasi Flutter | Aplikasi diganti total ke Flutter, tahap pertama dokumen dan plan, belum migrasi kode | Perintah Rizky 16 Des 2026 | Desain dan logika Kotlin sekarang menjadi acuan paritas |

## 2. Alternatif yang ditolak

| Alternatif | Alasan ditolak |
|---|---|
| Bottom navigation | Storyboard memakai tombol Kembali plus judul |
| Maskot tambahan | Logo dan karakter Rintan, Rizal sudah cukup |
| Palet hijau tua dan emas banner lama | Diganti biru samudra hasil audit Antislop |
| Video dibundel semua di APK | Total sekitar 340 MB, APK terlalu besar |
| Streaming video | Video harus bisa ditonton tanpa internet setelah diunduh |
| Tombol hapus unduhan | Dihapus atas perintah Rizky, tidak perlu untuk siswa |
| Kuis | Di luar desain skripsi |
| Admin dan akun | Pengelolaan konten di luar aplikasi lewat bundel build dan repo |
| Skor hanya saat tamat | Diganti skor per level selesai |
| WebView sebagai versi utama | Versi utama native, webview hanya pembanding |

## 3. Risiko redaksi Bab II

Tiga hal di naskah skripsi tidak lagi cocok dengan aplikasi. Ini penyesuaian redaksi bagian klien, dicatat jujur agar tidak ada yang mengklaim sebaliknya saat sidang:

| Bunyi Bab II | Keadaan aplikasi | Yang perlu disesuaikan |
|---|---|---|
| Android Canvas | Versi sekarang memang Canvas native. Setelah migrasi, adegan digambar CustomPainter Flutter | Bila Flutter jadi versi final, Bab II dan Bab IV menyebut Flutter dan CustomPainter, bukan Android Canvas |
| Offline penuh, semua video di dalam aplikasi | Metadata offline, MP4 diunduh sekali lalu tersimpan. Pemakaian pertama butuh internet | Redaksi offline diubah menjadi unduh-cache, atau video inti dibundel bila klien menghendaki |
| Use case admin | Tidak ada admin di aplikasi | Use case admin dihapus atau diganti pengelolaan konten di luar aplikasi |

Kelas dan sekolah penelitian juga belum disebut klien. Itu menunggu klien, bukan ditebak.

## 4. Pertanyaan terbuka sebelum migrasi

Belum diputuskan Rizky. Plan migrasi memakai usulan di kolom tengah sampai Rizky memutuskan lain.

| # | Pertanyaan | Usulan sementara | Dampak bila berubah |
|---|---|---|---|
| 1 | Flutter tinggal di mana: branch `flutter` di repo app-vulkara, atau repo baru? | Branch `flutter` di repo yang sama, master Kotlin tetap hidup sampai paritas terbukti, debug memakai applicationId akhiran `.flutter` agar bisa dipasang berdampingan | Repo baru berarti CI/CD dan secret keystore disiapkan ulang |
| 2 | State management Flutter apa? | Riverpod, sama dengan Juragan Kos | Paket dan struktur folder berubah |
| 3 | Target hanya Android, atau iOS dan web juga? | Android saja dulu, sesuai skripsi dan HP siswa | iOS butuh akun Apple Developer dan workflow build sendiri |
| 4 | Pilihan Level I, II, III di Pilih Skenario dibuat berfungsi atau layar itu dihapus? | Dibuat berfungsi sebagai titik mulai bab sesuai level, karena kartunya sudah ada dan siswa mengharapkannya bekerja | Mengubah alur simulasi dari linear murni, perlu persetujuan klien |
| 5 | Progress bar Splash yang tidak tampil pada unduhan pertama diperbaiki? | Diperbaiki di Flutter, bar tampil sejak unduhan pertama | Tidak ada dampak logika |
| 6 | Cek Splash memakai verifikasi ukuran persis seperti pemutar? | Ya, file rusak diunduh ulang sejak Splash | Tidak ada dampak logika |
| 7 | Skor dan video dari instalasi Kotlin lama dimigrasikan? | Tidak, aplikasi Flutter mulai bersih. Skor lama hilang, video diunduh ulang | Migrasi data butuh platform channel membaca DataStore dan folder lama, hanya bisa bila applicationId dan signing sama |
| 8 | Versi webview ikut dimigrasi atau cukup satu aplikasi Flutter? | Cukup satu aplikasi Flutter native, branch webview berhenti di Kotlin | Dua aplikasi berarti dua build dan dua ikon selamanya |
| 9 | Bab II disesuaikan ke Flutter sekarang atau setelah aplikasi jadi? | Setelah paritas terbukti, sekali jalan bersama Bab IV | Menghindari naskah berubah dua kali |
