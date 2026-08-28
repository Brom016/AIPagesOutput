PROMPT: Landing Page In House Training Militer

Buat 1 file HTML (CSS+JS di dalamnya) untuk landing page perusahaan jasa pelatihan karakter berbasis militer (target: SD, SMP, SMA, kampus, perusahaan).

Warna — pakai persis ini sebagai CSS variable
css
:root {
  --primary: #1a5c2a;        /* hijau tua, ganti sesuai brand jika ada info lain */
  --primary-light: #3a9e4a;
  --off-white: #f7f8f6;
  --gray-dark: #374151;
  --gray-mid: #6b7280;
  --white: #ffffff;
  --dark-bg: #14181c;         /* untuk section gelap (Mengapa Pilih Kami) */
  --radius: 12px;
  --font-heading: 'Montserrat', sans-serif;
  --font-body: 'Open Sans', sans-serif;
}

Catatan: jika brand punya warna resmi berbeda, minta saya konfirmasi dulu sebelum coding — jangan menebak.

Struktur halaman (urut dari atas)
Header — logo teks kiri, menu tengah (3 item: Tentang, Portofolio, Karir — masing-masing dropdown saat hover, tandai dengan ikon panah kecil yang berputar 180° saat dropdown terbuka), tombol WA hijau kanan, hamburger di HP.
Hero — background gradient hijau tua. Badge kecil di atas judul ("Terpercaya di 30+ Kota"), judul besar 2 baris, deskripsi singkat, 2 tombol (WA solid putih + outline transparan), 4 angka statistik berjajar di bawah (kota, kepuasan peserta, siswa terlatih, mitra sekolah).
Tentang Kami — 2 kolom sejajar: kiri teks (label kecil + judul + 2 paragraf + grid 4 kotak angka kecil), kanan video YouTube + kotak kutipan testimoni di bawahnya (background off-white, border kiri tebal warna primary, teks italic).
Layanan — judul tengah + subjudul, lalu grid 6 kartu (ikon emoji dalam kotak bulat, judul, deskripsi pendek) untuk tiap jenjang (SD/SMP/SMA/Kampus/Perusahaan/Lainnya).
Mengapa Pilih Kami — section background gelap (--dark-bg), teks putih. Grid 5 kartu, tiap kartu cuma nomor besar (01-05) + judul singkat, tanpa deskripsi panjang.
Kepercayaan — grid 7 item, tiap item: ikon centang bulat kecil + 1 kalimat bukti kredibilitas (tahun berdiri, jumlah kota, liputan media, dst).
Galeri — grid 10 kotak foto placeholder (gradient hijau + ikon kamera di tengah), tombol link di bawah ke halaman galeri online/offline/cabang.
FAQ — 10 pertanyaan, klik tombol pertanyaan untuk buka/tutup jawaban (pakai elemen <button> asli untuk aksesibilitas, ikon plus berubah jadi rotate 45° saat terbuka).
CTA Banner Penutup — background solid primary, judul + deskripsi + 2 tombol (WA + lihat layanan).
Footer — 4 kolom (brand+deskripsi+ikon sosial media, Layanan, Perusahaan, Bergabung/Karir), baris copyright di bawah.
Tombol WA melayang — pojok kanan bawah, ikon WA + label teks kecil di sampingnya (bukan cuma ikon bulat).
Interaksi JS
Dropdown menu navbar: buka saat hover (desktop), klik untuk expand di mobile.
Hamburger toggle menu mobile.
FAQ: klik tombol → toggle aria-expanded + buka/tutup jawaban dengan animasi tinggi halus.
Aturan wajib
Semua ikon pakai SVG inline (bukan emoji) untuk WA, panah dropdown, dan checklist — biar konsisten tajam di semua device.
Semua warna dari variable di atas, jangan bikin hex baru.
Font: Montserrat (judul) + Open Sans (teks biasa) dari Google Fonts.
Responsive: navbar jadi hamburger di HP, semua grid jadi 1 kolom di layar sempit.
Tidak perlu meta SEO / WordPress boilerplate — HTML bersih siap pakai.
