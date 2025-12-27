# Sistem Inventaris Peminjaman Perpustakaan

Aplikasi web berbasis PHP dan MySQL untuk mengelola inventaris dan peminjaman buku perpustakaan dengan fitur lengkap dan keamanan tinggi.

## Fitur Utama

### 🔐 Keamanan
- Autentikasi dan otorisasi dengan role-based access control
- CSRF protection dengan token
- SQL injection prevention menggunakan prepared statements
- XSS prevention dengan output escaping
- Session management dengan regenerasi ID
- Password hashing dengan bcrypt
- HTTPS-ready dengan security headers

### 📚 Manajemen Inventaris
- CRUD lengkap untuk buku, kategori, dan supplier
- Barcode system untuk identifikasi buku
- Tracking kondisi buku (baru, baik, rusak)
- Manajemen stok dan ketersediaan
- Lokasi penyimpanan buku

### 📖 Peminjaman & Pengembalian
- Sistem peminjaman dengan kode unik
- Tracking jatuh tempo dan keterlambatan
- Perhitungan denda otomatis
- Pencatatan kondisi buku saat pengembalian
- Notifikasi jatuh tempo

### 👥 Manajemen User
- Role-based access control (Admin, Librarian, User)
- Manajemen user lengkap
- Activity logging
- Session tracking

### 📊 Laporan & Statistik
- Dashboard dengan grafik interaktif
- Laporan peminjaman dan pengembalian
- Statistik penggunaan buku
- Log aktivitas lengkap
- Export data

### 🎨 User Interface
- Responsive design dengan Tailwind CSS
- Interactive charts dengan Plotly.js
- Loading states dan animations
- Form validation client-side dan server-side
- Search dan pagination

## Struktur Direktori

Berikut adalah struktur folder dan file utama dalam aplikasi ini:

- `categories.php`: Manajemen kategori buku
- `config/`: Konfigurasi aplikasi dan database
    - `config.php`: Konstanta dan konfigurasi global
    - `database.php`: Class koneksi database PDO
- `deploy.php`: Script deployment (jika ada)
- `includes/`: Komponen dan fungsi helper
    - `auth.php`: Class autentikasi user
    - `footer.php`: Komponen footer template
    - `functions.php`: Fungsi global helper
    - `header.php`: Komponen header dan navigasi
- `index.php`: Dashboard utama (Admin & User view)
- `items.php`: Manajemen data buku (Create, Read, Update, Delete)
- `loans.php`: Manajemen peminjaman buku
- `login.php`: Halaman login user
- `logout.php`: Script reset session logout
- `register.php`: Halaman registrasi user baru
- `reports.php`: Halaman laporan dan statistik (Admin)
- `returns.php`: Proses pengembalian dan denda
- `sql/`: Skema database
    - `scheme.sql`: File SQL untuk setup tabel awal
- `suppliers.php`: Manajemen data supplier (Admin)
- `users.php`: Manajemen data user dan role (Admin)

## Referensi API & Fungsi Internal

Aplikasi ini menggunakan beberapa fungsi internal yang dapat digunakan kembali:

### Helper Functions (`includes/functions.php`)

- **`redirect($url)`**: Mengarahkan pengguna ke halaman lain.
- **`is_valid_email($email)`**: Memvalidasi format email.
- **`generate_csrf_token()`**: Membuat token CSRF baru.
- **`validate_csrf_token($token)`**: Memvalidasi token CSRF.
- **`sanitize_input($data)`**: Membersihkan input dari karakter berbahaya (XSS).
- **`format_rupiah($amount)`**: Memformat angka menjadi format mata uang Rupiah (contoh: `Rp 50.000`).
- **`format_date($date)`**: Memformat tanggal MySQL ke format Indonesia (dd/mm/yyyy).
- **`calculate_late_days($due_date, $return_date)`**: Menghitung jumlah hari keterlambatan.

### Barcode System

Sistem barcode pada aplikasi ini dirancang untuk memudahkan identifikasi dan proses peminjaman/pengembalian buku.

#### Cara Kerja
1.  **Format Barcode**: Barcode dihasilkan secara otomatis dengan format `BK` diikuti 6 digit angka acak (contoh: `BK123456`).
2.  **Generasi**: Saat buku baru ditambahkan, sistem memanggil fungsi `generate_barcode()` untuk membuat kode unik.
3.  **Visualisasi**: Barcode ditampilkan menggunakan library atau API eksternal (seperti QuickChart) agar dapat dicetak dan ditempel pada fisik buku.

#### Scanning Barcode
Scanner barcode pada dasarnya bekerja sebagai keyboard input.

1.  **Fokus Input**: Saat berada di halaman peminjaman atau pencarian, pastikan kursor aktif pada kolom input (misalnya "Kode Buku" atau "Pencarian").
2.  **Scan**: Arahkan scanner ke label barcode pada buku.
3.  **Proses**: Scanner akan :
    - Membaca pola garis barcode.
    - Menerjemahkannya menjadi teks string (contoh: `BK123456`).
    - "Mengetikkan" teks tersebut ke kolom input secara instan.
    - (Opsi Scanner) Kebanyakan scanner diakhiri dengan karakter `Enter`, yang akan otomatis men-submit form pencarian.

**Tips**: Untuk pengalaman terbaik, gunakan scanner yang dikonfigurasi untuk menambahkan suffix `Enter` setelah scanning.

## Teknologi yang Digunakan

- **Backend**: PHP 8.1+
- **Database**: MySQL 8.0+
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **CSS Framework**: Tailwind CSS
- **Charts**: Plotly.js
- **Icons**: Font Awesome
- **Server**: Apache/Nginx
- **API**: 
  - **DiceBear**: Generate avatar pengguna otomatis
  - **QuickChart**: Generate QR Code untuk barcode buku

## Keamanan

### Implementasi Keamanan

1. **SQL Injection Prevention**:
   - Menggunakan PDO prepared statements
   - Parameter binding untuk semua query
   - Input sanitization

2. **XSS Prevention**:
   - Output escaping dengan `htmlspecialchars()`
   - CSRF tokens untuk semua form
   - Content Security Policy headers

3. **CSRF Protection**:
   - Token generation untuk setiap form
   - Token validation di server-side
   - Double submit cookie pattern

4. **Session Security**:
   - Session regeneration setelah login
   - Secure session configuration
   - Session timeout handling

5. **Password Security**:
   - Password hashing dengan bcrypt
   - Minimum password requirements
   - Secure password reset flow