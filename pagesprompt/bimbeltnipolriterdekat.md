PROMPT: Landing Page Bimbel TNI Polri

Buat 1 file HTML (CSS+JS di dalamnya) untuk landing page bimbel persiapan TNI & Polri, gaya premium/formal (bukan playful).

Warna & font — pakai persis ini
css
:root {
  --color-navy: #0A1628;
  --color-navy-mid: #102040;
  --color-navy-light: #1A3260;
  --color-gold: #C8A84B;
  --color-gold-light: #E8C76B;
  --color-gold-pale: #F5E8C0;
  --color-red: #C0392B;
  --color-white: #FFFFFF;
  --color-off-white: #F8F7F4;
  --color-gray-100: #F1EFE9;
  --color-gray-200: #DDD9CE;
  --color-gray-400: #9E9780;
  --color-gray-600: #5A5548;
  --color-gray-800: #2C2920;
  --font-display: 'Playfair Display', Georgia, serif;   /* aksen italic elegan */
  --font-heading: 'Oswald', 'Arial Narrow', sans-serif;  /* semua judul, tegas & militer */
  --font-body: 'Source Serif 4', Georgia, serif;          /* paragraf */
  --font-ui: 'Barlow', Arial, sans-serif;                 /* label kecil, UI, tombol */
}
Aturan pewarnaan & tipografi per elemen
Topbar: background --color-navy-mid, border-bottom tipis gold transparan. Ikon+teks kontak kecil pakai font-ui.
Navbar: sticky, background solid --color-navy. Logo: emblem bulat gradient gold sebagai ikon inisial + nama brand 2 warna (putih + gold) + tagline kecil di bawahnya huruf kapital. Link menu font-heading uppercase huruf, underline gold muncul dari tengah saat hover, dropdown submenu turun dari bawah dengan border-top gold tebal 2px.
Hero: tinggi 90vh. Background navy dengan overlay gradient diagonal + pattern garis diagonal tipis (opacity 0.04) + aksen shape gold transparan menempel di kanan (clip-path polygon). Badge kecil pill gold-pale. Judul besar font-heading, 1 baris pakai frasa italic font-display warna gold sebagai highlight. Statistik dengan border-top tipis pemisah. Visual kanan: lingkaran emblem besar dengan 2 cincin berputar (beda arah & kecepatan), ikon besar di tengah + teks; 3 kartu mengambang di sisi kanan emblem dengan animasi float bertahap (delay berbeda tiap kartu).
Stats strip: background gradient navy-mid→navy-light, 5 kolom dengan border-kanan tipis pemisah antar kolom (kecuali kolom terakhir).
Tentang: background off-white. Box kutipan dengan border-kiri gold tebal, teks italic font-body. Kartu visual kanan: background gradient navy dengan glow dekoratif, ikon besar + judul + deskripsi + grid 2x2 mini-stat di dalamnya.
Mengapa Kami (2 kartu besar): background off-white. Tiap kartu ada garis aksen gradient (navy→gold) yang muncul di atas saat hover. Header kartu: ikon kotak gradient navy + judul font-heading + subjudul kecil warna gold. List item pakai bullet custom bulat gradient gold sebagai checkmark.
Layanan (grid kartu program): background navy solid dengan radial-gradient dekoratif gold samar di pojok. Card transparan tipis (rgba(255,255,255,.04)) dengan border gold transparan, hover border jadi gold solid + background sedikit terang + naik.
Tabel Wilayah: card putih dengan shadow, header tabel gradient navy, baris hover highlight gold transparan tipis. Kolom "Cabang Terdekat" teks warna gold bold. Badge status: hijau untuk "Tersedia", gold pucat untuk "Segera".
Galeri: background putih. Grid mozaik 3 kolom x 2 baris, item pertama span 2 kolom. Placeholder pakai gradient navy→gold transparan. Overlay gradient navy gelap muncul dari bawah saat hover, sub-teks warna gold.
Testimonial: background navy dengan pattern SVG dekoratif sangat samar. Card transparan tipis border gold transparan. Tanda kutip besar font-display di pojok kanan atas (opacity rendah). Bintang & info testimoni warna gold, avatar bulat gradient gold dengan inisial.
CTA Banner: background solid gradient gold (bukan navy) — kontras dari section lain. Judul warna navy (bukan putih, karena background terang).
Footer: background navy solid. Judul kolom underline tipis gold. Link punya efek chevron "›" gold yang muncul saat hover + link geser sedikit ke kanan.
WA Float: bulat solid 
#25D366, ada animasi mengambang naik-turun terus-menerus (bukan cuma pulse).
Back to Top: bulat gold solid, posisi di atas tombol WA (beda ketinggian bottom).
Struktur halaman
Topbar — kontak (telepon/email/lokasi) kiri, sosial media kanan.
Navbar — emblem+logo 2 baris, menu (4 dropdown: Bimbel TNI, Bimbel Polri, Portofolio, Karir + 2 link langsung: Blog, Kontak), CTA button, hamburger mobile.
Hero — badge ganda (badge pill + tag teks), judul 3-4 baris dengan 1 baris italic gold + 1 baris lebih kecil warna abu, deskripsi, 2 tombol (gold solid + outline putih), 3 statistik dengan divider, visual kanan emblem berputar + 3 kartu mengambang (garansi, aplikasi CAT, mitra sekolah).
Stats Strip — 5 angka sejajar dengan divider antar kolom.
Tentang — 2 kolom: kiri teks + kutipan box + 2 tombol; kanan kartu gradient navy dengan 4 mini-stat (alumni, provinsi, garansi, hari layanan).
Mengapa Kami — 2 kartu besar sejajar: kartu 1 "Bimbel Polri" (4 poin keunggulan + CTA), kartu 2 "Bimbel TNI" (7 poin keunggulan + CTA).
Layanan — grid 13 kartu program (Polri, TNI, Akmil, Akpol, AAU, AAL, PA PK TNI, SIPSS, Bintara Polri, Bintara TNI, Tamtama Polri, Tamtama TNI, + 1 kartu "Dan Lainnya" dengan style beda/dashed), 1 CTA di bawah.
Tabel Wilayah — tabel lengkap 38 provinsi dengan kolom: nomor, provinsi, kota utama, cabang terdekat, status (tersedia/segera). Baris kota pusat (misal kota kantor pusat) diberi background highlight + badge "PUSAT" kecil. CTA di bawah tabel untuk tanya cabang.
Galeri — grid mozaik 6 foto placeholder (item pertama besar), overlay label saat hover, 1 CTA lihat semua galeri.
Testimonial — grid 6 kartu testimoni (bintang, kutipan, avatar inisial, nama+info), 1 CTA lihat semua alumni.
CTA Banner — background gold, judul+deskripsi (kiri) + 2 tombol (kanan), layout horizontal (bukan center-stack).
Footer — 4 kolom (brand+sosmed, Layanan, Informasi, Kontak dengan 4 item ikon: WA/email/jam operasional/badan hukum), bottom bar copyright+link kebijakan.
WA Float — bulat animasi mengambang.
Back to Top — bulat gold, muncul setelah scroll.
Interaksi JS
Dropdown navbar: hover di desktop; di mobile klik toggle class .menu-open pada <li> untuk expand submenu.
Hamburger toggle .active pada nav mobile.
Scroll listener: toggle .visible pada tombol back-to-top setelah scroll melewati threshold, smooth scroll ke atas saat diklik.
Elemen hero pakai animasi fade-in-up saat load (dengan delay berjenjang antar elemen — badge dulu, lalu judul, deskripsi, tombol, statistik).
Aturan wajib
Semua warna dari variable di atas, jangan bikin hex baru.
4 Google Fonts: Playfair Display, Oswald, Source Serif 4, Barlow.
Font Awesome untuk ikon (bukan SVG inline atau emoji) — kecuali ikon besar dekoratif di hero/kartu yang boleh emoji.
Responsive breakpoint: 1100px (services 3 kolom, footer 2 kolom), 900px (hero 1 kolom, visual disembunyikan, galeri 2 kolom), 768px (navbar hamburger, testimonial & career 1 kolom), 480px (services 2 kolom).
Tidak perlu meta SEO/WordPress boilerplate — HTML bersih siap pakai.
