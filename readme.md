Struktur Halaman

<head>

Menentukan meta data (bahasa, charset, viewport).
Memuat stylesheet css pweb.css, font Google Poppins, dan ikon Font Awesome.

<nav> – Navigasi

Brand “Porto Kiky” dan menu tautan ke tiap bagian (Home, Skills, Projects, Stats, Contact, Message).
Hamburger menu untuk tampilan mobile.

<section id="home"> – Hero Section

Sambutan “Kenalan yukk” dan deskripsi singkat tentang Kiky.
Foto profil img3.jpg dengan elemen dekorasi bintang.

<section id="skills"> – Skills

Filter tombol (All, Frontend, Backend, Tools).
Grid kartu keahlian: HTML5, Python, Git, GitHub.

<section id="brands"> – Brand Slider

Menampilkan ikon berbagai brand (Google, Facebook, YouTube, GitHub, dll.) dalam track bergulir.

<section id="projects"> – Featured Projects

Tiga kartu proyek:
Algoritma & Pemrograman 1 – aplikasi terminal berbasis Python.
Algoritma & Pemrograman 2 – aplikasi Python lebih kompleks dengan struktur data dinamis.
Sistem Basis Data – aplikasi CRUD berbasis database relasional (MySQL).

<section id="stats"> – Statistics

Menampilkan angka animasi: jumlah proyek, “Happy Tummy”, cangkir kopi, dan tahun pengalaman.

<section id="contact"> – Contact

Filter kategori (All/Personal/Business/Social)
Kartu info kontak: email, telepon, lokasi, LinkedIn, GitHub, Instagram.

<section id="message"> – Message Form

Formulir kirim pesan dengan input nama, email, subjek, dan teks pesan.

<footer>

Catatan hak cipta: “Made with love, by Kiky.”

<script src="ini js nya pweb.js">
Memuat file JavaScript eksternal untuk interaktivitas (misalnya animasi angka, filter, hamburger menu).


Bagian Penting

Reset & Global
* { margin:0; padding:0; box-sizing:border-box; }
Menghapus default margin/padding dan memastikan perhitungan lebar elemen konsisten.
body men-set font Poppins, background hitam, teks putih.

Navbar (Navigasi)

Posisi fixed di atas, background semi-transparan dengan efek blur.
Efek hover: garis bawah muncul (::after) dan warna teks berubah.
Hero Section
Layout grid: teks di kiri, foto profil di kanan.
Animasi masuk (slide dari kiri/kanan) pada teks dan gambar.
Tombol CTA dengan efek hover (perubahan warna dan elevasi).
Profile Image & Stars
Kotak foto profil dengan efek hover (border & shadow).
Bintang merah mengorbit di sekitar foto menggunakan @keyframes orbit.

Stats / Skills / Contact / Projects
Grid layout untuk menampilkan statistik, kartu skill, kontak, dan proyek.
Kartu (skill-card, contact-card, project-card) memiliki efek animasi muncul dan hover.
Brand Slider

Track horizontal berjalan otomatis (@keyframes scroll).
Logo brand berubah warna saat hover sesuai brand (Google, Facebook, Spotify, dll.).
Formulir Contact/Message

Input dan textarea dengan background gelap dan border transisi saat fokus.

Tombol kirim (submit-btn) dengan hover animasi.

Animasi Global
slideInLeft, slideInRight untuk elemen yang muncul saat scroll.
Efek translasi dan fade-in pada kartu atau teks.
Responsive Design (Media Queries)

≤768px: Menu navigasi jadi hamburger, grid jadi satu kolom, gambar profil diperkecil.
≤480px: Font judul lebih kecil, section lebih ringkas.