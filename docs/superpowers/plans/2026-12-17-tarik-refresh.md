# Plan: Tarik-untuk-Menyegarkan Layar Wadah Vulkara

Perintah Rizky 2026-12-17 00:10 WIB: "pada setiap layar buat saat
aplikasi layar ditarik dari atas ke bawah menjadi refresh dan ada
animasi icon loading". Dikerjakan dengan Superpowers + Antislop
(ui/layoutmobile/code) + UI/UX Pro Max. Galeri tes1 tidak diubah;
branch kotlin/webview tidak disentuh; isi game/simulasi tetap.

## Desain

- Komponen bersama `SegarkanVulkara`
  (`lib/core/widgets/segarkan_vulkara.dart`): mendengarkan
  overscroll vertikal dari guliran anak. Tarikan melewati ambang
  72px lalu jari dilepas = muat ulang. Rail horizontal di dalam
  layar diabaikan (filter sumbu vertikal), momentum gulir tanpa
  jari tidak memicu (wajib `dragDetails`).
- Indikator bukan spinner Material: pill putih berisi ikon gunung
  berapi di dalam cincin busur samudra dengan titik lava di
  ujungnya. Saat ditarik busur mengisi mengikuti tarikan dan
  tulisan berubah "Tarik untuk menyegarkan" → "Lepas untuk
  menyegarkan"; saat memuat cincin berputar dan tulisan
  "Menyegarkan…". Minimum tampil 650ms supaya muat ulang lokal
  yang sekejap tidak berkedip; data tetap dimuat sungguhan.
- Kurangi-gerak (`disableAnimations`): ikon tidak berputar, pill
  tampil diam dengan tulisan selama memuat.
- Gagal muat ulang: SnackBar "Gagal menyegarkan. Coba tarik lagi,
  ya." Pill selalu hilang sesudahnya.
- Semua guliran wadah ber-physics `AlwaysScrollableScrollPhysics`
  supaya tarikan bekerja walau isi pendek.
- Seret mouse/trackpad diaktifkan di `main.dart` supaya preview
  web bisa ditarik tanpa layar sentuh.

## Layar dan data yang dimuat ulang

| Layar | Data dimuat ulang dari sumbernya |
|---|---|
| Beranda | Skor tertinggi gabungan (SkorStore) + status tersimpan video rail Sebelum Erupsi (file sungguhan) |
| Video Materi | Status tersimpan 17 video (file sungguhan) |
| Daftar Video per kategori | Status tersimpan video kategori itu; keadaan kosong ikut bisa ditarik |
| Pilih Skenario | Daftar level/titik mulai bab dibaca ulang dari DataSimulasi (statis, tanpa server); pilihan level dipertahankan |
| Menu Game | Skor tertinggi Tas Siaga + Jalur Aman (SkorStore) |

Tanpa refresh (sengaja): Splash, Pemutar Video, Tas Siaga, Jalur
Aman, Simulasi Animasi — gestur tarik tidak menginterupsi
permainan/simulasi/pemutaran yang sedang berjalan.

## Test

`test/tarik_refresh_test.dart` (6 tes): tarik jauh memicu muat
ulang + pill gunung tampil (isi pendek tetap bisa), tarik sedikit
tidak memicu, kurangi-gerak tanpa putaran, Menu Game menampilkan
skor baru sesudah ditarik, empat tab kerangka + Daftar Video punya
refresh, layar game/simulasi aktif tidak punya refresh.

## Alur rilis

feat/tarik-refresh → merge master → push → Actions Testing +
Build APK Debug + Build APK Release hijau → deploy preview
vulkara.6666.web.id penanda `?v=<commit>` + verifikasi isi tersaji
→ dokumen workspace (DAFTAR_HALAMAN, DECISIONS, plan ini) push.

## Tambahan mendesak 00:19 WIB: preview menampilkan UI lama

Penyebab: service worker lama di browser Rizky menyajikan
`main.dart.js` lama dari Cache Storage; index Flutter online-first
sehingga server terbukti baru tetapi UI tetap lama, dan penanda
`?v=` di bootstrap saja tidak cukup karena bootstrap lama menunjuk
`main.dart.js` tanpa versi.

Perbaikan permanen (commit `5eff7a7`, master `0532308`): build web
`--pwa-strategy=none`, script pembersih di `web/index.html`
(unregister SW lama + hapus Cache Storage + reload sekali berpenanda
sessionStorage hanya bila ada yang dibersihkan), deploy memberi
`?v=968b68b` pada URL bootstrap dan `mainJsPath` main.dart.js.

## Tambahan 00:26 WIB: audit bahasa sederhana

Semua teks kerangka wadah diaudit dengan Antislop copywriting +
human: bahasa masyarakat umum, pendek, hangat, tanpa istilah
teknis ("card", "tersimpan di HP", "video awal", "server",
"Text-to-Speech"). Isi game/simulasi/video paritas HTML tidak
diubah maknanya. Commit `4631872`, master akhir `968b68b`.
