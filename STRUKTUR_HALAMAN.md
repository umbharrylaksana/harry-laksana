# Struktur Halaman Web - Aplikasi Sales Monitoring

Dokumen ini mendefinisikan struktur dan komponen utama dari setiap halaman web yang akan dikembangkan untuk aplikasi Sales Monitoring & Scoreboard.

## 1. Halaman Login (`/login`)

**Tujuan:**
Memberikan akses aman ke dalam aplikasi untuk pengguna terdaftar (Sales Engineer).

**Komponen Utama:**
- Judul Aplikasi (cth: "Sales Monitoring PT Kawan Lama Solusi")
- Form Input:
  - Field "Username" (tipe: text)
  - Field "Password" (tipe: password)
- Tombol "Login"
- Lupa password (opsional, bisa ditambahkan di fase selanjutnya)

## 2. Halaman Dashboard (`/`)

**Tujuan:**
Menjadi halaman utama setelah login, memberikan ringkasan performa individu secara cepat dan visual.

**Komponen Utama:**
- Header:
  - Sambutan (cth: "Selamat Datang, Budi!")
  - Tombol Logout
- Navigasi Utama:
  - Link ke Dashboard
  - Link ke Scoreboard
  - Link ke Riwayat Penjualan
- Area KPI Utama (Periode: Bulan Ini):
  - **Target Penjualan (Rp):** Menampilkan target bulanan sales.
  - **Actual Sales (Rp):** Menampilkan total penjualan yang sudah dicapai.
  - **Achievement (%):** Persentase pencapaian (Actual / Target * 100%).
- Visualisasi Progress:
  - **Progress Bar Target:** Representasi visual dari achievement.
- Tombol Aksi Cepat (Call to Action):
  - Tombol **[+ Input Deal Baru]** yang mengarah ke halaman Form Input Data.

## 3. Halaman Scoreboard (`/scoreboard`)

**Tujuan:**
Menampilkan papan peringkat (leaderboard) untuk memotivasi sales dan menciptakan kompetisi yang sehat.

**Komponen Utama:**
- Judul Halaman: "Scoreboard"
- Filter Tampilan:
  - **Filter Periode:** Dropdown untuk memilih periode (cth: "Bulan Ini", "Tahun Ini", "Bulan Lalu").
  - **Filter Metrik:** Dropdown untuk mengurutkan peringkat berdasarkan ("Total Revenue", "Jumlah Closing").
- Tabel Peringkat:
  - Kolom **No:** Peringkat.
  - Kolom **Nama Sales:** Nama lengkap Sales Engineer.
  - Kolom **Total Revenue:** Total nilai penjualan pada periode terpilih.
  - Kolom **Jumlah Closing:** Total jumlah deal yang berhasil ditutup.
- Highlight Pengguna:
  - Baris data milik pengguna yang sedang login akan diberi warna latar yang berbeda (highlight) agar mudah ditemukan.

## 4. Halaman Input Data Sales (`/deals/create`)

**Tujuan:**
Menyediakan form yang sederhana dan cepat untuk mencatat deal/closing baru.

**Komponen Utama:**
- Judul Halaman: "Input Deal / Closing Baru"
- Form Input:
  - **Nama Customer:** (tipe: text)
  - **Produk / Kategori:** (tipe: text)
  - **Nilai Penjualan (Rp):** (tipe: number)
  - **Tanggal Closing:** (tipe: date)
  - **Status Deal:** (Dropdown/select: "Open", "Closed")
- Tombol Aksi:
  - Tombol "Simpan"
  - Tombol "Batal" (kembali ke halaman sebelumnya)

## 5. Halaman Riwayat Penjualan (`/history`)

**Tujuan:**
Memberikan akses kepada sales untuk melihat dan merekap semua transaksi yang pernah mereka input.

**Komponen Utama:**
- Judul Halaman: "Riwayat Penjualan Saya"
- Filter Data:
  - **Filter Bulan:** Dropdown untuk memilih bulan.
  - **Filter Tahun:** Dropdown untuk memilih tahun.
- Tabel Riwayat Transaksi:
  - Kolom **Tanggal Closing**
  - Kolom **Nama Customer**
  - Kolom **Produk / Kategori**
  - Kolom **Nilai Penjualan (Rp)**
  - Kolom **Status**
- Ringkasan (Opsional):
  - Menampilkan total revenue dan jumlah closing dari data yang difilter.
