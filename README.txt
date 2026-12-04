PORTOFOLIO DAFA — PETUNJUK MENJALANKAN

STRUKTUR FOLDER
portofolio_dafa/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.txt

CARA MENJALANKAN
1. Ekstrak file ZIP.
2. Buka folder portofolio_dafa di Visual Studio Code.
3. Buka index.html langsung di browser, atau gunakan ekstensi Live Server.
4. Jika menggunakan XAMPP:
   - Salin folder portofolio_dafa ke C:/xampp/htdocs/
   - Jalankan Apache dari XAMPP Control Panel.
   - Buka http://localhost/portofolio_dafa/

BAGIAN YANG PERLU KAMU GANTI
1. Nama, deskripsi, pendidikan, dan lokasi: edit index.html.
2. Email dafa@example.com:
   - Ganti pada link email di index.html.
   - Ganti recipientEmail pada js/script.js.
3. Link sosial media: ganti URL GitHub, LinkedIn, dan Instagram di index.html.
4. Project showcase: ganti judul, deskripsi, teknologi, dan ilustrasi proyek dengan proyek asli milikmu.
5. Warna tema: edit variabel --purple, --cyan, dan --bg di bagian :root pada css/style.css.

CATATAN FORM KONTAK
Form saat ini melakukan validasi di browser lalu membuka aplikasi email (mailto).
Form belum menyimpan pesan ke database atau mengirim otomatis ke server.
Untuk pengiriman otomatis, diperlukan backend (misalnya PHP) atau layanan form.

KONEKSI INTERNET
Google Fonts dan ikon Lucide dimuat dari CDN. Jika offline, website tetap tampil,
tetapi font dan ikon eksternal dapat menggunakan fallback atau tidak muncul.
