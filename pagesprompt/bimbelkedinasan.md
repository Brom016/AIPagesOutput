PROMPT: Landing Page Bimbel Kedinasan (STAN, IPDN, dll)

Buat 1 file HTML (CSS+JS di dalamnya) untuk landing page bimbel persiapan sekolah kedinasan (PKN STAN, IPDN, STMKG, STIS, STIN, dll).

Warna & font — pakai persis ini
css
:root {
    --color-primary: #1a3a6b;
    --color-primary-dark: #122a52;
    --color-secondary: #e8a020;
    --color-accent: #e84040;
    --color-light: #f5f7fa;
    --color-white: #ffffff;
    --color-dark: #1c1c2e;
    --color-gray: #6b7280;
    --color-gray-light: #e5e7eb;
    --color-text: #374151;
    --font-heading: 'Plus Jakarta Sans', 'Segoe UI', sans-serif;
    --font-body: 'Inter', 'Segoe UI', sans-serif;
    --radius-sm: 6px;
    --radius-md: 12px;
    --radius-lg: 20px;
    --radius-xl: 32px;
}

Warna hijau 
#10b981 dan biru 
#3b82f6 dipakai HANYA sebagai warna ikon kecil di kartu mengambang hero (bukan warna utama tema) dan pada ikon checklist.

Teks/copy wajib per section (pakai kata-kata ini, jangan diganti)
Hero badge: "Bimbel Kedinasan Terpercaya Sejak 2019"
Hero judul: "Bimbel Kedinasan" (baris 1) + "Terpercaya di Indonesia" (baris 2, warna secondary)
Hero deskripsi: sebutkan "500+ alumni sukses", "Garansi 100%", "belajar fleksibel", "pelayanan tanpa libur"
Section "Tentang Kami": sebutkan badan hukum "PT. Pendidikan Abdi Negara", "500+ alumni", "30+ kota", "38 provinsi", "10+ media", "100+ sekolah mitra", "aplikasi CAT"
Section "Kepercayaan": 8 angka — tahun berdiri (2019), 30+ kota, 10+ media, 1.000+ alumni group, 1 aplikasi CAT, "PT" (badan hukum), 100+ sekolah mitra, 38 provinsi
Program unggulan: 2 kartu detail — PKN STAN (badge "Paling Diminati", header biru) dan IPDN (badge "Terlengkap", header hijau), masing-masing 8 poin fitur dengan checklist
Layanan: grid program — PKN STAN, IPDN, STMKG, STIS, STIN, Kemenhub, Poltekimipas, STIP, STPI, PIP, + 1 kartu "Dan Lainnya"
Tabel wilayah: kolom No/Provinsi/Kota-Wilayah/Status/Info, isi 38 baris (semua provinsi Indonesia), semua status "Tersedia", tiap baris ada tombol "💬 Tanya" ke WA dengan teks pesan pre-filled menyebut nama provinsi
Testimoni: 6 kartu, masing-masing bintang 5, kutipan, avatar inisial 2 huruf, nama, "Alumni – Lolos [nama sekolah] [tahun]"
Struktur & animasi per section (tulis persis timing-nya)

1. Topbar — background --color-primary, teks putih 85% opacity. Kontak kiri (telepon/email/badan hukum+kota), sosmed kanan. Disembunyikan total di layar ≤768px.

2. Navbar — position: sticky; top: 0, background putih, shadow tipis yang membesar (box-shadow dari --shadow-sm ke --shadow-md) saat class .scrolled ditambahkan via JS scroll listener. Logo: kotak ikon inisial + teks nama+tagline. Dropdown menu: opacity 0→1, visibility hidden→visible, transform: translateY(-8px) → translateY(0), transisi .3s ease, muncul on :hover dan :focus-within. Ikon chevron rotate 180° saat hover parent <li>.

3. Hero — background gradient diagonal 3-stop (135deg, primary → navy gelap → primary lagi). Overlay pattern SVG dekoratif berulang opacity 0.03 di seluruh background (pola garis silang kecil). Badge pill warna secondary transparan. Judul dengan 1 frasa warna secondary. Statistik 4 item flex horizontal. Visual kanan: 1 placeholder besar dashed border, dikelilingi 3 kartu mengambang (position: absolute) diposisikan di sudut berbeda (kiri-bawah, kanan-atas, kanan-tengah) — TANPA animasi gerak (statis, cukup shadow besar), tapi tiap kartu punya ikon kotak warna beda (hijau/oranye/biru).

4. Marquee/Ticker — background solid --color-secondary, 1 baris teks berjalan. Animasi wajib: @keyframes marquee { from { transform: translateX(0); } to { transform: translateX(-50%); } }, diterapkan pada .marquee-track dengan animation: marquee 28s linear infinite; dan width: max-content. Konten di-duplikat 2x berturutan dalam track yang sama supaya loop mulus (karena transform berhenti di -50%, bukan -100%).

5. Tentang Kami — 2 kolom: kiri gambar placeholder besar rounded-xl dengan kotak aksen menonjol keluar di pojok kanan-bawah (position: absolute; bottom: -1.5rem; right: -1.5rem) berisi angka "2019" + label "Berdiri Sejak". Kanan: teks + list 6 item keunggulan dengan ikon centang warna secondary + 2 tombol CTA.

6. Mengapa Kami (Keunggulan) — background --color-light. Grid 4 kartu, ikon bulat gradient (primary→primary-dark). Hover: transform: translateY(-4px), shadow membesar, border jadi warna primary — transisi .3s ease di properti all.

7. Kepercayaan — grid 8 kartu kecil, angka besar warna secondary, ikon emoji di atas angka. Hover: border jadi secondary + shadow membesar (tanpa translate).

8. Program Unggulan (2 kartu besar) — kartu STAN header gradient biru (
#1a3a6b→
#0e2446), kartu IPDN header gradient hijau (
#065f46→
#064e3b) — WARNA HEADER INI KHUSUS, tidak pakai token utama. Badge kecil pojok kanan-atas header warna secondary. Body putih dengan 8 list fitur bercentang. Hover kartu: transform: translateY(-4px), shadow membesar.

9. Layanan — background --color-primary solid. Card transparan tipis (rgba(255,255,255,.08)) border putih transparan. Hover: background jadi solid --color-secondary, transform: translateY(-4px), shadow oranye.

10. Tabel Wilayah — card putih shadow, header tabel background --color-primary teks putih. Baris hover: background birunya sangat tipis (rgba(26,58,107,.04)). Badge status hijau pucat "Tersedia".

11. Galeri — background --color-light. Filter button pill (5 tombol: Semua/Offline/Online/Wisuda/Workshop) — wajib JS: klik filter → tampilkan hanya .galeri-item dengan data-category yang cocok (atau semua jika filter="all"), sembunyikan sisanya (display:none), tombol aktif dapat class .active (background primary). Thumbnail pakai gradient lembut + emoji besar. Hover kartu: transform: translateY(-3px), shadow membesar.

12. Testimoni — grid kartu putih, bintang warna secondary, avatar bulat gradient (primary→secondary) berisi inisial.

13. CTA Band — background gradient solid secondary→gold gelap (
#cf8e18), teks putih, 2 tombol.

14. Footer — background --color-dark. Judul kolom underline bawah 2px warna secondary. Link punya prefix "›" warna secondary yang selalu tampil (bukan cuma hover, cek ulang: styling asli content:'›' tanpa opacity toggle — jadi selalu terlihat).

15. WA Float — bentuk pill (ikon+teks "Chat WhatsApp"), background 
#25d366. Animasi wajib pada dot notifikasi: @keyframes pulse-ring { 0% { box-shadow: 0 0 0 0 rgba(37,211,102,.4); } 70% { box-shadow: 0 0 0 10px rgba(37,211,102,0); } 100% { box-shadow: 0 0 0 0 rgba(37,211,102,0); } } diterapkan ke elemen kecil .wa-pulse (lingkaran 12px di pojok kanan-atas tombol) dengan animation: pulse-ring 2s infinite. Di layar ≤480px, teks "Chat WhatsApp" disembunyikan, tombol jadi bulat penuh.

16. Back to Top — tombol bulat primary, position: fixed, default opacity:0; visibility:hidden, berubah jadi opacity:1; visibility:visible via class .show yang ditambahkan JS saat scroll melewati threshold tertentu (mis. 400px). Posisinya di atas tombol WA (bottom: 5.5rem vs WA bottom: 1.75rem).

Interaksi JS wajib
Scroll listener: tambah class .scrolled ke navbar setelah scroll > 10px; tambah class .show ke back-to-top setelah scroll > 400px; klik back-to-top → window.scrollTo({top:0, behavior:'smooth'}).
Hamburger: toggle class .active pada tombol (garis tengah hilang, garis atas-bawah jadi silang X) + toggle class .mobile-menu-open pada body/nav untuk menampilkan menu mobile.
Galeri filter: klik tombol filter → filter item sesuai data-category, seperti dijelaskan di atas.
Dropdown navbar mobile: klik menu berdropdown → expand submenu inline (accordion), bukan hover (karena hover tidak ada di touch device).
Aturan wajib
Semua warna dari variable di atas — termasuk pengecualian warna header program card (biru/hijau) dan ikon kartu hero (hijau/biru/oranye) yang sudah disebutkan spesifik di atas.
Google Fonts: Plus Jakarta Sans + Inter.
Breakpoint: 1024px (footer 2 kolom, hero jadi 1 kolom & visual hilang), 768px (navbar hamburger, trust/layanan grid 2 kolom, galeri 1 kolom), 480px (semua grid 1 kolom, teks tombol WA disembunyikan).
Tidak perlu meta SEO/WordPress boilerplate — HTML bersih siap pakai.
