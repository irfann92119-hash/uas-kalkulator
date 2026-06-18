BLUEPRINT FUNGSIONAL APLIKASI KALKULATOR
1. Desain Antarmuka & Tata Letak (Layout)
Aplikasi ini dirancang dengan gaya Minimalis Modern (Apple-style Calculator) berbasis mode gelap (Dark Mode) yang nyaman di mata. Struktur tampilannya disusun secara vertikal dari atas ke bawah sebagai berikut:

Header Aplikasi: Terletak di bagian paling atas, berisi tombol menu ikon garis tiga (Icons.list) untuk membuka riwayat dan teks judul "Kalkulator".

Layar Monitor (Display Screen): Area luas di bagian atas untuk menampilkan angka. Layar ini dilengkapi fitur geser horizontal (scrollable) otomatis dari kanan ke kiri, sehingga jika angka yang diketik sangat panjang, teks tidak akan terpotong atau keluar dari layar.

Papan Tombol (Keypad Grid): Area bawah yang memuat 20 tombol interaktif berdesain bundar. Tombol ini disusun dalam formasi matriks yang presisi, yaitu 4 kolom x 5 baris, dengan pembatasan lebar maksimal 380 piksel agar tetap proporsional di berbagai ukuran layar ponsel.

2. Peta Fungsi Tombol (Keypad Mapping)
Papan tombol pada aplikasi ini dikelompokkan menjadi tiga kategori utama dengan peran yang spesifik untuk mendukung kenyamanan pengguna:

Tombol Input Angka dan Desimal (0 sampai 9 dan ,)
Tombol-tombol ini berfungsi untuk menyusun nilai numerik yang akan dihitung. Mengikuti standar penulisan di Indonesia, aplikasi ini menggunakan karakter koma (,) sebagai pemisah nilai desimal, bukan karakter titik.

Tombol Operator Matematika ((), %, ÷, ×, −, +, =, +/-)
Kumpulan tombol aksi untuk menjalankan perhitungan.

Operator standar meliputi tambah (+), kurang (−), kali (×), dan bagi (÷).

Tombol +/- berfungsi mengubah status angka menjadi negatif secara cepat dengan membungkusnya dalam tanda kurung, contohnya (-.

Tombol % langsung memproses angka terakhir di dalam ekspresi dan membaginya dengan 100 agar berubah menjadi desimal.

Tombol () mengatur pembukaan dan penutupan tanda kurung secara otomatis berdasarkan posisi karakter.

Tombol = menjadi pemicu akhir untuk mengeksekusi seluruh rangkaian rumus yang tertera di layar.

Tombol Aksi Dinamis (C / Backspace)
Tombol ini terletak di pojok kiri atas papan ketik dan memiliki sifat adaptif. Saat layar monitor masih menampilkan angka 0, tombol ini akan memunculkan huruf 'C' (Clear) yang berguna untuk mengosongkan layar. Namun, begitu pengguna mulai mengetikkan angka, tombol ini otomatis berubah fungsi menjadi Ikon Hapus (Backspace) untuk memotong atau menghapus satu per satu karakter terakhir dari belakang.

3. Logika Pintar Fitur (Smart Features Logic)
Aplikasi ini dilengkapi dengan kecerdasan buatan sederhana pada sistem inputnya untuk meminimalisir kesalahan ketik (human error) oleh pengguna:

Pencegah Operator Ganda: Jika pengguna tidak sengaja menekan dua operator berurutan (misalnya menekan + lalu langsung menekan −), aplikasi otomatis menghapus operator pertama dan menggantinya dengan operator terbaru. Rangkaian karakter rusak seperti +- tidak akan terjadi di layar.

Kurung Otomatis (Smart Parentheses): Tombol () dapat mendeteksi kapan harus memunculkan kurung buka ( atau kurung tutup ). Hebatnya, jika pengguna mengetik angka 5 lalu menekan (), aplikasi tahu bahwa pengguna ingin mengalikan angka tersebut, sehingga input otomatis diubah menjadi 5×(.

Pembersih Desimal Bulat: Sistem akan memeriksa hasil akhir setiap kalkulasi. Jika hasil perhitungan berupa desimal bulat (misalnya 12,0), aplikasi otomatis merapikan tampilannya menjadi angka bulat biasa, yaitu 12.

4. Fitur Riwayat Perhitungan (History Sheet)
Aplikasi menyediakan ruang penyimpanan sementara untuk melihat kembali hitungan yang sudah dilakukan melalui komponen bernama History Bottom Sheet:

Penyimpanan Otomatis: Setiap kali pengguna menekan tombol =, seluruh rangkaian rumus beserta hasil akhirnya akan langsung dijepret dan disimpan ke dalam daftar riwayat.

Urutan Kronologis: Riwayat kalkulasi disusun berdasarkan waktu pengerjaan. Hasil perhitungan yang paling baru akan selalu diletakkan di posisi paling atas di bawah sub-judul "Hari Ini".

Manajemen Riwayat: Pada lembar ini, disediakan dua tombol kontrol. Tombol "Selesai" di pojok kanan atas untuk menutup kembali lembar riwayat, dan tombol "Bersihkan" di pojok kanan bawah untuk menghapus seluruh daftar riwayat secara permanen dari memori aplikasi.

5. Sistem Penanganan Eror (Error Handling)
Untuk menjamin aplikasi tetap berjalan stabil, sistem dilengkapi dengan detektor kesalahan rumus. Jika pengguna memasukkan kombinasi rumus yang tidak logis atau tidak selesai (seperti lupa menutup tanda kurung atau mengetik 5 + ÷ 2), mesin kalkulator tidak akan membuat aplikasi crash (keluar sendiri). Sistem akan menangkap eror tersebut secara aman dan mengganti teks di layar monitor dengan tulisan "Error".