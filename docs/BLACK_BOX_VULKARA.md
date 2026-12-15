# Black-Box Vulkara (Paket 7)

Diuji dari VPS: unit test logika (5 test lulus via kotlinc), XML valid,
link video publik + Range 206 terverifikasi. Build Gradle lokal tidak
mungkin di VPS (RAM sisa ~650 MB, daemon OOM) — build diverifikasi CI
GitHub Actions; status run tidak terbaca dari VPS (API 403).

Checklist manual di HP (langkah akhir, oleh Rizky):
- [ ] Splash: 3 video pertama terunduh dengan progress, tombol Lewati bekerja
- [ ] Beranda: banner slider, 3 menu vertikal, catatan sumber resmi, versi tampil
- [ ] Video Materi: 3 kategori, daftar 17 video, status Terunduh/Unduh + ukuran
- [ ] Pemutar: unduh lalu putar, jeda, geser durasi, layar penuh, hapus unduhan
- [ ] Mode offline: video terunduh tetap diputar, simulasi dan game jalan
- [ ] Unduhan putus di tengah: buka lagi, unduhan melanjutkan (.part)
- [ ] Simulasi: 11 bab, chip benar/salah, suara + ulangi suara, rangkuman, main lagi
- [ ] Tas Siaga: 3 level, tas penuh bergetar, skor/bonus, hasil + tips, skor tertinggi saat tamat
- [ ] Jalur Aman: 5 level, 3 nyawa, garis awan panas, jemput warga, skor tertinggi
- [ ] Tombol kembali di semua layar, game berhenti saat aplikasi ke latar
- [ ] Ukuran layar kecil/besar, teks terbaca (aksesibilitas)
