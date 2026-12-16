# Plan: Rail Simulasi, Unduh 1/1/1, Font Hidup

Perintah Rizky 2026-12-16 23:49 WIB. Skill: Superpowers,
Antislop (ui/layoutmobile/pixel), UI/UX Pro Max, design frame
verification terhadap referensi Kidtopia dan mockup Konsep A tes1
(galeri tes1 tidak diubah).

## Audit kekakuan (penyebab tampilan kaku vs referensi)

1. Tipografi satu keluarga (Nunito) untuk semua: judul tidak punya
   karakter display bulat tebal seperti referensi.
2. Thumb card emoji di atas pastel datar; referensi memakai gambar
   besar penuh warna.
3. Bayangan abu tipis; referensi bayangan lembut berwarna, elemen
   melayang dan menumpuk (overlap).
4. Semua elemen sejajar grid rapi; referensi karakter menembus
   bingkai, lembar putih radius raksasa menimpa biru, card tengah
   dengan intipan card samping.
5. Tidak ada gerak: elemen muncul serentak; referensi terasa hidup
   dari kedalaman dan mikro-interaksi.

## Keputusan font (UI/UX Pro Max)

Fredoka 500/600/700 untuk judul, tombol, label navbar + Nunito
untuk isi. Fredoka huruf display rounded geometric, ramah
edukasi anak/masyarakat umum, terbaca besar, lisensi OFL,
dibundel sebagai aset. Nunito dipertahankan untuk teks panjang
karena humanis dan nyaman dibaca.

## Tugas

1. Simulasi: rail card level geser kiri-kanan, kepala gradasi +
   Kara mengintip, card terpilih terangkat + centang.
2. Unduh awal: 1 Sebelum (scene 1), 1 Saat (7), 1 Setelah (12);
   sisanya tombol Unduh pada card (Beranda + Video) dengan persen
   di pill.
3. Halaman Video: seksi Game Edukasi dihapus.
4. Validasi penanda geser: card ≤ 2 tanpa tombol Geser/Lihat
   selengkapnya (`perluPenandaGeser`).
5. Label seragam: tidak ada teks yang membedakan tampilan antar
   perangkat.
6. Hidup: card bergambar thumbnail asli, gelembung emoji menumpuk,
   bayangan berwarna, radius 28, animasi masuk berurutan, tekan
   card mengecil, navbar gradasi + indikator animasi, Kara
   mengintip di kepala Beranda/Simulasi, gelembung latar hero.
   Isi game/simulasi tidak berubah.

## Verifikasi

Analyze bersih (selain info deprecation lama), seluruh test
hijau, Actions hijau, preview vulkara.6666.web.id penanda versi
baru dan isi build baru terverifikasi.
