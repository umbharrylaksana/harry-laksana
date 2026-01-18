# Alur Penggunaan Aplikasi (User Flow)

Dokumen ini menjelaskan skenario langkah-demi-langkah bagaimana seorang Sales Engineer menggunakan aplikasi Sales Monitoring & Scoreboard dalam pekerjaan sehari-hari.

## Skenario Utama: Siklus Harian Sales Engineer

### 1. Memulai Hari & Memeriksa Target

**Aktor:** Sales Engineer
**Tujuan:** Mengetahui status pencapaian target saat ini sebelum memulai aktivitas penjualan.

1.  **Buka Aplikasi:** Sales Engineer membuka aplikasi web melalui browser di laptop atau HP.
2.  **Login:** Sales Engineer masuk ke **Halaman Login**, memasukkan `username` dan `password`, lalu menekan tombol "Login".
3.  **Lihat Dashboard:** Setelah berhasil login, aplikasi mengarahkannya ke **Halaman Dashboard**.
4.  **Analisis Cepat:** Di Dashboard, ia langsung melihat ringkasan performa bulan ini:
    *   Target: `Rp 200.000.000`
    *   Actual: `Rp 140.000.000`
    *   Achievement: `70%`
    *   Progress bar menunjukkan sisa target yang harus dikejar.
    *   *Insight:* "Oke, saya butuh Rp 60.000.000 lagi untuk mencapai target bulan ini."

### 2. Mencatat Deal Baru Setelah Closing

**Aktor:** Sales Engineer
**Tujuan:** Mencatat transaksi baru agar performa ter-update secara real-time.

1.  **Akses Form Input:** Setelah berhasil closing deal dengan customer, ia membuka aplikasi. Dari **Dashboard**, ia menekan tombol **[+ Input Deal Baru]**.
2.  **Isi Form:** Aplikasi membawanya ke **Halaman Input Data Sales**. Ia mengisi detail transaksi:
    *   Nama Customer: `PT Sukses Makmur`
    *   Produk / Kategori: `Mesin CNC Model A`
    *   Nilai Penjualan (Rp): `75.000.000`
    *   Tanggal Closing: `(tanggal hari ini)`
    *   Status Deal: `Closed`
3.  **Simpan Data:** Ia menekan tombol "Simpan".
4.  **Update Real-time:** Sistem menyimpan data dan secara otomatis memperbarui angka performanya. Jika ia kembali ke **Dashboard**, angka "Actual Sales" kini menjadi `Rp 215.000.000` dan "Achievement" menjadi `107.5%`.

### 3. Memantau Posisi di Papan Peringkat

**Aktor:** Sales Engineer
**Tujuan:** Mengetahui posisinya dibandingkan rekan-rekan satu tim untuk memotivasi diri.

1.  **Buka Scoreboard:** Dari menu navigasi, ia mengklik link menuju **Halaman Scoreboard**.
2.  **Lihat Peringkat (Revenue):** Secara default, scoreboard menampilkan peringkat berdasarkan "Total Revenue" untuk "Bulan Ini". Baris namanya ditandai dengan warna berbeda sehingga mudah ditemukan.
    *   *Insight:* "Dengan deal baru tadi, sekarang saya naik ke posisi 2, menyalip Citra."
3.  **Lihat Peringkat (Jumlah Closing):** Ia penasaran dengan metrik lain, lalu mengubah filter menjadi "Jumlah Closing".
    *   *Insight:* "Meskipun revenue saya tinggi, jumlah closing saya masih di posisi 4. Artinya, nilai deal saya besar-besar tapi kuantitasnya lebih sedikit dari yang lain."

### 4. Mereview Performa di Akhir Bulan

**Aktor:** Sales Engineer
**Tujuan:** Melakukan rekapitulasi dan evaluasi semua transaksi dalam satu periode.

1.  **Buka Riwayat:** Ia mengakses **Halaman Riwayat Penjualan** dari menu navigasi.
2.  **Filter Periode:** Ia menggunakan filter untuk menampilkan transaksi pada "Bulan Ini" atau "Bulan Lalu".
3.  **Analisis Transaksi:** Aplikasi menampilkan tabel berisi daftar semua deal yang pernah ia input pada periode tersebut. Ia bisa melihat customer mana saja yang sudah closing dan produk apa yang paling laku.
4.  **Evaluasi:** Data ini membantunya dalam menyusun strategi penjualan untuk bulan berikutnya.
