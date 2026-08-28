PROMPT: Landing Page Bimbel Kedinasan

Buat landing page HTML + CSS (single file, vanilla JS untuk interaksi) untuk bimbel persiapan tes kedinasan (UNHAN, CPNS, BUMN, PPPK, Poltekkes).

Design tokens (CSS variables — pakai persis ini)
css
:root {
  --primary: #1a6b3c;        /* hijau tua */
  --primary-light: #2d9e5f;
  --accent: #d63384;         /* pink magenta */
  --accent-light: #e8579a;
  --dark: #111111;
  --dark-2: #1e1e1e;         /* background footer */
  --gray: #555555;
  --gray-light: #f5f5f5;     /* background section selang-seling */
  --white: #ffffff;
  --border: #e0e0e0;
  --font-heading: 'Plus Jakarta Sans', 'Poppins', sans-serif;
  --font-body: 'Inter', 'Roboto', sans-serif;
  --shadow-sm: 0 2px 8px rgba(0,0,0,.08);
  --shadow-md: 0 8px 32px rgba(0,0,0,.12);
  --shadow-lg: 0 20px 60px rgba(0,0,0,.16);
  --radius: 12px;
  --radius-lg: 20px;
  --transition: .3s cubic-bezier(.4,0,.2,1);
}
Aturan pewarnaan per elemen
Topbar: gradient linear-gradient(135deg, var(--primary), #0f4a28), teks putih 90% opacity.
Navbar: sticky top, background putih, shadow --shadow-sm, link hover warna --primary dengan background rgba(26,107,60,.07).
Hero: background gradient 3-stop linear-gradient(135deg, #0a3d20 0%, var(--primary) 50%, #0d2e18 100%), ditambah radial-gradient dekoratif pink (rgba(214,51,132,.15)) dan hijau (rgba(45,158,95,.2)) sebagai ambient light. Bawah hero dipotong lengkung (clip-path ellipse) menyambung ke putih.
Badge hero: background rgba(214,51,132,.15), border rgba(214,51,132,.3), teks 
#f4a0c6, rounded-pill, backdrop-blur.
Highlight di headline: warna --accent.
Tombol primary: gradient --primary → --primary-light, shadow rgba(26,107,60,.35).
Tombol accent: gradient --accent → --accent-light, shadow rgba(214,51,132,.3).
Tombol outline: border & teks --primary, hover fill --primary teks putih.
Hero card (visual kanan): glassmorphism — background rgba(255,255,255,.08), backdrop-blur 20px, border rgba(255,255,255,.15).
Program pills: default rgba(255,255,255,.1); varian pink pakai rgba(214,51,132,.2) border rgba(214,51,132,.3) teks 
#f4a0c6.
Section Layanan: background --gray-light. Card putih, border --border, hover: naik (translateY -6px), border jadi --primary, ikon berubah gradient --primary→--primary-light.
Badge "Populer"/"Terlaris": gradient --accent→--accent-light, teks putih, rounded-pill kecil.
Section Video: background putih. Video wrapper shadow --shadow-lg, rounded-lg. Checklist item background --gray-light, ikon centang warna --accent.
Section Mengapa (4 kartu): background gradient vertikal --gray-light→putih. Card border-left 4px warna --primary, angka bernomor dalam kotak gradient --primary→--primary-light.
Section Percaya (6 kartu): background gradient --primary→
#0f4a28 (full hijau gelap). Card glassmorphism rgba(255,255,255,.08), teks judul putih, deskripsi rgba(255,255,255,.65).
Section Galeri: background --gray-light. Item placeholder gradient hijau muda linear-gradient(135deg, #e8f5ef, #d4eadd), overlay hover gradient dari rgba(26,107,60,.7) ke transparan.
FAQ: background putih, max-width 800px center. Item border --border, saat open border jadi --primary + shadow. Ikon plus dalam lingkaran --gray-light, saat open background --primary teks putih dan rotate 45deg (jadi bentuk X). Jawaban pakai transisi max-height (bukan display none) untuk animasi smooth.
CTA Banner Penutup: gradient --accent→--accent-light, teks putih, tombol background putih teks --accent.
Footer: background --dark-2 (
#1e1e1e), teks rgba(255,255,255,.75). Social icon kotak rounded, hover background --accent.
WA Float Button: warna resmi 
#25d366, animasi pulse infinite pada box-shadow, bubble tooltip putih muncul on hover (bukan selalu tampil).
Struktur halaman
Topbar — kiri: ikon lokasi + cakupan kota, link WA klik-to-chat, email (disembunyikan di mobile ≤768px). Kanan: tombol "Hubungi Kami".
Navbar — sticky, logo (brand text 2 warna: kata pertama --primary/dark, kata kedua --accent), menu 3 link langsung + 3 dropdown hover ("Tentang": Promosi/Cabang/Artikel, "Portofolio": Kegiatan Offline/Online, "Karir": Tim/Magang/Tentor), CTA button, hamburger 3-garis muncul di mobile.
Hero — min-height 90vh, badge, headline dengan highlight, deskripsi, 2 tombol CTA (accent + outline), 4 stat item dengan divider border-top tipis, kartu visual glassmorphism kanan berisi grid pill program (disembunyikan di layar ≤992px).
Layanan — grid 7 kartu (auto-fit minmax 240px), ikon dalam kotak rounded gradient lembut, 2 kartu dengan badge.
Video Profil — grid 2 kolom, iframe YouTube aspect-ratio 16:9 rounded shadow besar, 4 poin checklist + CTA.
Mengapa Pilih Kami — grid 4 kartu border-left aksen, angka besar dalam kotak gradient.
Mengapa Percaya — grid 6 kartu glassmorphism di atas background hijau gelap.
Galeri — grid 8–10 placeholder ikon+label dengan overlay gradient saat hover, baris tombol link ke halaman terkait.
FAQ — accordion 8–10 item, toggle via JS (max-height transition), ikon rotate 45° saat terbuka.
CTA Banner Penutup — full-width gradient pink, judul+deskripsi+tombol besar.
Footer — 4 kolom (brand+sosial, Program, Tentang, Karir & Kontak), bottom bar copyright + tagline.
WA Float Button — fixed kanan bawah, animasi pulse, tooltip bubble on hover.
Constraint teknis
Semua warna wajib pakai variable di atas — jangan tambah hex baru selain yang didefinisikan.
Google Fonts: Plus Jakarta Sans (400;500;600;700;800) + Inter (400;500;600).
scroll-behavior: smooth di html, box-sizing: border-box global reset.
Responsive breakpoint: 992px (hero jadi 1 kolom, visual card disembunyikan), 768px (nav jadi hamburger, galeri 2 kolom), 480px (galeri 1 kolom, hero-btns jadi vertikal).
Tidak perlu meta SEO/schema/WordPress boilerplate — HTML bersih siap pakai.
