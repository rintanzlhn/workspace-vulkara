# Black-Box Vulkara (Flutter, master)

Diuji dari VPS pada peralihan master 2026-12-16: `flutter analyze
--no-fatal-infos` bersih, 75 unit/widget test lulus (`flutter test`:
logika Tas Siaga dan Jalur Aman termasuk 200 kali acak per level,
katalog 17 video, data simulasi 11 bab, skor per level dan migrasi
skor lama, pengunduh resumable, widget Splash/Beranda/Video/Simulasi),
`flutter build web --release` hijau lokal. Audit paritas akhir terhadap
PAGES.md, DECISIONS.md, dan 3 HTML game: 10 layar, label,
palet biru samudra, logika, skor per level, TTS id-ID, unduhan
resumable, dan migrasi data instalasi lama sama. Build APK diverifikasi
CI GitHub Actions (testing + release; workflow debug dihapus
27 Des 2026); artifact release master dicatat di laporan peralihan. Preview tampilan:
https://vulkara.6666.web.id (unduhan video tidak tersedia di web).

Checklist manual di HP (langkah akhir, oleh Rizky — belum dikerjakan,
build hijau belum berarti selesai):
- [ ] Install APK release master (arm64-v8a); nama aplikasi "Vulkara" (tanpa akhiran)
- [ ] Splash: 3 video pertama terunduh dengan progress sejak awal, tombol Lewati bekerja
- [ ] Beranda: banner slider, 3 menu vertikal, catatan sumber resmi, versi tampil
- [ ] Video Materi: 3 kategori, daftar 17 video, status Sudah tersimpan/Ketuk untuk mengunduh + ukuran
- [ ] Pemutar: unduh lalu putar, jeda, geser durasi, layar penuh landscape, Kembali keluar layar penuh dulu
- [ ] Mode offline: video terunduh tetap diputar, simulasi dan game jalan
- [ ] Unduhan putus di tengah: buka lagi, unduhan melanjutkan (.part)
- [ ] Simulasi: Level I/II/III mulai dari bab Normal/Waspada/Siaga, chip benar/salah, suara + ulangi suara, rangkuman, main lagi
- [ ] Tas Siaga Bencana v2: 17 pilihan dikocok, 11 benar +10, salah membuka overlay silang + suara, modal menang, skor tertinggi tercatat saat misi selesai
- [ ] Jalur Aman Mode Ekstrem: 4 level (tas siaga, banjir lahar, hujan abu, tsunami), 3 nyawa, peta graf 24 titik diacak, skor tertinggi tercatat tiap menang level
- [ ] Menu Game: skor tertinggi kedua game tampil benar sesudah keluar-masuk
- [ ] Tombol kembali di semua layar, game berhenti saat aplikasi ke latar
- [ ] Ukuran layar kecil/besar, teks terbaca (aksesibilitas)
- [ ] Bila menimpa instalasi Kotlin lama (signing sama): skor lama terbawa, video lama tidak diunduh ulang
