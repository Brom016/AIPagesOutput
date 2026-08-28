PROMPT: Landing Page Bimbel PKN STAN

Buat 1 file HTML (CSS+JS di dalamnya) untuk landing page bimbel persiapan PKN STAN.

Warna & font — pakai persis ini
css
:root {
  --primary: #1A3A6B;
  --primary-dark: #0F2347;
  --accent: #F4A800;
  --accent-light: #FFD166;
  --white: #FFFFFF;
  --light-bg: #F5F7FA;
  --text: #1E1E2E;
  --text-muted: #6B7280;
  --border: #E5E7EB;
  --radius: 12px;
  --radius-sm: 6px;
  --font-heading: 'Poppins', sans-serif;
  --font-body: 'Plus Jakarta Sans', sans-serif;
}

Warna hijau 
#D1FAE5/
#065F46 khusus untuk badge status "Tersedia" di tabel wilayah (bukan bagian token utama).

Teks/copy wajib (pakai kata-kata ini)
Hero badge: "Bimbel STAN #1 Terpercaya Indonesia"
Hero judul: "Bimbel PKN STAN" + baris highlight warna accent "Terbaik di Indonesia"
Hero stat: 500+ Alumni Lulus, 30+ Kota di Indonesia, 2019 Berdiri Sejak
Kartu progress hero: 4 baris progress bar — TKD/SKD 92%, Psikotes 88%, Tes Fisik 85%, Lolos Akhir 78%
Section Tentang: sebutkan "PT. Pendidikan Abdi Negara", "500+ alumni", "kisi-kisi terbaru"
Keunggulan (4 kartu bernomor 01-04): Garansi 100%, Pembayaran & Pembelajaran Fleksibel, Pelayanan Tanpa Libur, Belajar Semua Alur Tes
Kepercayaan (7 item list): berdiri sejak 2019, 30+ kota, diliput 10+ media, 1.000++ alumni group, aplikasi CAT terbaru, berdiri atas nama PT, kerjasama 100+ sekolah
Kartu statistik kepercayaan (6 angka dalam kartu gelap): 500+ Alumni Lulus STAN, 30+ Kota, 10+ Liputan Media, 2019 Tahun Berdiri, 100+ Sekolah Mitra, 1000+ Alumni Grup
Layanan (8 kartu): Bimbel PKN STAN Offline, Bimbel STAN Online, Bimbel STAN Gratis, Tryout CAT STAN, Bimbel Fisik STAN, Bimbel SKD STAN, Bimbel Psikotes STAN, Dan Layanan Lainnya
Tabel wilayah: kolom No/Provinsi/Kota Utama/Status, isi 38 baris semua provinsi Indonesia dengan Yogyakarta sebagai baris pertama, semua status "Tersedia"
Galeri: 6 item (1 featured lebih besar) — Kegiatan Bimbel Offline, Bimbel Online via Zoom, Tryout CAT STAN, Latihan Fisik Bersama, Sesi Psikotes, Wisuda & Pelepasan Alumni
Struktur & animasi per section (timing ditulis eksplisit)

1. Navbar — position: fixed, background transparan di atas hero. Animasi/JS wajib: scroll listener menambah class .scrolled pada #site-header setelah scroll melewati threshold (mis. 50px), yang mengubah background: transparent → var(--primary-dark) dan menambah shadow, transisi .3s ease pada property background, box-shadow. Logo kotak dengan inisial. Dropdown: posisi left: 50%; transform: translateX(-50%) translateY(10px), opacity: 0 → 1, visibility: hidden → visible, muncul dengan efek "panah kecil" segitiga kecil di atas dropdown (elemen ::before rotate 45°) menunjuk ke parent menu. Ikon chevron svg rotate 180° saat menu di-hover.

2. Hero — fullscreen (min-height: 100vh), background gradient 3-stop diagonal (primary-dark → primary → biru lebih terang 
#1e5799). Overlay 2 radial-gradient dekoratif (oranye tipis, putih tipis) + pattern SVG garis silang berulang opacity 0.03. Badge dengan titik kecil berdenyut — animasi wajib: @keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:.5;transform:scale(1.3)} } diterapkan pada .hero-badge-dot dengan animation: pulse 2s infinite. Highlight judul warna accent, ditampilkan sebagai block (baris baru). Visual kanan: kartu utama putih rounded shadow besar berisi badge kecil "⭐ Terpercaya" menempel di pojok atas (posisi absolute, negative offset), header kartu (ikon+judul), dan 4 progress bar horizontal dengan fill gradient (primary→accent) sesuai persentase masing-masing (bar TIDAK usah dianimasikan mengisi — cukup width statis sesuai persentase). 2 kartu mengambang kecil (statis, tanpa animasi gerak) diposisikan absolute di pojok kiri-bawah dan kanan-atas visual, masing-masing menampilkan 1 angka+label.

3. Tentang Kami — section sederhana, cuma judul+deskripsi tengah, tanpa gambar/kartu.

4. Keunggulan (Why Us) — background --light-bg. Grid 4 kartu, tiap kartu ada angka besar transparan (opacity 0.5, warna accent-light) sebagai nomor urut di pojok atas. Animasi hover wajib: garis aksen gradient (primary→accent) di bagian atas kartu default transform: scaleX(0) lalu jadi scaleX(1) saat hover (transform-origin: left), transisi .3s ease; kartu itu sendiri transform: translateY(-5px) + shadow muncul + border jadi transparan saat hover.

5. Kepercayaan (Trust) — 2 kolom: kiri list 7 item trust (ikon kotak solid primary + teks judul + subteks abu), tiap item card putih border, hover border jadi primary + shadow. Kanan: kartu gelap solid --primary-dark rounded besar berisi grid 2x3 mini-stat (angka besar warna accent + label).

6. Layanan — grid 8 kartu putih border. Animasi hover wajib: saat hover, background kartu berubah jadi --primary-dark (bukan translateY doang), teks judul & deskripsi ikut berubah jadi putih, ikon-wrap background jadi oranye transparan, panah "→" berubah warna jadi accent — semua transisi .3s ease, plus kartu naik translateY(-6px) dan shadow besar gelap.

7. Tabel Wilayah — card shadow, header tabel solid --primary-dark teks putih, badge status hijau pucat dengan bullet "●" kecil di depan teks (via ::before), hover baris background jadi --light-bg.

8. Galeri — grid 3 kolom, item pertama "featured" span 2 kolom + 2 baris dengan aspect-ratio 16:9 (sisanya 4:3). Placeholder gradient primary→primary-dark dengan emoji besar. Overlay gradient gelap dari bawah muncul saat hover (opacity 0→1), scale gambar 1.05 jika pakai foto asli.

9. CTA Section — background gradient primary-dark→primary, 1 lingkaran radial-gradient oranye dekoratif besar di pojok kanan-atas (position:absolute, ukuran 600px, pointer-events:none). Tombol WhatsApp warna hijau resmi 
#25D366 terpisah dari tombol accent biasa.

10. Footer — background --primary-dark, 4 kolom. Link punya efek padding-left bertambah 4px saat hover (bukan cuma ganti warna).

11. Mobile Nav (fullscreen overlay) — display:none default, display:flex saat class .open ditambahkan. Menutupi seluruh layar (position:fixed; inset:0), background solid primary-dark, isi menu vertikal dengan heading kategori (Portofolio/Tentang/Karir) dan sub-link di bawahnya.

Interaksi JS wajib
Scroll listener: toggle .scrolled pada navbar setelah scroll > 50px.
Hamburger: toggle class .active pada tombol (animasi garis jadi silang X: garis 1 translateY(7px) rotate(45deg), garis 2 opacity:0, garis 3 translateY(-7px) rotate(-45deg)) + toggle class .open pada .mobile-nav untuk menampilkan/menyembunyikan menu fullscreen mobile.
(Opsional tapi disebut di HTML asli via atribut data-animate) — elemen dengan atribut data-animate="fade-up", "fade-left", "fade-right" mendapat efek fade+translate saat masuk viewport lewat Intersection Observer.
Aturan wajib
Semua warna dari variable di atas — kecuali badge hijau status tabel yang memang beda token.
Google Fonts: Poppins (heading) + Plus Jakarta Sans (body).
Breakpoint: 1024px (hero 1 kolom, trust grid 1 kolom, footer 2 kolom), 768px (navbar hamburger, galeri 2 kolom, trust-stats 2 kolom, footer 1 kolom), 480px (galeri 1 kolom, tombol vertikal).
Tidak perlu meta SEO/WordPress boilerplate — HTML bersih siap pakai.
