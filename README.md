# Inaka Arsitek Cirebon — Website Marketing

Website statis responsif menggunakan HTML5, CSS3, dan Vanilla JavaScript.

## Menjalankan
1. Ekstrak folder proyek.
2. Buka `index.html` di browser, atau jalankan local server:
   - VS Code: gunakan ekstensi Live Server.
   - Python: `python -m http.server 8000`
3. Buka `http://localhost:8000`.

## Fitur
- Responsive navigation dan mobile menu.
- Hero, tentang, layanan, portofolio konsep, proses, dan kontak.
- Form konsultasi memvalidasi input lalu menyiapkan pesan WhatsApp.
- Tombol WhatsApp mengarah ke nomor 628977246523.
- Animasi reveal dengan dukungan `prefers-reduced-motion`.
- Meta description dan Open Graph dasar.

## Sebelum production
- Ganti gambar referensi Unsplash dengan foto proyek asli yang sudah mendapat izin penggunaan.
- Portofolio saat ini adalah gambar inspirasi/konsep, bukan bukti proyek Inaka.
- Verifikasi nama, alamat operasional, cakupan layanan, legalitas, dan informasi kontak.
- Tambahkan domain, analytics, sitemap.xml, robots.txt, serta kebijakan privasi bila form/analytics mulai mengumpulkan data.
- Form saat ini membuka WhatsApp; belum menyimpan prospek ke database atau mengirim email.
- Google Fonts dan gambar eksternal memerlukan koneksi internet.

Tidak diperlukan build step atau dependency npm.
