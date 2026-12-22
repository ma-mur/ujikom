# <h1 align="center">Aplikasi Pendaftaran Pelaksanaan Uji Kompetensi</h1>

<p align="center"><img src="public/images/index.png" width="50%"></p>

<p><b>Aplikasi Pendaftaran Pelaksanaan Uji Kompetensi</b> adalah Aplikasi berbasis web yang digunakan untuk mempermudah bagi orang-orang yang ingin mendaftar untuk melakukan ujian kompetensi yang diselenggarakan pihak kampus. Para pendaftar bisa melihat informasi ujian kompetensi yang diselenggarakan.</p>
    
## Kebutuhan

- PHP Version >= 8.4
- [Composer](https://getcomposer.org/download/)
- Apache (Web Server)
- Mysql (Database)

## Installasi

- [unduh project](https://github.com/ma-mur/ujikom/archive/main.zip) kemudian extract atau bisa dengan mengclone ke laptop Anda.
- buka terminal dan arahkan ke directory project tersebut.
- jalan kan perintah <code>composer install</code> pada terminal
- untuk mempersiapkan database terdapat 2 cara, pertama dengan mengimportkan file <code>.sql (app_ujikom.sql)</code> yang terdapat pada project dan yang kedua dengan menggunakan perintah <code>php artisan migrate</code> pada terminal.
- copy file <code>.env.example</code> dan ubah menjadi <code>.env</code>
- setelah selesai jalankan perintah <code>php artisan key:generate</code>
- ubah file <code>.env</code> untuk mengkonfigurasikan database.
- jalankan perintah <code>php artisan storage:link</code> untuk membuat symbolic link agar file dapat diakses oleh public. Jika Anda lupa menjalankan perintah ini
  maka <b>foto</b> dan <b>ktp</b> peserta menjadi tidak bisa ditampilkan.
- untuk menjalankan project gunakan perintah <code>php artisan serve</code> pada terminal.
- kemudian akses http://127.0.0.1:8000 atau http://localhost:8000 pada browser Anda.
- untuk masuk ke panel Admin, gunakan hak akses <code>admin@ujikom.com</code> dan password <code>admin</code> pada halaman masuk.
