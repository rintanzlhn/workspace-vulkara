# Daftar Cek Paritas HTML → Kotlin — Vulkara

Dibuat 2026-12-15 dari bedah langsung 3 file HTML di `apk-vulkara/docs/`.
Aturan Rizky: logika sama persis dulu. Yang berubah hanya mesin gambar
(DOM/SVG → custom View + `onDraw(Canvas)`) dan penyesuaian portrait.
Belum ada kode Kotlin; dokumen ini alat cek saat konversi nanti.

## Temuan yang bentrok / perlu keputusan

1. **Simulasi tidak punya pilihan Level II/III.** HTML-nya alur linear
   11 bab mulai Normal (Level I) → Waspada (II) → Siaga (III) → erupsi.
   Storyboard layar 6 (Pilih Skenario Level II/III) tidak ada di HTML.
   Sesuai aturan yang sudah disepakati: logika HTML menang, storyboard
   disesuaikan — kecuali Rizky memutuskan lain.
2. **Skor Tas Siaga tidak kumulatif antarlevel.** Di HTML, `tot`
   ditimpa tiap level (`tot = score() + bonus`), bukan dijumlah.
   Jadi "skor tertinggi" di DataStore perlu definisi: skor level
   tertinggi yang pernah dicapai, atau skor level terakhir saat tamat.
   Jalur Aman sebaliknya kumulatif (`total` dijumlah antarlevel).
3. **Simulasi tidak punya skor sama sekali** — hanya benar/salah dan
   penanda progres bab. Konsisten dengan keputusan: hasil simulasi
   tidak disimpan.

---

## 1. Simulasi Mitigasi (`Simulasi Mitigasi Erupsi Gunung Anak Krakatau.html`)

### Struktur
- 11 bab linear (indeks 0–10), penanda progres titik sejumlah bab,
  titik menyala sampai bab berjalan.
- Status gunung: `Normal (Level I)`, `Waspada (Level II)`,
  `Siaga (Level III)`, `Siaga (Level III), erupsi` — badge di panggung.
- Adegan tetap: pantai, rumah warga, dermaga + perahu nelayan, gunung,
  cincin radius larangan 2 km dan 5 km, titik kumpul + bendera,
  jalur evakuasi, abu turun (44 partikel acak).
- Karakter: Rintan (hoodie pink), Rizal (hoodie biru), Pak Nelayan,
  Pak Kades, Petugas BPBD. Avatar huruf + warna per pembicara.
- Catatan kaki tetap: suara bawaan perangkat; simulasi edukasi bukan
  pengganti arahan resmi; status/radius dari PVMBG; cek MAGMA; ikuti
  BPBD/pemda.

### Alur per bab (teks persis dari HTML, jangan diringkas)
0. Pembuka Rintan (pesisir Lampung Selatan, PVMBG di Bandung) →
   tombol **Mulai**. Suara bab ini dibisukan (mute) di HTML.
1. Waspada: pilih kabar — benar: Pengumuman PVMBG dan BPBD;
   salah: Pesan WA tanpa sumber (efek worry). Penutup: radius aman
   2 km, BPBD meneruskan ke kabupaten/kota.
2. Nelayan melaut, ikan banyak — benar: Panggil perahu ke dermaga;
   salah: Kejar ikan dekat gunung (efek boat: perahu ke zona bahaya
   3 detik). Sesudah: perahu pulang (`boat: home`).
3. Ngobrol nelayan — **need 2** pertanyaan, keduanya benar dan
   masing-masing ada penjelasan Pak Nelayan (air menghangat;
   ajak nelayan lain, kaitan Dinas Perikanan dan Kelautan).
4. Persiapan — **need 4** benda, semua benar + penjelasan:
   Tas siaga (tas tampil di karakter), Masker, Kacamata,
   Jalur evakuasi (jalur tampil). Penutup menyebut pedoman BNPB.
5. Siaga, radius 5 km, Pak Kades tampil — benar: Dengar arahan
   Pak Kades; salah: Mendaki untuk melihat gunung (efek walk:
   Rizal berjalan ke kanan 3 detik). Penutup oleh Pak Kades.
6. Erupsi + abu, masker+kacamata terpakai — benar: Masuk dan tetap
   di dalam rumah; salah: Nonton erupsi di pantai (efek cough:
   batuk "uhuk!" + guncangan 2,8 detik). Sesudah: karakter masuk
   rumah, 2,5 detik kemudian sembunyi + lampu rumah menyala.
7. Perintah evakuasi — benar: Ikuti jalur ke titik kumpul;
   salah: Ambil barang-barang lagi (worry). Karakter pindah ke
   titik kumpul.
8. Erupsi mereda, Petugas BPBD tampil — benar: Tunggu konfirmasi
   petugas BPBD; salah: Pulang sekarang (worry). Penutup petugas,
   karakter pulang, atap berabu, petugas hilang sesudahnya.
9. Bersihkan abu — benar: Basahi abu dulu; salah: Sapu abu kering
   (cough). Sesudah: abu atap hilang.
10. Rizal batuk/mata perih — satu pilihan benar: Periksa ke
    puskesmas. Penutup: status kembali Normal, masker/kacamata dan
    jalur dilepas. Tombol **Lihat rangkuman**.
- Rangkuman: 5 poin pegangan (sumber resmi; jangan mendekat/mendaki,
  nelayan di luar radius; tas siaga+masker+kacamata+jalur; di dalam
  ruangan vs evakuasi; pulang setelah konfirmasi, abu basah, periksa
  kesehatan) → tombol **Main lagi** mengulang dari bab 0 dengan
  state awal penuh.

### Aturan interaksi
- Pilihan tampil sebagai chip melayang di dalam adegan; ketuk chip.
- Benar: chip hilang. Bila chip punya penjelasan, karakter
  menjelaskan dulu (awalan acak "Benar!"/"Benar sekali!"/"Betul, itu
  benar!") baru lanjut. Bab need>1: penghitung misi naik
  `(1/2)`, `(2/4)`, dst.
- Salah: awalan acak "Salah, ya!"/"Eits, itu salah!"/"Wah, itu
  salah!", penjelasan + efek animasi, chip **tetap ada**, boleh coba
  lagi tanpa batas, tanpa pengurangan skor (tidak ada skor).
- Selama karakter bicara: terkunci, misi berubah jadi
  "🔊 Karakter sedang menjelaskan. Tunggu sampai selesai."
- Selesai bab: tombol **Lanjut** (atau label khusus bab) muncul
  setelah penjelasan penutup selesai diucapkan.

### Suara (→ TextToSpeech Android id-ID)
- Tombol **Suara aktif/mati** dan **Ulangi suara** (mengulang ucapan
  terakhir, hanya bila tidak sedang bicara dan suara aktif).
- Kecepatan 1,22; pitch per karakter: Rintan 1,2; Rizal 1,15;
  Pak Kades 1,05; Petugas BPBD 1,1; Pak Nelayan 1,05.
- Pelafalan khusus: PVMBG/BPBD/BNPB/BMKG/WA dieja per huruf,
  "5 km" dibaca "5 kilometer", titik diganti seru untuk intonasi.
- Ucapan dipecah per kalimat; watchdog `panjang teks × 130 ms + 5 dtk`
  supaya tidak macet bila TTS gagal; karakter yang bicara beranimasi
  memantul.
- Di Kotlin: bila TTS Indonesia tidak tersedia, alur tetap jalan
  (teks tampil, kunci dilepas) — sama seperti HTML tanpa synth.

### Risiko portrait
- Panggung HTML 800×360 landscape; chip di koordinat absolut.
  Di portrait, posisi chip/karakter harus dipetakan ulang tanpa
  mengubah urutan, teks, dan syarat bab.

---

## 2. Tas Siaga (`Tas Siaga Erupsi.html`)

### Data barang (23: 11 penting `e`, 5 berguna `u`, 7 tidak perlu `x`)
- Penting (+10): Masker N95, Kacamata, Senter, Air minum, P3K,
  Dokumen, Power bank, Radio baterai, Makanan awet, Obat pribadi,
  Peta evakuasi — masing-masing dengan alasan tampil di hasil.
- Berguna (+4): Baju ganti, Uang tunai, Hand sanitizer, Selimut
  tipis, Peluit.
- Tidak perlu (−6): Televisi, Konsol game, Lukisan, Sofa, Sepatu
  hak, Gitar, Kipas angin.

### Level
| Level | Nama | Waktu | Barang tampil | Target skor |
|---|---|---|---|---|
| 1 | Waspada | 30 dtk | 12 | 40 |
| 2 | Siaga | 22 dtk | 15 | 55 |
| 3 | Awas | 16 dtk | 18 | 65 |

### Aturan
- Pool tiap level: **tepat 8 barang penting** dipilih acak dari 11,
  sisanya acak dari berguna+tidak perlu sampai jumlah tampil,
  lalu seluruh pool diacak (Fisher-Yates).
- Tas muat **8**. Ketuk barang → masuk tas; ketuk slot tas → keluar
  kembali ke pool (di akhir urutan pool). Tas penuh: tas bergetar +
  vibrasi 60 ms, barang tidak masuk.
- Timer turun 0,25 dtk per tick; bar lava menunjukkan proporsi waktu
  habis; waktu habis = langsung selesai.
- Skor berjalan tampil: penting +10, berguna +4, tidak perlu −6.
- Tombol **Lari Mengungsi!** mengakhiri kapan saja.
- Bonus akhir: `round(sisa waktu × 1,5)` + 10 bila barang penting
  di tas ≥ 6. Skor akhir = skor tas + bonus. **Tidak kumulatif**
  antarlevel (lihat temuan 2).
- Lulus bila skor akhir ≥ target level. Judul hasil:
  "Selamat, kamu selamat! 🎉" / "Belum aman, coba lagi 🌋".
- Hasil: rincian tiap barang di tas (ikon, nama, alasan, label
  +10 Penting/+4 Berguna/−6 Tidak perlu), barang penting yang
  tertinggal ditandai "Terlewat", tas kosong ada pesan khusus,
  1 dari 4 tips acak.
- Tombol hasil: lulus & belum tamat → "Lanjut ke Level N";
  lulus level 3 → "Kamu Tamat! Main Lagi"; gagal → "Ulangi Level".
  Selalu ada "Main dari Awal".

---

## 3. Jalur Aman (`Jalur Aman_ Mode Tantangan.html`)

### Peta (graf tetap, koordinat viewBox 340×420)
- 11 titik: Rumah (H), Jl. Kali (A), Simpang (B), Jl. Kebun (C),
  Jembatan (D), Pasar (E), Tanjakan (F), Sekolah (G),
  Titik A (S1, bonus 10), Shelter B (S2, bonus 20),
  Titik C (S3, bonus 10).
- 16 jalur dua arah dengan durasi tempuh detik:
  H-A 4, H-B 5, H-C 4, A-B 3, B-C 3, A-D 5, B-E 5, C-F 6, D-E 4,
  D-S1 4, E-G 4, E-S2 4, F-S3 4, F-E 5, G-S1 3, G-S2 4.
  Label durasi tampil di tiap jalur.

### Level
| Level | Nama | Waktu | Bahaya awal | Kejadian mendadak | Warga | Pool bahaya |
|---|---|---|---|---|---|---|
| 1 | Waspada | 42 | 3 | 0 | 0 | lahar, abu, tutup |
| 2 | Siaga | 36 | 4 | 1 | 1 | + macet |
| 3 | Awas | 31 | 5 | 2 | 2 | + rusak |
| 4 | Kritis | 27 | 6 | 2 | 2 | lahar ×2 di pool |
| 5 | Darurat | 24 | 7 | 3 | 3 | lahar ×2 di pool |

### Pembangkitan acak
- Jalur diacak; bahaya awal ditempatkan di jalur berbeda-beda,
  jenis acak dari pool, waktu aktif `round(4 + acak × T × 0,4)`.
- Kejadian mendadak (pohon tumbang) di jalur lain, waktu
  `round(T × 0,25 + acak × T × 0,4)`.
- Warga ditempatkan acak di titik A–G (bukan Rumah/titik kumpul).
- Jaminan bisa menang: jalur tercepat (Dijkstra; tutup/lahar/
  kejadian dianggap tertutup, abu/macet +3, rusak +2) harus
  ≤ 72% waktu level; coba ulang maks 80 kali. Catatan: bila 80 kali
  gagal, susunan terakhir tetap dipakai apa adanya.
- Ulang level = acak ulang penuh. Nyawa 3 untuk seluruh permainan;
  total skor kumulatif antarlevel.

### Aturan main
- Ketuk titik tetangga yang berkedip untuk bergerak; animasi jalan
  selama durasi jalur. Selama bergerak tidak bisa ketuk lain.
- Garis awan panas turun linear dari y=30 ke y=220 selama waktu
  level. Jalur yang salah satu ujungnya di atas garis = tertutup
  (ikon 🔥). Posisi pemain di atas garis−2 = kalah
  "Awan panas menyapu posisimu!".
- Status jalur: `tutup` selalu tertutup (⛔); `lahar` rawan (⚠️)
  sebelum waktunya, tertutup (🌊) sesudahnya, ada pengumuman saat
  mengalir; kejadian pohon: peringatan ⚠️ 3 detik sebelumnya +
  pengumuman, lalu tertutup (🌳); abu/macet/rusak = lambat.
- Ketuk jalur tertutup: **−10 poin, −2 detik**, vibrasi 80 ms,
  tidak bergerak.
- Menerobos jalur rawan: lahar −25, pohon akan tumbang −15.
- Jalur lambat: abu +3 dtk −5; macet +3 dtk; rusak +2 dtk −10.
- Jemput warga saat tiba di titiknya: **+30** langsung, dan tiap
  gerakan berikutnya **+1 detik per warga** yang dibawa.
- Waktu habis = kalah "Waktu habis, jalur ditutup abu dan material
  vulkanik."
- HUD: level + nyawa ❤️, sisa waktu, skor (total + skor level,
  plus 🧓 jumlah warga). Legenda ikon tetap tampil. Jalur yang
  sudah dilewati berwarna hijau selama tidak tertutup.

### Skor akhir level
- Menang (tiba di titik kumpul mana pun):
  `max(0, skor level + 100 + floor(sisa waktu × 3) + bonus titik
  kumpul + warga × 40)`, dijumlah ke total.
- Bintang: ≥250 ★★★, ≥170 ★★, selain itu ★.
- Kalah: skor level hangus, nyawa −1.
- Hasil: rute yang dilewati, sisa waktu + bonus, bonus titik
  kumpul, warga diselamatkan + bonus, skor level, total skor;
  kalah menampilkan nyawa tersisa. 1 dari 5 tips acak.
- Tombol: menang belum tamat → "Lanjut ke Level N"; menang level 5
  → "Tantangan Selesai! Main Lagi"; kalah nyawa masih ada →
  "Ulangi Level (jalur diacak ulang)"; nyawa habis → "Nyawa habis,
  mulai dari awal". Selalu ada "Mulai dari Awal" (nyawa 3, total 0).

---

## Cek paritas saat konversi selesai

- [ ] Teks semua bab simulasi, barang + alasan, tips, pesan game
      sama persis dengan HTML (termasuk emoji).
- [ ] Angka semua tabel level, skor, bonus, penalti, timer sama.
- [ ] Pengacakan: Fisher-Yates; pool Tas selalu 8 penting;
      pembangkit Jalur Aman dengan jaminan ≤72% / maks 80 coba.
- [ ] Simulasi: need 2 dan need 4, salah tanpa batas tanpa skor,
      kunci selama bicara, suara + ulangi suara, pitch per karakter.
- [ ] Tidak ada fitur tambahan di dalam logika main; skor tertinggi
      DataStore hanya menyimpan, tidak mengubah permainan.
- [ ] Unit test logika murni (skor Tas, pembangkit + Dijkstra Jalur
      Aman, transisi bab simulasi) dibandingkan ke daftar ini.
