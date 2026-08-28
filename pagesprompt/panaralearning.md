PROMPT: Landing Page Platform Pelatihan Kerja

Buat 1 file HTML (CSS+JS di dalamnya) untuk landing page platform pelatihan kerja/karir (target: fresh graduate & pencari kerja, program: admin sales, digital marketing, HRD, content writer, video editor, web developer, dll).

Warna — pakai persis ini sebagai CSS variable
css
:root {
  --green-main: #2d9e4f;
  --green-dark: #1a5c2a;
  --gold-main: #f0b429;
  --gold-dark: #c88e00;
  --text-main: #1e2d1f;
  --white: #ffffff;
  --font-heading: 'Plus Jakarta Sans', sans-serif;
  --font-body: 'DM Sans', sans-serif;
}
Struktur halaman (urut dari atas)
Header — logo 2 baris (nama besar + tagline kecil di bawahnya), menu horizontal (2 link langsung: Pelatihan Kerja, Info Magang + 2 dropdown: "Tentang" berisi Promosi/Cabang/Artikel, "Portofolio" berisi Kegiatan Offline/Online), 1 tombol CTA "Daftar Sekarang" nempel di ujung kanan menu (bukan tombol terpisah, tapi item terakhir di dalam menu itu sendiri), hamburger di HP.
Hero — background gradient hijau dengan pattern dekoratif halus di belakang. Badge kecil di atas judul ("Anak Perusahaan PT..."), judul besar 3 baris dengan 1 frasa disorot warna beda, deskripsi, 2 tombol (1 solid warna emas, 1 outline putih transparan), 3 angka statistik berjajar. Di kanan (desktop): 1 kartu berisi daftar 6-7 posisi kerja yang bisa dipelajari, tiap posisi = ikon kecil + nama.
Kenapa Pilih Kami — grid 4 kartu (ikon + judul + deskripsi 1-2 kalimat): garansi, pembayaran fleksibel, layanan tanpa libur, mentoring aktif di grup diskusi.
Angka Kepercayaan — section background hijau tua solid. Label kecil warna emas di atas judul. Grid 6 kotak angka besar (tahun berdiri, jumlah kota, liputan media, jumlah alumni, sekolah mitra, status badan hukum PT).
Program/Posisi — grid 9 kartu program (ikon+judul+deskripsi pendek): Admin Sales, Fundamental Skill, Digital Marketing, HRD, Content Writer, Video Editor, Content Designer, Website Developer, Dan Lainnya. 1 tombol CTA di bawah grid.
Galeri — grid 10 kotak placeholder (ikon besar + label teks di bawahnya, background solid/gradient lembut, bukan foto asli). 3 tombol link kartu di bawah (Galeri Materi, Galeri Kegiatan, Cabang Kami).
CTA Penutup — background solid, judul + deskripsi + 2 tombol (1 warna utama untuk "Daftar Sekarang", 1 putih untuk "Tanya via WhatsApp").
Footer — 4 kolom (brand+tagline+deskripsi+ikon sosmed, Program, Tentang, Kontak), baris copyright di bawah.
Interaksi JS
Dropdown menu: buka saat hover (desktop), expand accordion saat diklik di mobile.
Hamburger toggle menu mobile.
Aturan wajib
Semua warna dari variable di atas — hijau untuk elemen utama/section gelap, emas untuk aksen CTA dan angka penting, jangan bikin hex baru.
Font: Plus Jakarta Sans (judul) + DM Sans (teks biasa) dari Google Fonts.
Responsive: menu jadi hamburger di HP, semua grid jadi 1-2 kolom di layar sempit.
Tidak perlu meta SEO/WordPress/Cloudflare boilerplate — HTML bersih siap pakai.
