PROMPT: Landing Page Bimbel SMA Semi Militer

Buat 1 file HTML lengkap (CSS + JS di dalamnya) untuk landing page bimbel SMA Semi Militer & SMA Unggulan.

Warna, copy-paste persis ini di CSS:

css
:root {
    --hijau-tua: #1a5c2a;
    --hijau: #2d7a3a;
    --hijau-muda: #3a9e4a;
    --biru-tua: #1a3a8c;
    --biru: #2451c8;
    --biru-muda: #3a6beb;
    --gelap: #111827;
    --gelap2: #1f2937;
    --abu-teks: #6b7280;
    --abu-bg: #f3f4f6;
    --putih: #ffffff;
    --gold: #fbbf24;
}

Font: Plus Jakarta Sans (judul) + Inter (teks biasa), ambil dari Google Fonts.

Urutan section dari atas ke bawah — buat persis urutan ini:

Navbar — background transparan di atas, logo kiri, menu tengah, tombol WA kanan, hamburger di HP. Nempel di atas terus (fixed).
Ticker berjalan — 1 baris teks bergerak dari kanan ke kiri terus-menerus (kayak running text), isi 5-6 keunggulan singkat dipisah titik "•".
Hero — tinggi penuh 1 layar. Background gradasi gelap hijau-navy. Ada badge kecil di atas judul, judul besar dengan 2 kata disorot warna beda (hijau & biru), deskripsi, 2 tombol, dan 4 angka statistik di bawahnya (kota, alumni, tahun, mitra sekolah). Di sisi kanan (desktop saja) ada kartu gambar + 2 kotak kecil info.
Tentang Kami — 2 kolom. Kiri: video YouTube dibungkus rounded card. Kanan: judul + 2 paragraf + 4 kotak fitur kecil (ikon+teks) + 2 tombol.
Layanan (3 kartu program) — kartu 1 & 2 pakai header hijau, kartu 3 pakai header biru. Tiap kartu ada judul, badge kecil, daftar list dengan checkmark, tombol di bawah.
Kenapa Pilih Kami — 2 kolom sejajar. Kiri: 4 kartu alasan kecil dalam grid 2x2. Kanan: 5 baris list kepercayaan (tahun berdiri, jumlah kota, dll) masing-masing dengan ikon kotak.
Angka Pencapaian — background gradasi hijau ke biru gelap, 4 kartu angka besar berjajar.
Galeri Foto — grid foto, 1 foto pertama dibuat lebih besar (2x ukuran normal), sisanya kotak biasa. Klik foto → buka fullscreen dengan tombol tutup.
FAQ — daftar 10 pertanyaan, klik untuk buka/tutup jawaban, ikon plus berubah jadi silang saat terbuka.
CTA Penutup — background gelap, judul besar 2 baris, deskripsi, 2 tombol besar.
Footer — 4 kolom (info brand+sosmed, link layanan, link cepat, kontak+WA), garis pemisah, baris copyright paling bawah.
Tombol WA melayang — pojok kanan bawah, ada animasi lingkaran berdenyut di sekelilingnya, bubble teks kecil muncul di sampingnya.
Tombol "kembali ke atas" — muncul setelah scroll ke bawah, klik langsung balik ke atas halus.

Interaksi yang wajib ada (JS):

Menu HP buka-tutup pas hamburger diklik
FAQ buka-tutup per item
Foto galeri klik → fullscreen popup
Tombol "ke atas" muncul otomatis pas scroll turun
Elemen muncul dengan animasi fade masuk pas discroll ke section itu (efek reveal on scroll)

Aturan tambahan:

Semua section harus responsif — di HP jadi 1 kolom, menu jadi hamburger
Jangan pakai meta tag SEO atau kode WordPress, cukup HTML bersih
Semua warna pakai variable CSS yang sudah disediakan di atas, jangan bikin warna baru sendiri
