# 🕌 Sistem Informasi Manajemen (SIM) Masjid Jami Roudhotul Jannah

\<p align="center">   \<img src="[https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge\&logo=laravel\&logoColor=white)" alt="Laravel" />   \<img src="[https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge\&logo=mysql\&logoColor=white)" alt="MySQL" />   \<img src="[https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge\&logo=bootstrap\&logoColor=white)" alt="Bootstrap" /> \</p>

> **Sistem Informasi Manajemen (SIM) Masjid** adalah aplikasi berbasis web yang dirancang untuk mengunggah, mengelola, serta mempublikasikan kegiatan administrasi, laporan keuangan, dan inventarisasi masjid secara transparan dan terstruktur.

---

## 🌐 Live Demo

Pengunjung dapat mencoba aplikasi secara langsung tanpa perlu melakukan instalasi atau clone repositori.

[**Buka Website SIM Masjid**](https://masjidjannah.free.nf)

### 🔐 Akun Demo untuk Login

Tersedia tiga akun demo dengan hak akses yang berbeda:

| Role      | Email                 | Password       |
| --------- | --------------------- | -------------- |
| Bendahara | `bendahara@gmail.com` | `bendahara123` |
| Ketua     | `ketua@gmail.com`     | `ketua123`     |
| Ubudiyah  | `ubudiyah@gmail.com`  | `ubudiyah123`  |

**Cara mencoba:**

1. Buka [Website SIM Masjid](https://masjidjannah.free.nf).
2. Masuk ke halaman login.
3. Gunakan salah satu akun demo di atas.
4. Jelajahi fitur sesuai hak akses masing-masing role.

> **Catatan:** Akun tersebut merupakan akun dummy khusus untuk demonstrasi dan portofolio.

---

## 📄 Dokumentasi Teknis & Skripsi

Dokumentasi lengkap mengenai analisis kebutuhan sistem, perancangan arsitektur, diagram UML, skema *database*, hingga pengujian fungsi (*Black-Box Testing* & *User Acceptance Testing*) dapat diakses secara publik pada tautan berikut:

📄 [**Baca Laporan Skripsi & Dokumentasi Sistem (Google Drive)**](https://drive.google.com/file/d/1ypNppBVCE-k6tdxB2sdf-O422wHSguKu/view?usp=sharing)

---

## 📌 Fitur Utama

- **Manajemen Keuangan & Kas:** Pencatatan pemasukan dan pengeluaran kas masjid secara akurat.
- **Manajemen Inventaris:** Pendataan aset dan barang milik masjid beserta status kelayakannya.
- **Pengelolaan Kegiatan:** Jadwal penceramah, agenda pengajian, dan kegiatan operasional harian.
- **Laporan Transparan:** Generasi laporan ringkasan yang siap diakses oleh pengurus maupun jamaah.

---

## 🛠️ Stack Teknologi & Alat

- **Backend:** PHP / Laravel Framework
- **Frontend:** Blade Templating, Tailwind CSS / Bootstrap
- **Database:** MySQL
- **Metodologi Pengembangan:** Extreme Programming (XP)
- **Pengujian Sistem:** Black-Box Functional Testing & User Acceptance Testing (UAT)

---

## 👨‍💻 Peran & Kontribusi

Dalam pengembangan proyek ini, saya berperan sebagai **Full-Stack Web Developer** yang bertanggung jawab atas:

1. Perancangan struktur basis data relasional (*Entity Relationship Diagram*).
2. Pembangunan *core logic* backend berbasis framework Laravel.
3. Integrasi antarmuka pengguna (UI) agar responsif di berbagai perangkat.
4. Pelaksanaan pengujian fungsi dan analisis kepuasan pengguna (*UAT*).

---

## 🚀 Cara Menjalankan Proyek Secara Lokal

### 1. Persyaratan Sistem

Pastikan perangkat sudah memiliki:

- PHP >= 8.2
- Composer
- MySQL
- Node.js dan NPM
- Git

Untuk Windows, dapat menggunakan XAMPP atau Laragon sebagai lingkungan pengembangan lokal.

### 2. Clone Repositori

```bash
git clone https://github.com/Sam0042/sim-masjid-dummy.git
cd sim-masjid-dummy
```

### 3. Instal Dependensi Backend

```bash
composer install
```

### 4. Konfigurasi Environment

Salin file `.env.example` menjadi `.env`.

Untuk Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Kemudian sesuaikan konfigurasi database pada file `.env`:

```env
APP_NAME="SIM Masjid"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sim_masjid
DB_USERNAME=root
DB_PASSWORD=
```

Sesuaikan `DB_USERNAME` dan `DB_PASSWORD` dengan konfigurasi MySQL lokal.

### 5. Buat Database

Buka phpMyAdmin, kemudian buat database baru dengan nama:

```text
sim_masjid
```

Pastikan nama database sesuai dengan konfigurasi pada file `.env`.

### 6. Generate Application Key

```bash
php artisan key:generate
```

### 7. Migrasi dan Isi Database

Jalankan perintah berikut untuk membuat tabel sekaligus mengisi data awal:

```bash
php artisan migrate --seed
```

### 8. Instal dan Build Frontend

```bash
npm install
npm run build
```

### 9. Jalankan Aplikasi

```bash
php artisan serve
```

Buka aplikasi melalui browser:

```text
http://127.0.0.1:8000
```

---

## ⚠️ Catatan

- Repositori ini merupakan salinan dummy untuk keperluan portofolio.
- Jangan gunakan kredensial akun demo untuk keperluan produksi.
- Pastikan konfigurasi database pada `.env` sudah sesuai sebelum menjalankan migrasi.
- File `.env` tidak disertakan dalam repositori. Buat file tersebut berdasarkan `.env.example`.
