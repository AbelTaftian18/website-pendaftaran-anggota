# Website Sistem Pendaftaran Anggota Organisasi Mahasiswa

Website sederhana dan interaktif untuk mengelola pendaftaran anggota baru organisasi mahasiswa secara digital, menggantikan proses pendataan manual agar lebih cepat, rapi, dan mudah dipantau oleh panitia.

## Tujuan Proyek
- Memudahkan calon anggota mendaftar secara daring melalui formulir terstruktur.
- Meminimalkan kesalahan input data dengan validasi otomatis sebelum pendaftaran dikirim.
- Membantu panitia melihat rekap data pendaftar sementara langsung di halaman tanpa memuat ulang browser.

## Fitur Utama
- **Halaman Utama Informatif:** Menampilkan profil singkat organisasi, tujuan organisasi, dan informasi kegiatan dengan pola tata letak *Z-Shape*.
- **Desain Liquid Glass Dark Mode:** Tampilan modern bertema gelap dengan efek kaca transparan (*glassmorphism*) dan kontras teks yang nyaman dibaca.
- **Formulir Pendaftaran Lengkap:** Menyediakan kolom wajib untuk Nama Lengkap, NIM, Email, Program Studi, dan Alasan Bergabung.
- **Validasi Input Otomatis:** Memastikan seluruh kolom wajib terisi dan format email valid sebelum data diproses, disertai pesan peringatan *inline*.
- **Interaktivitas JavaScript:** Menampilkan modal popup konfirmasi saat pendaftaran berhasil dan menambahkan data pendaftar baru secara otomatis ke tabel daftar pendaftar sementara.
- **Desain Responsif:** Menyesuaikan tampilan secara otomatis pada layar komputer, tablet, dan smartphone.

## Teknologi yang Digunakan
- **HTML5:** Struktur halaman menggunakan elemen semantik (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<form>`, `<footer>`).
- **CSS3:** Tata letak fleksibel menggunakan Flexbox, CSS Grid, efek `backdrop-filter` (*Liquid Glass*), dan `@media` *queries* untuk responsivitas.
- **JavaScript (Vanilla JS):** Penanganan *event* tombol dan formulir, validasi input, manipulasi DOM untuk modal konfirmasi, serta pembaruan tabel pendaftar sementara.

## Struktur Berkas
```text
├── index.html                        # Halaman utama, CSS, dan logika JavaScript
├── README.md                         # Dokumentasi proyek
└── wireframe-organisasi-mahasiswa.svg # Rancangan wireframe 