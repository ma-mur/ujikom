# <h1 align="center">Aplikasi Pendaftaran Pelaksanaan Uji Kompetensi</h1>

<p align="center"><img src="public/images/index.png" width="50%"></p>

<p><b>Aplikasi Pendaftaran Pelaksanaan Uji Kompetensi</b> adalah Aplikasi berbasis web yang digunakan untuk mempermudah bagi orang-orang yang ingin mendaftar untuk melakukan ujian kompetensi yang diselenggarakan pihak kampus. Para pendaftar bisa melihat informasi ujian kompetensi yang diselenggarakan.</p>
    
## Kebutuhan

- PHP Version >= 8.2
- [Laravel](https://laravel.com/) 12
- [Composer](https://getcomposer.org/download/)
- Apache (Web Server)
- MySQL (Database)
- Node.js dan npm (opsional, hanya diperlukan saat mengubah atau membangun aset pada direktori <code>resources</code>)

## Installasi

- [Unduh project](https://github.com/ma-mur/ujikom/archive/main.zip), ekstrak, atau clone repository ini.
- Buka terminal dan arahkan ke direktori project.
- Jalankan <code>composer install</code> untuk memasang dependency PHP.
- Salin <code>.env.example</code> menjadi <code>.env</code>, lalu jalankan <code>php artisan key:generate</code>.
- Konfigurasikan koneksi MySQL pada file <code>.env</code>.
- Siapkan database. Untuk instalasi bersih, buat database kosong terlebih dahulu lalu jalankan <code>php artisan migrate</code>. Migrasi pertama juga membuat akun admin bawaan. Sebagai alternatif, import file <code>app_ujikom.sql</code> yang tersedia pada project.
- Jalankan perintah <code>php artisan storage:link</code> untuk membuat symbolic link agar file dapat diakses oleh public. Jika Anda lupa menjalankan perintah ini
  maka <b>foto</b> dan <b>ktp</b> peserta menjadi tidak bisa ditampilkan.
- Jalankan project dengan perintah <code>php artisan serve</code>.
- Buka http://127.0.0.1:8000 atau http://localhost:8000 pada browser.
- Untuk masuk ke panel Admin, gunakan email <code>admin@ujikom.com</code> dan password <code>admin</code> pada halaman masuk.
