# DAFTAR HALAMAN VULKARA

Dokumen ini daftar induk semua layar Vulkara versi Flutter yang berjalan di master (migrasi selesai 2026-12-16; versi Kotlin lama tersimpan di branch `kotlin` commit `18bc966` sebagai sejarah). Redesign Royal Kidtopia diterapkan 2026-12-16 malam (keputusan Rizky): kerangka aplikasi berubah, isi game dan simulasi tetap sama persis HTML aslinya. Satuan ukuran adalah logical pixel Flutter. Font sans sistem, regular dan bold saja. Portrait terkunci, kecuali layar penuh pemutar video. Preview tampilan yang sama bisa dibuka di https://vulkara.6666.web.id (unduhan video tidak tersedia di preview web, hanya di aplikasi Android).

---

## 1. Aturan navigasi

Navigasi utama adalah navbar bawah pill biru royal mengambang dengan empat tab: Beranda, Video, Simulasi, Game (layout storyboard lama berani diubah atas keputusan Rizky). Layar turunan (pemutar, simulasi, kedua game) memakai header gradasi biru royal dengan tombol `← Kembali` dan judul putih bold 18sp, menumpuk di atas kerangka sehingga navbar tertutup selama menonton/bermain.

```text
Splash (maskot Kara)
└── Kerangka navbar pill
    ├── Beranda (kepala royal + Kara, kartu misi oranye, rail menu geser, kartu Rintan & Rizal)
    ├── Video (tiga rail fase: Sebelum 🌤️ biru, Saat 🌋 lava, Setelah 🌈 hijau)
    │   └── Pemutar Video
    ├── Simulasi (Pilih Skenario)
    │   └── Simulasi Animasi
    └── Game (Menu Game Edukasi)
        ├── Game 1: Tas Siaga (opening, main, hasil)
        └── Game 2: Jalur Aman (opening, main, hasil, gagal)
```

## 2. Palet dan komponen bersama

| Token | Hex | Pemakaian |
|---|---|---|
| Biru royal | `#1B4FD8` | header, navbar, tombol utama, panah kartu |
| Biru cerah | `#2B63E7` | ujung terang gradien header/banner |
| Oranye cerah | `#F26722` | kartu misi dan aksen dekoratif (teks gelap di atasnya) |
| Biru tua | `#123A9E` | judul VULKARA, ujung gradien banner |
| Biru muda | `#DCE8FF` | kotak ikon, lingkaran panah, chip simulasi |
| Lava | `#C2410C` | tombol Mulai Simulasi dan Lanjut, progress unduhan |
| Latar biru muda | `#EEF3FF` | latar semua layar non-game |
| Teks | `#16233F` | teks utama |
| Redup | `#4E5E7E` | subjudul dan penjelasan |
| Garis kartu | `#D9E4FA` | garis tepi kartu menu |
| Hijau status | `#15803D` | video sudah tersimpan |
| Oranye HTML | `#E8590C` | tombol utama kedua game, aksen kartu tip, bintang |
| Tema Tas Siaga | latar `#FFF7ED`, teks `#2B1A12`, redup `#7A5C4D`, garis `#F1D9C9` | seluruh fase Tas Siaga |
| Tema Jalur Aman | latar `#F4F7EF`, teks `#1F2A1C`, redup `#5D6B58`, garis `#D7E0CF` | seluruh fase Jalur Aman |
| Kotak ikon pastel | persik `#FFE8D6`, hijau muda `#DDF3E4`, kuning muda `#FFF3C4` | kotak emoji kartu menu |

Komponen bersama:

- Kartu menu: putih, radius 24, garis 1dp, padding 16, kotak ikon 64x64 radius 18 berisi emoji 29sp, judul bold 19sp, subjudul 14sp redup, lingkaran panah 34x34 biru muda berisi `›`. Keadaan terpilih: garis biru 2dp dan lingkaran biru berisi `✓` putih.
- Tombol utama: lebar penuh, tinggi minimum 54, radius 16, teks putih bold 16sp, tidak huruf kapital semua.
- Kartu HTML: putih radius 12, garis 1dp warna tema, padding 14/12. Varian aksen kiri memakai bilah oranye HTML 4dp di tepi kiri.
- Pil HUD game: putih radius 20, garis warna tema, teks 14sp satu baris.
- Layar berisi sedikit elemen dirata-tengahkan vertikal. Layar game: isi di tengah, tombol menempel di bawah.

## 3. Daftar halaman

### A. Pembuka dan Beranda

| No | Halaman | Elemen dan label persis | Keadaan |
|---|---|---|---|
| 1 | Splash | Latar biru samudra. Logo putih 184x184 di tengah. `Belajar Siap Menghadapi Erupsi Anak Krakatau` putih bold 24sp. Slogan `Kenali bahaya, siapkan diri, utamakan keselamatan.` biru muda 16sp. Progress unduhan oranye, teks status putih 15sp, tombol `Lewati, masuk Beranda` putih, tombol `Coba Unduh Lagi` bergaris putih. | 3 video pertama sudah ada dan ukurannya persis katalog (cek ukuran persis, bukan hanya file ada): status `Video awalmu sudah siap. Selamat belajar!`, masuk Beranda setelah 900 ms. Progress bar tampil sejak unduhan pertama. Belum ada: unduh berurutan, status `Menyiapkan 3 video pertamamu (64 MB) supaya bisa ditonton tanpa internet…` lalu `Sedang mengunduh “<judul>”… <persen>%`, tombol Lewati tampil. Gagal: `Yah, unduhan video awal belum berhasil. Cek internetmu, lalu coba lagi ya. Kamu tetap bisa masuk Beranda, simulasi dan game bisa dimainkan tanpa video.` plus dua tombol. |
| 2 | Beranda | Latar ivory, padding 20/24. `VULKARA` bold 32sp biru tua. Slogan 15sp redup. Banner slider tinggi 184, kartu gradien biru radius 24, kotak emoji 72x72 putih, 3 halaman geser manual: `🌋 Kenali Gunung Anak Krakatau` / `Gunung api aktif di Selat Sunda, di antara Jawa dan Sumatra.`; `📡 Pantau Informasi Resmi` / `Selalu cek status gunung dari PVMBG dan MAGMA Indonesia, ya.`; `🎒 Siapkan Tas Siaga` / `Isi dengan air, makanan, senter, P3K, dan dokumen penting sebelum bencana datang.` Indikator titik di bawah banner. `Mau belajar apa hari ini?` bold 20sp. Tiga kartu menu: `🎬 Video Materi` / `17 video pendek: sebelum, saat, dan setelah erupsi`; `🌋 Simulasi Animasi` / `Bantu Rintan dan Rizal mengambil keputusan yang aman`; `🎮 Game Edukasi` / `Main Tas Siaga dan Jalur Aman sambil belajar siap siaga`. Footer: `Aplikasi edukasi, bukan alat peringatan dini. Status resmi gunung api: PVMBG / MAGMA Indonesia, BNPB/BPBD, dan BMKG.` dan `Versi <versionName> (<versionCode>)`. | Tanpa loading dan error. |

### B. Video Materi

| No | Halaman | Elemen dan label persis | Keadaan |
|---|---|---|---|
| 3 | Kategori Video | Header `Video Materi`. Pembuka: `Pilih tahapnya dulu, ya. Tonton berurutan dari Sebelum Erupsi supaya ceritanya nyambung dari awal sampai akhir.` Tiga kartu: `🌤️ Sebelum Erupsi` / `6 video pendek • Kenali gunungnya dan siapkan tas siagamu`; `🌋 Saat Erupsi` / `5 video pendek • Lindungi dirimu dan ikuti arahan petugas`; `🌈 Setelah Erupsi` / `6 video pendek • Pulihkan lingkunganmu dengan aman`. Penutup: `Kabar baiknya: video cukup diunduh sekali. Setelah tersimpan di HP-mu, kamu bisa menontonnya lagi kapan pun tanpa internet.` | Isi rata tengah vertikal. |
| 4 | Daftar Video | Header nama kategori. Pembuka: `Tonton berurutan ya, mulai dari video pertama. Ketuk satu video untuk menontonnya. Yang sudah tersimpan di HP-mu bisa ditonton tanpa internet.` Baris gaya YouTube tanpa kartu: thumbnail 16:9 radius 12 di kiri sekitar separuh lebar, lencana nomor scene biru di kiri atas thumbnail, badge durasi hitam `0:15` di kanan bawah thumbnail, judul bold 16sp maks 2 baris di kanan, status 13,5sp di bawah judul. | Terunduh: `✓ Sudah tersimpan di HP-mu, bisa ditonton tanpa internet` hijau. Belum: `⬇ Ketuk untuk mengunduh • <ukuran>` redup. Status disegarkan saat kembali dari pemutar. |
| 5 | Pemutar Video | Header judul video. Pemutar hitam rasio 16:9 mengikuti lebar layar, kontrol putar, jeda, dan bilah durasi. Status 15sp redup. Label `Tentang video ini` bold 14sp biru, judul bold 20sp, deskripsi scene 16sp. Tombol `Tonton Layar Penuh` biru di bawah. | Sudah terunduh: `Video ini sudah tersimpan di HP-mu, jadi bisa ditonton tanpa internet.` dan langsung berputar. Belum: `Mengunduh video ini dulu ya (<ukuran>), sebentar saja…` lalu `Sedang mengunduh… <persen>% (<terunduh> dari <ukuran>)`. Sukses: `Berhasil tersimpan di HP-mu! Selamat menonton.` Gagal: pesan cek internet plus tombol `Coba Unduh Lagi`, unduhan dilanjutkan bukan dari awal. Layar penuh memaksa landscape dan menyembunyikan bilah sistem, tombol Kembali keluar dari layar penuh dulu. Tidak ada tombol hapus unduhan. |

Isi 17 video, semua berdurasi 15 detik:

| Kategori | Scene dan judul |
|---|---|
| Sebelum Erupsi | 1 Pengenalan Gunung Anak Krakatau, 2 Memantau Informasi Resmi, 3 Menyiapkan Tas Darurat, 4 Menyediakan Alat Pelindung Diri, 5 Mengenali Jalur Evakuasi, 6 Mengamankan Aset |
| Saat Erupsi | 7 Erupsi Terjadi, Segera Mengungsi, 8 Menghindari Area Berisiko, 9 Melindungi Diri dari Abu Vulkanik, 10 Berlindung di dalam Ruangan, 11 Waspada Informasi Palsu |
| Setelah Erupsi | 12 Mengurangi Paparan Abu, 13 Membersihkan Lingkungan dengan Aman, 14 Mewaspadai Banjir Lahar Dingin, 15 Memeriksa Kondisi Pangan, 16 Rangkuman, 17 Penutup |

Ukuran tampil per video dan deskripsi panjangnya ada di katalog terbundel. Angka byte persisnya dicatat di `DATABASE.md`.

### C. Simulasi Animasi

| No | Halaman | Elemen dan label persis | Keadaan |
|---|---|---|---|
| 6 | Pilih Skenario | Header `Simulasi Animasi`. `🌋 Pesisir Lampung Selatan, menghadap Gunung Anak Krakatau` bold 16sp. Subjudul: `Bantu Rintan dan Rizal menghadapi naiknya status gunung. Ketuk benda atau tempat yang bergerak di dalam animasi. Isi adegan disusun dari wawancara BPBD Provinsi Lampung.` Lalu `Pilih tingkat status gunungnya dulu, ya:` dan tiga kartu pilihan: `🟢 Level I` / `Status Normal`, `🟡 Level II` / `Status Waspada`, `🟠 Level III` / `Status Siaga`. Status pilihan bold biru, tombol lava `▶ Mulai Simulasi`, catatan kaki suara dan arahan resmi. | Level II terpilih bawaan. Ketuk kartu hanya menandai pilihan. Level berfungsi sebagai titik mulai simulasi (keputusan Rizky): Level I mulai bab Normal, Level II mulai bab Waspada, Level III mulai bab Siaga; bab sebelum titik mulai dilewati, urutan dan teks bab sisanya sama persis. |
| 7 | Simulasi Animasi | Header `Simulasi Animasi`. Latar `#F3F5F4`. Panggung gambar tinggi 300 radius 14: langit, laut, pasir, gunung berasap, cincin radius `2 km` merah dan `5 km` kuning, dua rumah, dermaga dan perahu, bendera `Titik kumpul`, karakter Rintan pink berinisial R dan Rizal biru berinisial Z, lencana status bab di kiri atas panggung. Panel putih: titik kemajuan 11 bab, avatar lingkaran inisial pembicara (Rintan, Rizal, Pak Kades, Petugas BPBD, Pak Nelayan), nama pembicara, narasi, misi bold, chip pilihan biru muda tinggi minimum 52. Baris suara: tombol `🔊 Suara aktif` dan `▶ Ulangi suara`. Tombol lava `Mulai`, `Lanjut`, `Lihat rangkuman`, atau `Main lagi` sesuai bab. Catatan kaki arahan resmi. | 11 bab dari Normal, Waspada, Siaga, erupsi, sampai rangkuman 5 poin, dimulai dari titik mulai level yang dipilih di Pilih Skenario. Suara karakter berbahasa Indonesia dibacakan otomatis, chip terkunci selama suara bicara, teks misi berubah menjadi `🔊 Karakter sedang menjelaskan. Tunggu sampai selesai.` Jawaban benar ditandai `✅ Benar`, salah `❌ Salah` dan chip salah tetap bisa dicoba lagi tanpa hukuman. Tanpa skor dan timer. |

### D. Game Edukasi

| No | Halaman | Elemen dan label persis | Keadaan |
|---|---|---|---|
| 8 | Menu Game | Header `Game Edukasi`. Pembuka `Belajar sambil bermain, yuk! Pilih permainan yang mau kamu coba dulu.` Kartu `🎒 Game 1: Tas Siaga` / `Yuk, isi tas siagamu dengan barang yang paling penting`, label skor di bawahnya, kartu `🗺️ Game 2: Jalur Aman` / `Cari jalan paling aman menuju titik kumpul`, label skor, penutup `Skor tertinggimu tersimpan otomatis setiap level selesai, jadi tidak harus tamat dulu. Selamat bermain!` | Label skor: `Skor tertinggimu: memuat…`, lalu `Belum ada skor. Yuk main dan catat skormu!` atau `Skor tertinggimu: <n> • Kerja bagus, pertahankan!` |
| 9 | Tas Siaga | Header `Tas Siaga Erupsi` di semua fase. Opening latar krem: `🌋` besar, `Tas Siaga Erupsi` bold 28sp, paragraf `Gunung mengeluarkan abu! Kamu punya waktu singkat untuk mengisi tas siaga. Pilih perlengkapan yang benar-benar penting, tas hanya muat 8 barang.`, kartu tip beraksen oranye `Ketuk barang untuk memasukkan ke tas. Ketuk barang di tas untuk mengeluarkannya.`, tombol oranye HTML `Mulai Main` menempel bawah. Main: tiga pil HUD `Level <n>: <nama>`, `Skor <n>`, `⏱ <detik>s`; area gambar berisi bar lava waktu, grid barang 3 kolom (emoji dan nama), area tas hijau muda `🎒 Tas Siaga <isi>/8` dengan 8 slot 4x2; tombol `Lari Mengungsi! 🏃`. Hasil: judul `Selamat, kamu selamat! 🎉` atau `Belum aman, coba lagi 🌋`, ringkasan skor dan target, rincian barang di tas dengan poin dan alasan, barang penting tertinggal ditandai merah `(tertinggal) — Terlewat`, kartu tip `💡`, tombol utama dan `Main dari Awal`. | 3 level: Waspada 30 detik target 40, Siaga 22 detik target 55, Awas 16 detik target 65. Tas muat 8. Barang penting +10, berguna +4, tidak perlu -6. Bonus sisa waktu dan kelengkapan. Skor tidak kumulatif antarlevel. |
| 10 | Jalur Aman | Header `Jalur Aman: Mode Tantangan` di semua fase. Opening latar hijau pucat: `🌋`, `Jalur Aman: Tantangan` bold 28sp, `5 level, 3 nyawa. Jalur bahaya diacak setiap main dan bisa muncul mendadak.`, kartu `Yang bikin sulit` berisi 4 baris emoji soal awan panas, pohon tumbang dan lahar, jemput warga, dan nyawa, tombol `Mulai Tantangan` menempel bawah. Main: pil HUD `L<n> ❤️❤️❤️`, `⏱ <detik>s`, `Skor <n>`; peta skematik gunung, 11 titik bernama (Rumah, Jl. Kali, Simpang, Jl. Kebun, Jembatan, Pasar, Tanjakan, Sekolah, Titik A, Shelter B, Titik C), 16 jalur berlabel durasi, titik tetangga berkedip oranye, garis merah awan panas turun berlabel `🔥 awan panas`, pemain `🏃`, warga `🧓`, ikon rintangan; kartu pesan beraksen oranye; legenda rintangan di bawah. Hasil menang: `🏕️`, `Selamat sampai <titik kumpul>!`, bintang, kartu ringkasan rute dan skor, kartu tip, dua tombol. Gagal: `🌋`, alasan kalah, ringkasan nyawa tersisa, kartu tip, dua tombol. | 5 level, waktu 42 sampai 24 detik, 3 nyawa untuk seluruh permainan, skor kumulatif. Rintangan acak: lahar, abu, macet, jalan rusak, jalan tertutup, pohon tumbang. Jemput warga bonus poin tetapi langkah melambat. |

## 4. Ringkasan total layar

- Pembuka dan Beranda: 2 layar.
- Video Materi: 3 layar.
- Simulasi Animasi: 2 layar.
- Game Edukasi: 3 layar, dua di antaranya punya fase opening, main, dan hasil di dalam satu layar.
- Total: 10 layar sesuai storyboard. Tidak ada layar login, admin, profil, dan kuis.
