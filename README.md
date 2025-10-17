# Praktikum4_PBW-B_17-Oktober-2025

Bagian 2: Langkah-Langkah Praktikum
Mari kita instal dan konfigurasikan Breeze ke dalam proyek "LaraPress".
1. Buka Terminal: Masuk ke direktori proyek LaraPress Anda. <img width="663" height="272" alt="Cuplikan layar 2025-10-17 140949" src="https://github.com/user-attachments/assets/282f745a-c1c6-4431-9e47-13b650a62e6c" />
2.Instalasi Breeze via Composer: Perintah ini akan mengunduh paket Breeze dan
dependensinya. <img width="930" height="492" alt="Cuplikan layar 2025-10-17 150822" src="https://github.com/user-attachments/assets/5f4be434-ced2-4ebd-9d7a-22922cbd0a7c" />

4. Jalankan Perintah Instalasi Breeze: Perintah ini akan mempublikasikan semua file
yang dibutuhkan (Controllers, Views, Routes) ke dalam aplikasi Anda. <img width="1397" height="615" alt="Cuplikan layar 2025-10-17 150808" src="https://github.com/user-attachments/assets/42b49992-9771-40d7-bb9d-b47a74d4c5ae" />
5. Instalasi Dependensi Frontend: Breeze menggunakan Tailwind CSS. Perintah ini akan
menginstal dependensi JavaScript dari file package.json.
6. Kompilasi Aset: Perintah ini akan meng-compile file CSS dan JS agar bisa digunakan
oleh browser. <img width="738" height="517" alt="Cuplikan layar 2025-10-17 150736" src="https://github.com/user-attachments/assets/1da96ae8-2f11-41af-be71-59da3a53a507" />
7. Jalankan Migrasi: Breeze perlu menambahkan kolom remember_token ke tabel users
dan membuat tabel password_reset_tokens.
php artisan migrate <img width="1357" height="329" alt="image" src="https://github.com/user-attachments/assets/8101eb41-f69d-4ef0-a498-c4c5ecd05539" />
8. Uji Coba: Jalankan server Anda (php artisan serve). Buka aplikasi di browser. Anda
sekarang akan melihat link "Log in" dan "Register" di pojok kanan atas. Coba buat
akun baru dan login!
Bagian 3: Membedah Hasil Instalasi (15 Menit)
Ajak mahasiswa untuk tidak hanya menggunakan, tetapi juga memahami apa yang baru saja
ditambahkan.
1. Lihat Rute Baru: Buka routes/web.php. Perhatikan ada baris baru require
__DIR__.'/auth.php';. Buka file routes/auth.php untuk melihat semua rute yang
didedikasikan untuk autentikasi.
2. Lihat Controller Baru: Buka direktori app/Http/Controllers/Auth/. Di sini Anda akan
menemukan file-file seperti AuthenticatedSessionController.php yang mengatur logika
login. Ajak mahasiswa untuk membacanya.
3. Lihat View Baru: Buka direktori resources/views/auth/. Di sinilah semua tampilan form
(login, register, dll) berada.
Bagian 4: Mengamankan Rute CRUD
Sekarang kita akan menggunakan sistem autentikasi ini untuk melindungi fitur-fitur yang sudah
kita buat.
1. Buka file routes/web.php.
2. Cari semua rute yang berhubungan dengan manajemen postingan (membuat,
menyimpan, mengedit, memperbarui, menghapus).
8. Bungkus semua rute tersebut di dalam sebuah route group dengan middleware('auth').
Contoh (Sebelum):
Route::get('/posts/create', [PostController::class, 'create']);
Route::post('/posts', [PostController::class, 'store']);
// ... rute lainnya
9. Contoh (Sesudah):
<img width="893" height="575" alt="image" src="https://github.com/user-attachments/assets/e7fee491-77f2-4c53-924c-5b50faa20094" />
<img width="1908" height="844" alt="image" src="https://github.com/user-attachments/assets/a270f4ca-b273-4552-879f-a5b2216bea52" />
3. Uji Coba:
○ Logout dari aplikasi Anda.
○ Sekarang, coba akses URL untuk membuat postingan baru:
http://127.0.0.1:8000/posts/create.
○ Apa yang terjadi? Laravel akan secara otomatis mengarahkan Anda ke halaman
login!

