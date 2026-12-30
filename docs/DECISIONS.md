# DECISIONS VULKARA

Catatan keputusan yang sudah diambil Rizky untuk Vulkara. Migrasi ke Flutter selesai dan master beralih pada 2026-12-16; versi Kotlin lama tersimpan di branch `kotlin`. Keputusan berlabel Beku tidak dibuka kembali tanpa alasan baru dan persetujuan Rizky.

**Terakhir diperbarui:** 2026-12-16 (migrasi Flutter selesai, master beralih ke Flutter)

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
| 8 | Unduhan | 3 video awal (1 Sebelum, 1 Saat, 1 Setelah) saat pertama dibuka dengan Lewati dan Coba Lagi, sisanya tombol Unduh pada card, resumable, verifikasi ukuran | Total video sekitar 340 MB, terlalu besar dibundel semua | Pemakaian pertama butuh internet, sesudah itu video lokal |
| 9 | Pemutar | Putar dari file lokal, layar penuh memaksa landscape tanpa rotate manual, tanpa tombol hapus unduhan | Revisi testing HP Rizky | Posisi putar tidak reset saat rotasi |
| 10 | List video | Layout mirip YouTube: thumbnail 16:9 kiri, judul dan status teks kecil kanan, badge durasi di thumbnail | Revisi Rizky, kartu lama dinilai jelek | Tanpa kartu putih besar dan pil status |
| 11 | Simulasi | Alur linear 11 bab Normal, Waspada, Siaga, erupsi, ketuk pilihan, animasi akibat, radius 2 km dan 5 km, titik kumpul, tanpa skor | HTML simulasi asli | Teks bab disalin persis, tidak diringkas |
| 12 | Suara | Suara karakter TextToSpeech bahasa Indonesia, autoplay tiap bab, mute langsung diam, ulangi membacakan dari awal | HTML memakai suara browser | Flutter memakai flutter_tts (id-ID, rate dan pitch per pembicara) dengan perilaku sama |
| 13 | Tas Siaga | Diganti Tas Siaga Bencana v2 (17 Des 2026): 17 pilihan dikocok, ketuk hanya 11 barang benar (+10), 6 pengecoh menambah kesalahan + overlay silang + suara peringatan/TTS, modal menang; tanpa level, timer, dan batas isi tas | HTML `docs/game_tas_siaga_bencana_v2.html` kiriman Rizky | Data, urutan sumber, skor, syarat menang, umpan balik, dan teks persis HTML v2; rekor memakai kunci lama |
| 14 | Jalur Aman | Diganti Jalur Aman: Mode Ekstrem (17 Des 2026): 4 level bertema dan beraturan berbeda (tas siaga, banjir lahar, hujan abu, tsunami), 3 nyawa, graf 24 titik diacak setiap main, garis bahaya menyapu, jalan tertutup sesudah peringatan, radio +4 detik, skor kumulatif | HTML `docs/Jalur_Aman__Mode_Ekstrem.html` kiriman Rizky | Data, pengacakan, skor, syarat menang/kalah, umpan balik, tema, dan teks persis HTML; pembangkitan wajib menjamin ada rute menang; rekor memakai kunci lama |
| 15 | Paritas HTML | Logika, data, urutan, skor, timer, nyawa, pengacakan, syarat menang dan kalah, umpan balik, dan teks sama persis HTML. Opening game juga persis HTML | Perintah Rizky saat konversi Kotlin | Bila storyboard bentrok dengan HTML, logika HTML menang dan storyboard disesuaikan |
| 16 | Skor tertinggi | Tas Siaga dicatat saat misi v2 selesai; Jalur Aman setiap level selesai. Hanya naik, tidak pernah turun | Perintah Rizky 16-17 Des 2026 | Kunci penyimpanan lama kedua game dipertahankan |
| 17 | Penyimpanan | Hanya skor tertinggi dan file video. Tanpa SQLite, Room, akun, admin, kuis | Kebutuhan aplikasi memang sesederhana itu | Detail di DATABASE.md |
| 18 | Gerakan | Animasi halus mengikuti refresh layar, interpolasi berbasis waktu | Revisi testing HP, gerakan lama patah-patah | Timer permainan tetap tick 0,25 detik, gambarnya yang dihaluskan |
| 19 | Dua versi | Master sekarang Flutter. Branch `kotlin` (`18bc966`) menyimpan versi Kotlin Canvas sebagai sejarah, branch `webview` (`b430681`) versi pembanding HTML; keduanya berhenti dikembangkan dan tidak dihapus | Perintah Rizky 16 Des 2026 | Versi webview skor tidak disimpan. Kotlin tidak hilang walau master sudah Flutter |
| 20 | CI/CD | Tiga workflow: testing, build debug, build release. Testing dulu, build hanya bila testing commit sama lulus. Versi otomatis memuat commit | Pola Ruang BK yang sudah terbukti | Keystore dan 4 secret diisi Rizky sendiri, tidak pernah diminta |
| 21 | Revisi | Setiap revisi memakai skill Antislop dan Superpowers | Perintah Rizky 16 Des 2026 | Sub-skill Antislop dipilih sesuai jenis revisi |
| 22 | Testing HP | Testing manual di HP adalah langkah akhir pengujian | Keputusan Rizky | Build hijau belum berarti selesai sebelum dicek di HP |
| 23 | Migrasi Flutter | Aplikasi diganti total ke Flutter di repo yang sama (app-vulkara), dikerjakan di branch `flutter` lalu di-merge ke master atas perintah Rizky 16 Des 2026 | Perintah Rizky 16 Des 2026 19:40 WIB | Master berisi Flutter dengan desain dan logika sama persis versi Kotlin/HTML. Akhiran debug `.flutter` dilepas; applicationId `com.rintan.vulkara` |
| 24 | State management | Riverpod | Keputusan Rizky, sama dengan Juragan Kos | Struktur folder dan provider mengikuti pola Riverpod |
| 25 | Level simulasi | Pilihan Level I, II, III berfungsi sebagai titik mulai bab sesuai level | Keputusan Rizky | Alur tidak lagi linear murni dari Normal; bab sebelum titik mulai dilewati, sisanya sama persis |
| 26 | Target dan preview | Android sebagai target utama, plus preview web online di `vulkara.6666.web.id` untuk melihat tampilan dan testing tanpa install HP atau lokal | Keputusan Rizky | Preview hidup berisi build web Flutter dari master, tampilan sama persis aplikasi. Preview bukan pengganti testing HP |
| 27 | Migrasi data lama | Skor tertinggi dan video terunduh dari instalasi Kotlin lama dimigrasikan ke Flutter | Keputusan Rizky | Terimplementasi: skor dibaca sekali dari DataStore lama, video lama berukuran persis dipakai di tempat. Syaratnya applicationId dan signing sama; akhiran debug `.flutter` sudah dilepas |
| 28 | HTML5 ke Flutter | Simulasi dan kedua game diubah dari HTML5 menjadi Flutter native, bukan WebView: adegan digambar CustomPaint, gerakan animasi Flutter, logika persis HTML | Keputusan Rizky | Selesai: satu aplikasi Flutter di master; branch webview berhenti sebagai pembanding |
| 29 | Owner repo workspace | Repo workspace pindah owner ke `rintanzlhn/workspace-vulkara`, tetap publik, Rizky tetap collaborator dengan akses push (terverifikasi API). Repo app-vulkara tetap milik `rzkyfhrzi21`, privat, Rizky admin | Rizky mengganti owner ke akun klien | URL video diganti ke `https://raw.githubusercontent.com/rintanzlhn/workspace-vulkara/master/video/fix%20<scene>.mp4`. URL lama masih membalas 200, aplikasi lama tetap bisa mengunduh |
| 30 | Dokumen sesudah Flutter | Sesudah paritas Flutter terbukti dan master beralih, file MD yang mengandung Kotlin diperbarui menjadi Flutter lalu commit dan push ke repo workspace | Perintah Rizky 16 Des 2026 19:41 WIB | Selesai 16 Des 2026: ARSITEKTUR, DAFTAR_HALAMAN, DATABASE, DECISIONS, BLACK_BOX ditulis ke keadaan Flutter; sejarah Kotlin disebut sebagai branch `kotlin` |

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
| Android Canvas | Versi final sekarang Flutter; adegan digambar CustomPainter Flutter (Canvas native hanya di branch `kotlin`) | Bab II dan Bab IV menyebut Flutter dan CustomPainter, bukan Android Canvas. Penyesuaian redaksi bersama klien, belum dikerjakan |
| Offline penuh, semua video di dalam aplikasi | Metadata offline, MP4 diunduh sekali lalu tersimpan. Pemakaian pertama butuh internet | Redaksi offline diubah menjadi unduh-cache, atau video inti dibundel bila klien menghendaki |
| Use case admin | Tidak ada admin di aplikasi | Use case admin dihapus atau diganti pengelolaan konten di luar aplikasi |

Kelas dan sekolah penelitian juga belum disebut klien. Itu menunggu klien, bukan ditebak.

## 4. Keputusan migrasi 2026-12-16 19:40 WIB

Pertanyaan terbuka sebelumnya sudah dijawab Rizky. Jawabannya masuk tabel keputusan beku nomor 19 dan 23 sampai 30 di atas. Ringkasnya:

| # | Pertanyaan lama | Jawaban Rizky |
|---|---|---|
| 1 | Flutter di branch atau repo baru? | Repo sama (app-vulkara). Branch baru `kotlin` menyimpan versi Kotlin, branch `webview` tetap, Flutter dikerjakan sesudahnya |
| 2 | State management? | Riverpod |
| 3 | Target Android, iOS, web? | Android, plus preview web online di `vulkara.6666.web.id` untuk testing tampilan tanpa install. Domain `6666.web.id` sedang dimasukkan ke Cloudflare, menunggu nameserver berubah |
| 4 | Level I, II, III berfungsi atau dihapus? | Berfungsi sebagai titik mulai simulasi |
| 5 | Skor dan video instalasi lama? | Dimigrasikan |
| 6 | HTML5 diubah ke Flutter? | Ya, Flutter native CustomPaint plus animasi Flutter, logika persis HTML, bukan WebView |
| 7 | Owner repo workspace pindah ke rintanzlhn, aman? | Aman terverifikasi API: workspace-vulkara publik, Rizky collaborator dengan akses push; app-vulkara tetap milik rzkyfhrzi21 privat dengan Rizky admin. URL video diganti ke owner baru |

Dua perbaikan kecil dari audit sudah masuk: progress bar Splash tampil sejak unduhan pertama, dan cek Splash memakai verifikasi ukuran persis. Penyesuaian redaksi Bab II dilakukan bersama klien, bersama Bab IV.

## 5. Peralihan master 2026-12-16

Audit paritas akhir terhadap DAFTAR_HALAMAN, DECISIONS, dan HTML: 10 layar, label, palet, logika, skor per level, TTS, unduhan, dan migrasi data sama; `flutter analyze` bersih, 75 unit/widget test lulus, build web hijau lokal. Branch `flutter` di-merge ke master atas penegasan Rizky, akhiran debug `.flutter` dilepas, branch `kotlin` dan `webview` tetap sebagai backup. Preview https://vulkara.6666.web.id dideploy ulang dari master final. Sisa menunggu Rizky: install dan testing APK di HP (langkah akhir), mengisi 4 secret keystore untuk APK release, dan penyesuaian redaksi Bab II bersama klien.

## 6. Redesign Royal Kidtopia 2026-12-16 22:12 WIB, dikoreksi Konsep A Samudra 22:29 WIB

Keputusan Rizky sesudah melihat galeri desain di https://tes1.6666.web.id:

| # | Hal | Keputusan |
|---|---|---|
| 1 | Layout | Berani diubah dari storyboard: navbar bawah pill biru royal mengambang (Beranda, Video, Simulasi, Game) |
| 2 | Maskot | Kara si gunung kecil menjadi tokoh utama. Target pengguna masyarakat umum, SMP hanya pengujian, label ramah umum. Sementara dua jenis maskot: Kara plus Rintan/Rizal dari tangkapan frame video |
| 3 | Palet | Koreksi Rizky 22:29 WIB menggantikan Royal Kidtopia: Konsep A Samudra, biru samudra `#0E4D92`, tua `#0A3566`, cerah `#1463B8`, latar ivory `#FAF7F2`, oranye cerah `#F26722` dekoratif dengan teks gelap; tombol teks putih tetap lava gelap `#C2410C` agar kontras lulus. Komposisi card seimbang: card utama bergambar+teks, pendamping visual saja atau teks singkat. Splash maskot Kara besar langsung di latar, tanpa kartu. Hasil redesign langsung dipasang ke aplikasi master dan preview vulkara.6666.web.id; galeri tes1 tetap tempat tes desain |
| 4 | Daftar video | Card geser horizontal tiga rail terpisah per fase (Sebelum 🌤️ biru, Saat 🌋 lava, Setelah 🌈 hijau), status unduhan terbaca di card. Rail dipilih atas tab kategori karena urutan belajar tetap terbaca |
| 5 | Game dan simulasi | Tetap seperti sebelumnya (logika, opening, HUD, isi), fokus aplikasi adalah wadahnya |
| 6 | Aset 3D | Maskot Kara dibuat Muse memakai AI (image generation), latar putih dipotong menjadi transparan. Sumber aset AI ini dicatat untuk keperluan skripsi; aset Rintan/Rizal adalah tangkapan frame thumbnail video klien |
| 7 | Subdomain tes | `tes1.6666.web.id` khusus tes melihat desain sebelum memakai domain utama vulkara; galeri desain tetap di tes1. Subdomain tes2/tes3/tes4 disiapkan untuk tes project lain, tidak dipakai Vulkara |

## 7. Audit kesamaan mockup Konsep A 2026-12-16 22:51 WIB

Rizky memerintahkan audit + perbaikan agar aplikasi sama dengan
mockup Konsep A galeri tes1 (Superpowers + Antislop ui/layoutmobile/
pixel), hasil master app-vulkara `039a36d`, Actions Testing+Debug
hijau, artifact `vulkara-debug-039a36d`, preview vulkara.6666.web.id
dideploy ulang dengan cache-buster `?v=039a36d` dan isi tersaji
terverifikasi (penanda versi, aset Kara, string UI baru).

Keputusan yang dicatat: font Nunito 400/600/700/800/900 dibundel
sebagai aset (OFL); thumb card video memakai emoji pastel persis
mockup, thumbnail asli tetap di Pemutar; pill skor Beranda dan rail
game memakai skor tertinggi nyata (`★ 0`/`Skor 0` bila belum ada),
bukan angka contoh; search dan chips Daftar berfungsi memfilter;
rail Sebelum Erupsi menampilkan keenam video kategorinya; variasi
komposisi card hanya di luar rail mockup (kartu Rintan & Rizal);
isi game/simulasi tidak diubah; galeri tes1 tidak diubah.


## 8. Revisi rail simulasi + font hidup 2026-12-16 23:49 WIB

Perintah Rizky, dikerjakan dengan Superpowers + Antislop +
UI/UX Pro Max + design frame verification (referensi Kidtopia,
mockup Konsep A tes1; galeri tes1 tidak diubah). Master
app-vulkara `711270f`, preview vulkara.6666.web.id penanda
`?v=711270f`.

| # | Hal | Keputusan |
|---|---|---|
| 1 | Simulasi | Halaman Pilih Skenario jadi rail card level geser kiri-kanan, kepala gradasi + Kara mengintip, card terpilih terangkat + centang. Isi simulasi tetap |
| 2 | Unduh awal | Berubah: 1 video Sebelum (scene 1), 1 Saat (7), 1 Setelah (12) disiapkan sejak aplikasi dibuka; sisanya tombol Unduh pada card Beranda/Video dengan persen di pill |
| 3 | Halaman Video | Section Game Edukasi dihapus; halaman khusus video |
| 4 | Penanda geser | Validasi: card 2 atau kurang tanpa tombol Geser/Lihat selengkapnya; Menu Game (2 card) bersih, Simulasi (3 card) tetap ada |
| 5 | Label | Seragam, tidak membedakan tampilan antar perangkat |
| 6 | Font | Fredoka 500/600/700 judul/tombol/navbar + Nunito isi, keduanya OFL dibundel. Fredoka display rounded khas edukasi; Nunito humanis untuk teks panjang |
| 7 | Anti-kaku | Penyebab: satu font, thumb emoji pastel datar, bayangan abu tipis, grid sejajar, tanpa gerak. Perbaikan: card bergambar thumbnail asli, gelembung emoji menumpuk, bayangan berwarna, radius 28, animasi masuk berurutan, tekan card mengecil, navbar gradasi + indikator animasi, Kara mengintip, gelembung latar hero |

## 9. Tarik-untuk-menyegarkan + service worker preview 2026-12-17 00:10 WIB

Perintah Rizky: setiap layar ditarik dari atas ke bawah menjadi
refresh dengan animasi ikon loading. Master app-vulkara `968b68b`,
preview vulkara.6666.web.id penanda `?v=968b68b`.

| # | Hal | Keputusan |
|---|---|---|
| 1 | Layar | Beranda, Video Materi, Daftar Video, Pilih Skenario, Menu Game. Splash/Pemutar/game/simulasi aktif tanpa refresh agar tidak menginterupsi |
| 2 | Indikator | Pill ikon gunung dalam cincin samudra-lava berputar + tulisan keadaan, bukan spinner Material. Kurangi-gerak: diam tanpa putaran |
| 3 | Data | Dimuat ulang sungguhan: skor tertinggi (SkorStore), status tersimpan video (file HP), level/titik mulai (DataSimulasi statis, pilihan dipertahankan) |
| 4 | Isi pendek | Physics AlwaysScrollable, tarikan tetap bekerja; ambang 72px, momentum tanpa jari tidak memicu |
| 5 | Bahasa | Audit Antislop copywriting+human 00:26 WIB: semua teks wadah bahasa sederhana masyarakat umum, pendek, satu gagasan per kalimat. Contoh: kalimat tiga video awal menjadi "Tiga video pertama sudah siap ditonton. Video lain, ketuk Unduh dulu. Sesudah itu bisa ditonton tanpa internet."; "✓ Tersimpan" menjadi "✓ Siap ditonton"; "Coba Unduh Lagi" menjadi "Coba Lagi"; "Lewati, masuk aplikasi" menjadi "Lewati saja"; catatan kaki simulasi dipersingkat. Isi game/simulasi/video paritas HTML tidak diubah maknanya |
| 6 | Preview UI lama | Penyebab: service worker Flutter lama di browser menyajikan main.dart.js lama dari Cache Storage (index online-first sehingga server terbukti baru tetapi UI lama). Perbaikan permanen: build `--pwa-strategy=none` (tidak mendaftarkan SW baru, `_flutter.loader.load()` tanpa serviceWorkerSettings), script di index mencabut registrasi SW lama + menghapus Cache Storage lalu reload sekali (penanda sessionStorage, hanya bila ada yang dibersihkan), URL bootstrap dan main.dart.js diberi `?v=<commit>` |

## 10. Release split-per-ABI bawaan 2026-12-17 10:47 WIB

Keputusan Rizky: APK release bawaan dipecah per arsitektur
(`flutter build apk --release --split-per-abi`), bukan satu APK
universal. Terukur dari master `2860623`: debug universal 92,6 MB,
release universal 55,0 MB, split arm64-v8a 20,8 MB / armeabi-v7a
18,4 MB / x86_64 22,1 MB; penyumbang terbesar mesin Flutter tiga
arsitektur, aset aplikasi hanya 2,2 MB.

| # | Hal | Keputusan |
|---|---|---|
| 1 | Artifact | Satu artifact per ABI di halaman run Build APK Release: `vulkara-release-<commit>-arm64-v8a` (HP Android umum), `-armeabi-v7a` (HP lama 32-bit), `-x86_64` (emulator) |
| 2 | versionCode | Dasar tetap nomor run; Flutter menambah kode ABI x 1000 per APK split, jadi antar-ABI tidak bentrok dan urutan antar-run tetap naik |
| 3 | Gerbang | Tetap di belakang testing commit sama; versi otomatis (versionName memuat commit) tidak berubah |
| 4 | Tanpa secret | Jalur peringatan tetap: workflow selesai hijau dengan peringatan, tanpa artifact, sampai 4 secret keystore diisi Rizky sendiri. Sesudah diisi, push master berikutnya (atau run manual) menghasilkan tiga artifact split di atas |
| 5 | Debug | APK debug tetap universal untuk uji satu file semua HP (workflow debug dihapus 27 Des 2026; baris ini catatan historis) |

## 11. Workflow debug dihapus 2026-12-27

Keputusan user: hapus workflow debug semua proyek mobile, sisakan testing + release. `.github/workflows/build-apk-debug.yml` dihapus dari repo kode; referensi di workflow tersisa dan ARCHITECTURE.md diperbarui. Plan/spec historis tidak diubah.

## 12. Release arm64-v8a saja 2026-12-27

Keputusan Rizky: sederhanakan release jadi satu APK **arm64-v8a**
saja, menggantikan split 3 ABI di §10. Workflow membangun
`flutter build apk --release --split-per-abi --target-platform android-arm64`
dan mengunggah satu artifact langsung `.apk` (`archive: false`)
bernama `vulkara-release-<commit>-arm64-v8a.apk`. `--split-per-abi`
dipertahankan agar versionCode arm64 (kode ABI x 1000 + nomor run)
tidak turun dari release split sebelumnya, jadi APK baru tetap bisa
menimpa yang terpasang. Gerbang testing commit sama dan versi
otomatis tidak berubah. HP 32-bit dan emulator x86_64 tidak lagi
mendapat APK release.

## 13. Update APK in-app 2026-12-29

Keputusan Rizky (semua proyek mobile): repo tetap privat, APK release
+ `update.json` diterbitkan ke folder fisik `~/workspace/6666-web/apk/vulkara/`
yang disajikan kedua domain; sejak 30 Des 2026 lokasi cek update
aplikasi dan `apkUrl` adalah `https://666666666.loc.cc/apk/vulkara/`
(jalur `6666.web.id` dipertahankan untuk aplikasi lama selama transisi).
Sesudah build signed arm64 hijau dan artifact ter-upload, workflow
mengunggah APK yang sama via SSH deploy cloudflared (secrets
`SSH_HOST`, `SSH_PORT`, `SSH_USERNAME`, `SSH_PRIVATE_KEY`), simpan
maks 3 APK, lalu menulis `update.json` terakhir secara atomik
(`versionCode` = 2000 + nomor run, sama dengan versionCode APK
arm64 split; `versionName` `1.0.<run>-<commit>`; `apkUrl`,
`sizeBytes`, `sha256`, `notes`, `mandatory=false`, `publishedAt`).
Aplikasi mengecek saat kerangka dibuka; offline/gagal diam; dialog
"Update tersedia" dengan Update Sekarang/Nanti (tunda 3 hari);
unduh in-app dengan persen, verifikasi ukuran + sha256, layar
install Android (FileProvider + `REQUEST_INSTALL_PACKAGES`, izin
sekali). Bila secret SSH belum diisi, publikasi dilewati dengan
peringatan dan artifact Actions tetap jalur cadangan manual.

Fallback host SSH (keputusan Rizky 29 Des 2026): workflow mencoba
host berurutan — utama dari secret `SSH_HOST`
(`ssh.666666666.loc.cc`), cadangan `ssh.6666.web.id`, terakhir
`ssh.ksrpmidarmajaya.web.id` — dengan tes ssh ringan
(`mkdir -p` folder tujuan); host pertama yang berhasil dipakai
publikasi. Semua host gagal = peringatan saja, workflow tetap
hijau dan artifact tetap tersedia.
