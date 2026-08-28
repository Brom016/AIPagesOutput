PROMPT: Landing Page Bimbel Bahasa Inggris

Buat 1 file HTML (CSS+JS di dalamnya) untuk landing page bimbel Bahasa Inggris (SD/SMP/SMA/Umum/TOEFL/IELTS).

Warna — pakai persis ini sebagai CSS variable
css
:root {
  --color-gold: #A07830;
  --color-teal: #4BBFCF;
  --color-teal-dark: #2A9DAD;
  --color-gold-dark: #7A5A20;
  --color-black: #0A0A0A;
  --color-white: #FFFFFF;
  --color-light-bg: #F5F9FA;
  --color-gray: #6B7280;
  --color-gray-light: #E5E7EB;
  --color-text: #1F2937;
  --font-heading: 'Poppins', sans-serif;
  --font-body: 'Inter', sans-serif;
  --radius-sm: 6px;
  --radius-md: 12px;
  --radius-lg: 20px;
  --radius-full: 9999px;
}
Aturan pewarnaan per elemen
Navbar: fixed top, background putih transparan (rgba(255,255,255,.97)) + backdrop-blur. Logo: nama brand warna gold, tagline kecil di bawahnya warna teal huruf kapital. Link hover teal, panah dropdown rotate 180° saat hover.
Hero: fullscreen, background gradient gelap 3-stop (hitam→navy gelap→navy biru), + radial-gradient dekoratif gold & teal tersebar samar di belakang. Badge kecil border teal transparan. Judul dengan 2 frasa disorot — 1 gold, 1 teal. Angka statistik warna gold. Visual kanan: logo di tengah dengan 2 cincin dekoratif berputar (1 solid teal berputar searah jarum jam, 1 dashed gold berputar berlawanan arah) + animasi mengambang naik-turun pada logo.
Tentang: background putih. Box highlight dengan ikon kotak kecil gradient teal. Video dibungkus card hitam rounded, caption di bawah video pakai background gradient gold, teks putih.
Layanan: background --color-light-bg. Card putih dengan garis aksen gradient (gold→teal) yang muncul di atas card saat hover. Ikon dalam kotak gradient lembut (campuran teal+gold transparan). Tag kecil di bawah card warna teal.
Mengapa Pilih & Kepercayaan: 2 kolom sejajar. Kiri "Mengapa Pilih": grid 2x2 kartu kecil, hover border teal. Kanan "Kepercayaan": list item dengan border-kiri tebal — berselang-seling warna gold dan teal (item ganjil gold, genap teal), angka besar di kiri tiap item ikut warna border-nya.
Galeri: background --color-light-bg. Grid mozaik 5 kolom x 2 baris, item pertama besar (span 2x2). Overlay gradient hitam bawah muncul saat hover.
FAQ: background putih, max-width 800px. Item saat aktif: border teal + ring glow tipis (box-shadow teal transparan), background pertanyaan berubah gradient lembut teal-gold. Ikon plus jadi lingkaran teal solid + rotate 45° saat aktif. Jawaban pakai animasi max-height.
CTA Banner: background gradient hitam→navy gelap dengan radial-gradient dekoratif gold+teal. Highlight kata di judul warna teal.
Footer: background hitam solid. Social icon kotak kecil, hover jadi teal + naik dikit.
Tombol WA melayang: bentuk pill (bukan bulat penuh) berisi ikon + teks "Hubungi Kami" di sampingnya, warna resmi 
#25D366, ada titik merah kecil berkedip di pojok sebagai notification badge. Di layar HP, teks disembunyikan dan jadi bulat penuh (icon only).
Scroll-to-top: tombol bulat kecil warna gold, hover jadi gold lebih gelap, muncul setelah discroll.
Struktur halaman
Navbar — logo (ikon+teks 2 baris), menu (1 link langsung + 3 dropdown: Tentang/Portofolio/Karir masing-masing dengan 2-3 sub-link), 1 tombol CTA warna teal solid, hamburger di HP.
Hero — badge, judul 2 warna highlight, deskripsi, 2 tombol (gold solid + outline), 3 statistik, visual kanan logo dengan cincin animasi.
Tentang — 2 kolom: kiri teks + 4 item highlight (ikon+judul+deskripsi) + 1 tombol; kanan video YouTube + caption kutipan testimoni.
Layanan — grid 7 kartu program (SD/SMP/SMA/Umum/TOEFL/IELTS + 1 kartu "Dan Lainnya" dengan border dashed beda dari kartu lain), tiap kartu ada tag kecil di bawah.
Mengapa Pilih & Kepercayaan — 2 kolom: kiri grid 2x2 alasan (garansi, pembayaran fleksibel, jadwal fleksibel, layanan tanpa libur); kanan list 5 item bukti kepercayaan (tahun berdiri, jumlah kota, liputan media, jumlah alumni, status PT).
Galeri — grid mozaik 10 foto placeholder (gradient warna beda-beda per foto + ikon kamera + label), 4 tombol link di bawah.
FAQ — 10 pertanyaan accordion, klik untuk toggle, ditutup dengan CTA "Masih ada pertanyaan? → WA".
CTA Banner — background gelap dengan radial glow, judul+deskripsi+2 tombol.
Footer — 4 kolom (brand+sosmed, Layanan, Informasi, Kontak+tombol WA kecil), bottom bar copyright.
WA Float — pill button icon+teks, badge merah berkedip.
Scroll to Top — muncul setelah scroll, warna gold.
Interaksi JS
Dropdown navbar: hover di desktop, klik expand di mobile (dengan class .open pada .nav-item).
Hamburger toggle menu mobile.
FAQ: klik pertanyaan → toggle class .active pada item (ikon rotate, max-height jawaban berubah).
Scroll-to-top: toggle visibility berdasarkan posisi scroll, smooth scroll ke atas saat diklik.
Aturan wajib
Semua warna dari variable di atas, jangan bikin hex baru.
Font: Poppins (judul) + Inter (teks biasa) dari Google Fonts.
Responsive: breakpoint 1024px (footer 2 kolom, galeri 3 kolom), 900px (hero 1 kolom, visual disembunyikan), 768px (navbar hamburger, galeri 2 kolom), 480px (semua grid 1 kolom).
Tidak perlu meta SEO/WordPress boilerplate — HTML bersih siap pakai.
