# Rancangan Struktur Database

Dokumen ini mendefinisikan skema database untuk aplikasi Sales Monitoring. Desain ini dibuat sederhana dan dinormalisasi untuk memastikan integritas data dan kemudahan pengembangan.

Database ini akan terdiri dari 3 tabel utama: `users`, `sales_targets`, dan `sales_transactions`.

---

### Tabel 1: `users`

Menyimpan data akun untuk setiap Sales Engineer yang dapat mengakses aplikasi.

**Nama Tabel:** `users`

| Nama Kolom     | Tipe Data         | Keterangan                                |
|----------------|-------------------|-------------------------------------------|
| `id`           | `INT`, `PK`, `AI` | Primary Key, unik untuk setiap user.      |
| `nama_lengkap` | `VARCHAR(255)`    | Nama lengkap dari Sales Engineer.         |
| `username`     | `VARCHAR(100)`    | Username untuk login, harus unik.         |
| `password`     | `VARCHAR(255)`    | Password yang sudah di-hash.              |
| `created_at`   | `TIMESTAMP`       | Waktu pembuatan record (otomatis).        |
| `updated_at`   | `TIMESTAMP`       | Waktu pembaruan record (otomatis).        |

---

### Tabel 2: `sales_targets`

Menyimpan data target penjualan untuk setiap sales pada periode tertentu (bulanan).

**Nama Tabel:** `sales_targets`

| Nama Kolom         | Tipe Data         | Keterangan                                      |
|--------------------|-------------------|-------------------------------------------------|
| `id`               | `INT`, `PK`, `AI` | Primary Key.                                    |
| `user_id`          | `INT`, `FK`       | Foreign Key yang mengacu ke `users.id`.         |
| `target_revenue`   | `DECIMAL(15, 2)`  | Nilai target penjualan dalam Rupiah.            |
| `bulan`            | `INT`             | Bulan target (misal: 1 untuk Januari).          |
| `tahun`            | `INT`             | Tahun target (misal: 2023).                     |
| `created_at`       | `TIMESTAMP`       | Waktu pembuatan record.                         |
| `updated_at`       | `TIMESTAMP`       | Waktu pembaruan record.                         |

*Constraint Tambahan:* Sebaiknya ada `UNIQUE index` pada kolom (`user_id`, `bulan`, `tahun`) untuk memastikan satu sales hanya punya satu target per bulan.

---

### Tabel 3: `sales_transactions`

Mencatat setiap deal atau transaksi yang diinput oleh sales.

**Nama Tabel:** `sales_transactions`

| Nama Kolom         | Tipe Data         | Keterangan                                      |
|--------------------|-------------------|-------------------------------------------------|
| `id`               | `INT`, `PK`, `AI` | Primary Key.                                    |
| `user_id`          | `INT`, `FK`       | Foreign Key yang mengacu ke `users.id`.         |
| `customer`         | `VARCHAR(255)`    | Nama customer atau perusahaan.                  |
| `produk_kategori`  | `VARCHAR(255)`    | Deskripsi produk atau kategori yang dijual.     |
| `nilai_penjualan`  | `DECIMAL(15, 2)`  | Nilai transaksi dalam Rupiah.                   |
| `tanggal_closing`  | `DATE`            | Tanggal deal berhasil ditutup.                  |
| `status`           | `ENUM('Open', 'Closed')` | Status dari deal. Perhitungan KPI hanya dari status 'Closed'. |
| `created_at`       | `TIMESTAMP`       | Waktu pembuatan record.                         |
| `updated_at`       | `TIMESTAMP`       | Waktu pembaruan record.                         |

---

**Relasi Antar Tabel:**

-   `users` (one) -> `sales_targets` (many)
    -   Satu user bisa memiliki banyak target (misal: target setiap bulan).
-   `users` (one) -> `sales_transactions` (many)
    -   Satu user bisa memiliki banyak transaksi penjualan.
