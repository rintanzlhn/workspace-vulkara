# Tanya-Jawab Revisi Navbar Vulkara — Ikon Tidak Tampil

Tanggal: 17 Desember 2026 (dini hari WIB)
Master kode: `d6c6266` (feat `e0b04ee` → merge)
Urutan kerja sesuai instruksi Rizky: eksekusi kode dan onlinekan
dulu (merge master, Actions, preview ter-update terverifikasi),
baru file tanya-jawab ini dibuat. Pertanyaan di bawah adalah
pertanyaan yang seharusnya ditanyakan ke Rizky sebelum revisi,
sudah diisi duluan dengan keputusan yang diambil + alasannya.
Kalau ada jawaban yang tidak sesuai keinginan Rizky, revisi
berikutnya tinggal mengubah keputusan itu.

## Latar masalah

Dari screenshot Rizky, ikon navbar bawah tidak tampil sama
sekali: tab aktif Video hanya lingkaran putih besar tanpa ikon,
tab lain hanya label menempel di bawah, Beranda hanya bayangan
gelap. Rizky mengonfirmasi ikon memang tidak ada/tidak tampil.

Akar penyebab yang ditemukan: ikon navbar memakai glyph font
MaterialIcons hasil subset (tree-shaking) build web. File font
itu tersaji dari URL yang sama setiap build
(`assets/fonts/MaterialIcons-Regular.otf`) dan nginx/Cloudflare
mengizinkannya di-cache 4 jam (`max-age=14400`). Browser yang
pernah membuka build lama memakai subset lama yang belum punya
glyph ikon navbar baru, jadi yang tampil ruang kosong di atas
label. Glyph di build server sendiri lengkap (diperiksa isi
font-nya), warna ikon di kode juga benar, jadi bukan salah
warna atau tertutup indikator — font lamanya yang tersaji dari
cache. Geometri lama memperparah tampilan: lebar tab mengikuti
panjang label, jadi tab Video yang labelnya pendek menjadi
lingkaran besar.

## Tanya-jawab

### 1. Ikonnya diperbaiki dengan cara apa: font ikon lagi atau gambar vektor?

**Keputusan:** ikon digambar sendiri sebagai vektor
(`CustomPaint`) dalam widget bersama `NavbarVulkara`
(`lib/core/widgets/navbar_vulkara.dart`), dipakai Splash dan
kerangka empat tab. Tidak lagi bergantung font ikon.

**Alasan:** akar masalahnya ketergantungan pada file font
subset yang bisa basi di cache. Ikon vektor dari kode selalu
tampil di build dan perangkat apa pun, garisnya bisa dibuat
tebal (2,4, ujung bulat) supaya terbaca kecil, dan buktinya
jelas: sesudah revisi, subset MaterialIcons di build tidak
lagi memuat glyph navbar sama sekali, tetapi ikon tetap
tampil. Alternatif "tetap font, perbaiki cache saja" ditolak
karena satu cache basi berikutnya mengulang masalah yang sama.

### 2. Bentuk ikonnya apa saja?

**Keputusan:** Beranda = rumah dengan pintu terisi, Video =
layar membulat dengan segitiga putar terisi, Simulasi = gunung
berapi terpancung dengan pancaran lava, Game = stik permainan
dengan salib arah dan dua tombol. Ukuran 24, di atas label.

**Alasan:** sama makna dengan ikon mockup Konsep A sebelumnya
(rumah, layar putar, gunung, stik), jadi pengguna tidak perlu
belajar ulang; bentuknya sederhana dan terbaca pada 24 piksel
untuk masyarakat umum.

### 3. Indikator tab aktif bentuknya bagaimana?

**Keputusan:** pill putih memanjang selebar tabnya, berisi
ikon di atas label, tinggi 58, keempat tab sama lebar
(`Expanded`) sehingga label sejajar rapi dan indikator tidak
pernah jadi lingkaran.

**Alasan:** keluhan screenshot adalah lingkaran putih terlalu
besar dibanding pill. Tab sama lebar adalah pola navbar bawah
standar (UI/UX Pro Max: bottom nav ≤5, target sentuh ≥48 —
di sini 58 dan selebar tab), dan rasa mockup Konsep A /
Kidtopia tetap sama: pill biru mengambang, aktif putih.

### 4. Warna ikon dan label tab tidak aktif seberapa terang?

**Keputusan:** putih 88% di atas gradasi biru samudra; tab
aktif biru samudra di atas putih. Label Fredoka 11,5.

**Alasan:** sebelumnya putih 72% terasa redup di screenshot.
88% memberi kontras di atas 6 banding 1 terhadap biru
samudra, lulus WCAG AA untuk teks kecil, tanpa membuat tab
tidak aktif menyaingi tab aktif.

### 5. Navbar Splash ikut diubah atau dibiarkan?

**Keputusan:** ikut, memakai widget `NavbarVulkara` yang sama;
duplikat kode navbar di Splash dan kerangka dihapus
(-226 baris).

**Alasan:** dua salinan kode adalah sumber perbedaan tampilan
antarlayar (Antislop). Satu widget = satu bahasa desain,
perbaikan berikutnya cukup di satu tempat.

### 6. Cache font di server diubah juga?

**Keputusan:** ya. Nginx preview `vulkara.6666.web.id` kini
memberi `Cache-Control: no-store, no-cache, must-revalidate`
juga untuk `.otf`/`.ttf`, di config live dan backup healer,
lalu nginx di-reload dan header-nya diverifikasi dari luar.

**Alasan:** ikon lain di aplikasi (cari, putar, layar penuh)
masih memakai font MaterialIcons; subset-nya berubah tiap
build, jadi tidak boleh basi di cache. Ini menutup akar
masalah untuk ikon non-navbar juga.

### 7. Galeri tes1 dan branch lama disentuh?

**Keputusan:** tidak. Galeri tes1 dibiarkan tanpa update
sesuai aturan Rizky; branch `kotlin` dan `webview` tidak
diubah.

**Alasan:** revisi ini hanya kerangka navbar aplikasi aktif.

### 8. Buktinya ikon benar-benar tampil, bukan hanya gaya berubah?

**Keputusan/bukti:**

- Test widget baru `test/navbar_vulkara_test.dart`: keempat
  ikon ada sebagai `CustomPaint` 24×24 dengan pelukisnya,
  indikator pill lebih lebar daripada tinggi, tinggi ≥48,
  label sejajar, ketukan memilih tab yang benar.
- Seluruh suite: 87 test lulus; analyze bersih dari error
  (sisa info deprecation lama).
- Render PNG navbar dengan font Fredoka asli diperiksa
  visual: keempat ikon terbaca, pill aktif seimbang.
- Build web: penanda ikon vektor ada di `main.dart.js`
  tersaji publik, penanda versi preview `?v=d6c6266`, header
  font `no-store` terverifikasi dari luar.
- Actions master `d6c6266`: Testing dan Build APK Release
  hijau terverifikasi API; Build APK Debug menyusul
  (artifact `vulkara-debug-d6c6266`).

### 9. Yang belum terbukti?

Visual di HP fisik dari APK debug terbaru belum dicoba Rizky;
itu langkah akhir pengujian seperti biasanya. Ikon vektor
tidak bergantung font, jadi risiko "ikon hilang" di APK
seharusnya nol, tetapi tetap perlu dilihat mata Rizky sekali.
