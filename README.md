# Lapar.in

Aplikasi web review warung kantin kampus. Mahasiswa dapat melihat daftar warung, menu, dan rating. Pemilik warung dan admin dapat mengelola data warung sesuai hak akses masing-masing.


## Fitur

- Daftar warung dengan pencarian, filter kategori, dan pagination.
- Detail warung berdasarkan ID, lengkap dengan menu dan rating.
- Tambah, ubah, dan hapus data warung sesuai role pengguna.
- Pengelolaan menu warung (tambah, ubah, dan hapus).
- Pemesanan menu oleh Customer.
- Registrasi, login, logout, dan informasi pengguna yang sedang login.
- Pembatasan akses berdasarkan role: Admin, Owner, dan Customer.
- Penanganan respons 401 Unauthorized dan 403 Forbidden.
- Pencatatan aktivitas LOGIN dan LOGOUT melalui Audit Logs.
- Pencatatan aktivitas pengelolaan Menu dan Order.
- Audit aktivitas penambahan, perubahan, dan penghapusan STALLS (fitur bonus).
- Halaman Audit Logs dengan filter, pagination, dan modal detail.
- Filter audit berdasarkan User ID, Target ID, Action, Target Table, dan rentang tanggal.
- Pembatasan akses endpoint Audit Logs khusus Admin.
- Perlindungan data audit menggunakan mekanisme append-only.
- Tampilan loading, empty, dan error state.

## Teknologi

| Bagian | Teknologi |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, React Router 7, Axios, Lucide React |
| Backend | Node.js, Express 5, TypeScript, Drizzle ORM, JWT (jsonwebtoken), bcryptjs, Zod |
| Database | Microsoft SQL Server |
| Dokumentasi API | Swagger (swagger-autogen dan swagger-ui-express) |

## Struktur Folder

```text
tugas5-rsi/
├── backend/        API (routes, controllers, services, repositories) dan skrip database (db/)
├── frontend/       Antarmuka pengguna (React)
├── .gitignore
└── README.md
```

## Prasyarat

- Node.js 22.18.0 atau lebih baru dan npm.
- Microsoft SQL Server yang sudah berjalan dengan koneksi TCP/IP aktif di port 1433.
- `sqlcmd` untuk menjalankan skrip database.

## Cara Menjalankan

### 1. Clone Repositori

```bash
git clone https://github.com/ayuanisaistiqomah-rgb/tugas5-rsi.git 
cd tugas5-rsi
```

### 2. Persiapan Database

Sebelum menjalankan skrip, buka file `backend/db/01-create-database-and-user.sql` dan ganti `GANTI_DENGAN_PASSWORD_SENDIRI` dengan password yang akan digunakan. Password yang sama nantinya dimasukkan ke dalam `backend/.env`.

Jalankan perintah berikut dari folder utama proyek:

```powershell
cd backend
sqlcmd -S localhost -E -C -i db\00-setup-mixed-mode.sql
sqlcmd -S localhost -E -C -i db\01-create-database-and-user.sql
sqlcmd -S localhost -E -C -i db\02-schema.sql
sqlcmd -S localhost -E -C -i db\03-seed.sql
sqlcmd -S localhost -E -C -i db\04-seed-baru.sql
sqlcmd -S localhost -E -C -i db\05-seed-password-hashes.sql
sqlcmd -S localhost -E -C -i db\06-audit-log-append-only.sql
```

Keterangan skrip:

- `00`: Mengatur Mixed Mode Authentication SQL Server. Cukup dijalankan sekali.
- `01`: Membuat database `review_kantin` dan akun SQL Server untuk aplikasi.
- `02`: Membuat tabel-tabel database.
- `03` dan `04`: Mengisi data awal.
- `05`: Mengisi password akun uji coba.
- `06`: Melengkapi tabel `AUDIT_LOGS` dengan kolom IP Address, User Agent, dan result, serta menerapkan mekanisme append-only menggunakan trigger dan pembatasan hak akses.

Skrip `06` harus dijalankan setelah skrip `01` sampai `05`, karena database, tabel, dan akun aplikasi harus sudah tersedia.

### 3. Konfigurasi dan Menjalankan Backend

Masuk ke folder `backend`:

```powershell
npm install
Copy-Item .env.example .env
```

Buka file `backend/.env`, kemudian sesuaikan konfigurasi berikut:

| Variabel | Keterangan |
|---|---|
| `CORS_ORIGIN` | Alamat frontend yang diizinkan, default `http://localhost:5173` |
| `DB_SERVER` | Alamat server SQL Server, default `localhost` |
| `DB_PORT` | Port SQL Server, default `1433` |
| `DB_USER` | Username akun SQL Server untuk aplikasi |
| `DB_PASSWORD` | Password akun SQL Server untuk aplikasi |
| `DB_NAME` | Nama database, default `review_kantin` |
| `DB_ENCRYPT` | Pengaturan enkripsi koneksi SQL Server, default `false` |
| `DB_TRUST_SERVER_CERTIFICATE` | Pengaturan kepercayaan sertifikat server, default `true` |
| `JWT_SECRET` | Secret key untuk membuat dan memverifikasi token JWT |
| `JWT_EXPIRES_IN` | Masa berlaku token JWT, default `2h` |
| `BCRYPT_SALT_ROUNDS` | Jumlah salt rounds untuk hashing password, default `10` |

Sesuaikan nilai konfigurasi dengan komputer masing-masing. Pastikan `DB_USER`, `DB_PASSWORD`, dan `JWT_SECRET` sudah diisi sebelum menjalankan backend.

Jalankan backend menggunakan:

```powershell
npm run dev
```

### 4. Konfigurasi dan Menjalankan Frontend

Buka terminal baru dari folder utama proyek, kemudian masuk ke folder `frontend`:

```powershell
cd frontend
npm install
npm run dev
```

Setelah frontend berjalan, buka alamat berikut melalui browser:

```text
http://localhost:5173
```

## Urutan Menjalankan Aplikasi

1. Pastikan Microsoft SQL Server sudah berjalan.
2. Pastikan database `review_kantin` sudah dibuat dan dikonfigurasi.
3. Jalankan backend dari folder `backend` menggunakan `npm run dev`.
4. Buka terminal baru dan jalankan frontend dari folder `frontend` menggunakan `npm run dev`.
5. Buka `http://localhost:5173` melalui browser.

**Catatan:** Backend dan frontend harus berjalan secara bersamaan menggunakan dua terminal yang berbeda agar aplikasi dapat digunakan.

