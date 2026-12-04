[readme_laporusu.md](https://github.com/user-attachments/files/35853068/readme_laporusu.md)
# LaporUSU

**LaporUSU** adalah antarmuka web (*frontend*) untuk sistem layanan pengaduan dan pelaporan fasilitas atau permasalahan di lingkungan Universitas Sumatera Utara (USU). Aplikasi ini dirancang untuk memudahkan civitas akademika dalam menyampaikan laporan, memantau status penanganan, serta membantu pihak pengelola (admin) dalam menindaklanjuti setiap aduan.

## Fitur Utama

Aplikasi ini terbagi menjadi tiga peran utama dengan halaman khusus masing-masing:

### 1. Halaman Publik (Pengunjung)
* **Beranda (`index.html`)**: Halaman utama yang memperkenalkan layanan LaporUSU.
* **Pantau Laporan (`pantau.html`)**: Melihat daftar dan status laporan publik secara terbuka.
* **Detail Laporan (`detail.html`)**: Menampilkan informasi rinci mengenai suatu laporan.
* **Autentikasi (`login.html`, `daftar.html`, `daftar-berhasil.html`)**: Halaman masuk, pendaftaran akun baru, dan konfirmasi pendaftaran berhasil.

### 2. Halaman Pengguna (Pelapor)
* **Beranda Pengguna (`user-beranda.html`)**: Dasbor utama setelah pengguna masuk ke sistem.
* **Buat Laporan (`user-buat-laporan.html`)**: Formulir untuk mengirimkan pengaduan baru beserta bukti pendukung.
* **Pantau Laporan Saya (`user-pantau.html`)**: Memantau progres penanganan dari laporan yang telah dibuat.
* **Detail Laporan Pengguna (`user-detail.html`)**: Melihat rincian dan tindak lanjut dari laporan tertentu.

### 3. Halaman Administrator
* **Kelola Laporan (`admin-kelola.html`)**: Dasbor admin untuk melihat, memfilter, dan mengelola seluruh laporan yang masuk.
* **Detail & Tindak Lanjut Admin (`admin-detail.html`)**: Halaman bagi admin untuk memeriksa detail laporan serta memperbarui status penanganannya.

## Struktur Direktori

```text
laporusu/
├── assets/
│   ├── foto-lampu-jalan.jpg
│   └── hero-usu.jpg
├── css/
│   └── style.css
├── admin-detail.html
├── admin-kelola.html
├── daftar-berhasil.html
├── daftar.html
├── detail.html
├── index.html
├── login.html
├── pantau.html
├── user-beranda.html
├── user-buat-laporan.html
├── user-detail.html
└── user-pantau.html
```

## Teknologi yang Digunakan

* **HTML5** — Struktur halaman web.
* **CSS3** — Pengaturan tata letak dan tampilan antarmuka (`css/style.css`).

## Cara Menjalankan Proyek

Karena proyek ini merupakan aplikasi web statis (*frontend*), Anda dapat langsung menjalankannya tanpa perlu instalasi server khusus:

1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/9lenrg/laporusu.git
   ```
2. **Masuk ke direktori proyek:**
   ```bash
   cd laporusu
   ```
3. **Buka di browser:**
   Klik dua kali pada file `index.html` atau buka menggunakan ekstensi **Live Server** di Visual Studio Code untuk pengalaman pengembangan yang lebih baik.

## Kontribusi

Kontribusi sangat terbuka untuk pengembangan lebih lanjut (seperti integrasi *backend*, penambahan fitur JavaScript interaktif, atau penyempurnaan responsivitas). Silakan lakukan *fork* repositori ini dan ajukan *Pull Request*.
