==================================================
WEBSITE CRUD DATA SISWA
Menggunakan PHP Native + Bootstrap 5
==================================================

📁 Deskripsi Proyek:
Aplikasi web sederhana untuk mengelola data siswa dengan fitur:
- Create (Tambah data siswa)
- Read (Menampilkan daftar siswa)
- Update (Edit data siswa)
- Delete (Hapus data siswa)

🛠️ Teknologi yang Digunakan:
- PHP 8.0+ (tanpa framework PHP)
- MySQL / MariaDB
- Bootstrap 5 (untuk tampilan responsif)
- HTML5 & CSS3

⚙️ Persyaratan Sistem:
- Web server (Apache, Nginx, atau XAMPP/WAMP/MAMP)
- PHP 8.0 atau lebih tinggi
- MySQL 5.7+ atau MariaDB
- Browser modern (Chrome, Firefox, Edge)

🚀 Cara Menjalankan:

1. Salin seluruh folder proyek ke direktori web Anda:
   Contoh: C:\xampp\htdocs\crud-siswa\  (Windows)
           /var/www/html/crud-siswa/     (Linux)

2. Buat database MySQL:
   - Buka phpMyAdmin atau konsol MySQL
   - Jalankan perintah berikut dari file `database.sql`:

     CREATE DATABASE IF NOT EXISTS db_siswa;
     USE db_siswa;
     CREATE TABLE siswa (
         id INT AUTO_INCREMENT PRIMARY KEY,
         nama VARCHAR(100) NOT NULL,
         kelas VARCHAR(20) NOT NULL,
         jurusan VARCHAR(50) NOT NULL,
         alamat TEXT NOT NULL,
         created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
     );

3. Sesuaikan koneksi database di file `config.php` jika perlu:
   - Default: host = 'localhost', user = 'root', password = '', database = 'db_siswa'

4. Jalankan aplikasi via browser:
   http://localhost/crud-siswa/

✅ Fitur:
- Antarmuka responsif berbasis Bootstrap 5
- Validasi input dasar
- Konfirmasi sebelum menghapus
- Proteksi dasar terhadap XSS (menggunakan htmlspecialchars)
- Menggunakan PDO untuk keamanan SQL (mencegah SQL injection)

🛡️ Keamanan:
- Menggunakan PDO dengan prepared statement → aman dari SQL injection
- Escape output dengan htmlspecialchars() → mencegah XSS sederhana
- Tidak menyertakan autentikasi/login (untuk pengembangan lanjut, tambahkan sistem login)

📝 Catatan:
- Proyek ini hanya untuk pembelajaran/penggunaan internal.
- Untuk produksi, tambahkan:
   • Sesi login & autentikasi
   • Validasi input lebih ketat
   • Proteksi CSRF
   • HTTPS
   • Filter input lebih komprehensif

📦 Daftar File:
- index.php         → Daftar siswa
- create.php        → Form tambah siswa
- edit.php          → Form edit siswa
- delete.php        → Proses hapus siswa
- config.php        → Koneksi database
- database.sql      → Skrip pembuatan tabel
- readme.txt        → File ini
- (opsional) assets/css/style.css

📬 Kontak Pengembang:
- Proyek ini bersifat open-source.
- Dibuat untuk keperluan pembelajaran CRUD dasar.

📅 Tanggal Dibuat: 9 Desember 2025
🛠️ Versi: 1.0

Terima kasih telah menggunakan template ini!
==================================================