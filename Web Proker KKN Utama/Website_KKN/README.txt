WEBSITE PROFIL & PROGRAM KERJA KKN
==================================

CARA MENJALANKAN
1. Ekstrak file ZIP.
2. Buka folder Website_KKN.
3. Klik dua kali index.html untuk membuka website di browser.
4. Untuk pengalaman pengembangan yang lebih nyaman, buka folder dengan VS Code lalu jalankan menggunakan ekstensi Live Server.

FILE PENTING
- index.html              : struktur halaman website
- assets/css/style.css    : seluruh desain dan responsive layout
- assets/js/data.js       : DATA YANG PALING SERING DIEDIT
- assets/js/main.js       : interaksi, filter, modal, navigasi, galeri

CARA MENGGANTI DATA ANGGOTA
Buka assets/js/data.js, cari bagian members. Ganti:
- name: nama anggota
- major: jurusan
- role: jabatan/peran
- division: divisi
- bio: deskripsi singkat

Sudah disediakan 17 posisi sesuai struktur:
Steering Committee (6): Kordes, Wakordes, Sekretaris 1, Sekretaris 2, Bendahara 1, Bendahara 2.
Divisi Acara (2): Koordinator Acara, Anggota Divisi Acara.
Divisi Humas (2): Koordinator Humas, Anggota Divisi Humas.
Divisi Konsumsi (2): Koordinator Konsumsi, Anggota Divisi Konsumsi.
Divisi PDD (3): Koordinator PDD, 2 Anggota Divisi PDD.
Divisi Logistik (2): Koordinator Logistik, Anggota Divisi Logistik.
Ganti nama, jurusan, jabatan, divisi, dan bio dengan data asli.

CARA MENGGANTI PROGRAM KERJA
Di data.js, cari bagian programs. Edit category, title, description, target, dan status.
Kategori yang digunakan: Pendidikan, Kesehatan, dan Lainnya.
Untuk program tambahan, salin salah satu objek program dan sesuaikan datanya.

CARA MENGGANTI LOKASI PETA
Di data.js, ganti mapQuery dengan nama desa/kecamatan/kabupaten yang benar.
Contoh: "Desa Sukamaju, Kecamatan ..., Kabupaten ..., Jawa Barat".
Pastikan nama lokasi tepat agar peta mengarah ke tempat yang benar.

CARA MENGGANTI NOMOR WHATSAPP
Di data.js, ganti whatsapp dengan nomor aktif format internasional tanpa tanda +.
Contoh Indonesia: 6281234567890.
Ganti whatsappDisplay untuk mengubah format nomor yang ditampilkan di halaman.

CARA MENGATUR PROMOSI PRODUK
- Bagian Produk dapat dibuka dari menu navigasi dan tombol di bagian atas halaman.
- Di data.js, edit daftar products untuk mengubah nama, harga, deskripsi, dan image.
- Isi image dengan alamat relatif seperti "assets/img/foto-produk.jpg"; kosongkan untuk memakai placeholder.
- Klik kartu produk untuk membuka WhatsApp dengan pesan minat pada produk tersebut.
- Nomor WhatsApp pada kartu dan tombol kontak memakai nilai whatsapp di data.js.

CARA MENAMBAHKAN FOTO
1. Simpan foto ke folder assets/images/.
2. Untuk foto anggota, struktur data anggota dapat ditambah properti image, lalu tampilan kartu pada main.js perlu disesuaikan agar memakai file tersebut.
3. Untuk galeri, isi properti image pada setiap objek gallery dengan alamat relatif, misalnya "assets/images/kegiatan-1.jpg". Versi awal ini menampilkan placeholder visual; bagian galeri dapat dikembangkan untuk menampilkan foto asli.
4. Foto desa utama saat ini berupa ilustrasi CSS placeholder yang bisa diganti dengan foto desa.

CATATAN
- Website ini merupakan template awal yang sudah memiliki navigasi mobile, filter program, modal anggota, galeri lightbox, peta Google Maps, tombol WhatsApp, dan tombol kembali ke atas.
- Nama desa, data anggota, tanggal kegiatan, foto, kontak, dan informasi resmi belum diberikan secara lengkap. Karena itu bagian tersebut sengaja memakai placeholder dan wajib diperbarui sebelum dipublikasikan.
- Font Google Fonts dan peta memerlukan koneksi internet.
- Tidak ada backend/database pada versi ini. Formulir kontak belum dibuat sebagai penyimpanan pesan.

FOTO ANGGOTA (DIPERMUDAH)
- Simpan foto anggota di folder assets/images/.
- Pada objek anggota di data.js, isi image dengan contoh: "assets/images/nama-anggota-01.jpg".
- Jika image kosong, kartu menampilkan inisial nama sebagai placeholder.

PROGRAM KERJA YANG SUDAH DISEDIAKAN
1. Pendidikan: meningkatkan minat belajar untuk melanjutkan pendidikan ke jenjang lebih tinggi.
2. Kesehatan: pendampingan/kegiatan Posyandu.
3. Kesehatan: edukasi cuci tangan pakai sabun.
4. Pendidikan: Stop Bullying.
