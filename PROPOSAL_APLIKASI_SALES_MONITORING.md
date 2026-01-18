# Proposal Aplikasi Sales Monitoring & Scoreboard - PT Kawan Lama Solusi

**Disusun oleh: Jules (Senior Product Manager, Business Analyst, Software Architect)**

---

## PENDAHULUAN

Dokumen ini bertujuan untuk memberikan rancangan sistematis dan profesional terkait pembangunan Aplikasi Sales Monitoring & Scoreboard untuk PT Kawan Lama Solusi. Rancangan ini disusun berdasarkan kebutuhan yang telah disampaikan, dengan fokus pada peningkatan visibilitas performa sales, pengambilan keputusan berbasis data, dan mendorong budaya kerja yang kompetitif dan transparan.

---

### A. TUJUAN APLIKASI

1.  **Monitoring Performa Real-time:** Memberikan visibilitas instan terhadap pencapaian target penjualan dibandingkan dengan realisasi (actual) untuk setiap Sales Engineer dan tim.
2.  **Transparansi & Kompetisi Sehat:** Menampilkan scoreboard penjualan yang jelas dan adil untuk memotivasi tim sales dan memberikan apresiasi berdasarkan kinerja.
3.  **Manajemen Pipeline Efektif:** Memudahkan pelacakan proses penjualan mulai dari prospek (lead) hingga penutupan (closing) untuk mengidentifikasi potensi dan hambatan.
4.  **Analisis Kontribusi Produk:** Memberikan wawasan mendalam mengenai kontribusi setiap kategori produk terhadap total pendapatan.
5.  **Pengambilan Keputusan Berbasis Data:** Menyediakan data dan laporan yang akurat bagi manajemen untuk evaluasi performa, forecasting, dan penyusunan strategi.

---

### B. PERAN PENGGUNA (USER ROLE) & HAK AKSES

Aplikasi akan memiliki tiga peran utama dengan hak akses yang berbeda untuk memastikan keamanan dan relevansi data.

| Peran | Deskripsi | Hak Akses Utama |
| :--- | :--- | :--- |
| **Sales Engineer** | Pengguna utama yang melakukan aktivitas penjualan harian. | - Mengelola pipeline pribadi (leads, quotes, PO).<br>- Melihat dashboard performa pribadi (target vs. actual).<br>- Melihat posisi di scoreboard. |
| **Sales Manager** | Atasan langsung dari tim Sales Engineer. | - Semua hak akses Sales Engineer.<br>- Melihat performa seluruh tim yang dibawahi.<br>- Mengelola target penjualan tim.<br>- Mengakses laporan analitik tim. |
| **Branch Manager / Management** | Pimpinan cabang atau manajemen puncak. | - Akses penuh ke seluruh data (nasional/cabang).<br>- Melihat perbandingan performa antar tim/cabang.<br>- Mengakses laporan analitik dan forecasting.<br>- Menetapkan target penjualan perusahaan. |

---

## BAGIAN 1: RANCANGAN FUNGSIONAL

### 1.1 Flow Aplikasi (User Journey)

**a. Sales Engineer Daily Journey:**
1.  **Login:** Masuk ke aplikasi.
2.  **Lihat Dashboard:** Melihat ringkasan performa hari ini/minggu ini (target, actual, achievement %).
3.  **Update Pipeline:** Menambahkan `lead` baru setelah bertemu klien, mengubah status `opportunity` menjadi `quotation` setelah mengirim penawaran, atau mengubah status `quotation` menjadi `PO` (won) atau `lost`.
4.  **Input Aktivitas:** (Opsional, tergantung KPI) Mencatat aktivitas seperti `visit` atau `call`.
5.  **Cek Scoreboard:** Melihat posisinya di ranking leaderboard untuk motivasi.

**b. Sales Manager Weekly Journey:**
1.  **Login:** Masuk ke aplikasi.
2.  **Review Dashboard Tim:** Memantau `achievement %` seluruh tim. Mengidentifikasi siapa yang *on-track* dan siapa yang *tertinggal*.
3.  **Analisis Pipeline Tim:** Memeriksa jumlah `quotation` yang "macet" atau `lost deal` yang tinggi pada anggota tim tertentu.
4.  **Analisis Produk:** Melihat produk kategori mana yang paling banyak terjual minggu ini.
5.  **Generate Laporan:** Mengekspor laporan performa tim untuk rapat mingguan.

**c. Management Monthly/Quarterly Journey:**
1.  **Login:** Masuk ke aplikasi.
2.  **Dashboard Utama:** Melihat "health" bisnis secara keseluruhan (target vs. actual nasional/cabang).
3.  **Perbandingan Performa:** Membandingkan kinerja antar cabang atau antar Sales Manager.
4.  **Analisis Tren:** Menggunakan grafik tren untuk melihat pertumbuhan penjualan dari kuartal ke kuartal.
5.  **Forecasting:** Menggunakan data historis untuk memprediksi penjualan di periode berikutnya.

---

### 1.2 Struktur Menu Aplikasi

Struktur menu dirancang agar intuitif dan mudah dinavigasi sesuai dengan peran pengguna.

```
/ (Dashboard)
├── Dashboard
│   ├── My Performance (Untuk Sales Engineer)
│   └── Team Performance (Untuk Manager & Management)
│   └── Company Overview (Untuk Management)
│
├── Scoreboard
│   ├── Revenue Ranking
│   ├── Growth Ranking
│   └── Closing Leaderboard
│
├── Pipeline
│   ├── My Pipeline (Untuk Sales Engineer)
│   └── Team Pipeline (Untuk Manager & Management)
│
├── Products
│   └── Sales by Category
│
├── Customers
│   ├── My Customers (Untuk Sales Engineer)
│   └── All Customers (Untuk Manager & Management)
│
├── Reports
│   ├── Sales Report
│   └── Activity Report
│
└── Settings (Admin/Management)
    ├── User Management
    └── Target Management
```

---

## BAGIAN 2: RANCANGAN TEKNIS

### 2.1 Struktur Database (Tabel Utama)

Struktur ini adalah fondasi. Tabel-tabel lain seperti `permissions`, `settings`, dll. akan ditambahkan kemudian.

**1. `users`**
- `user_id` (PK)
- `name`
- `email`
- `password`
- `role` (e.g., 'sales_engineer', 'sales_manager', 'management')
- `team_id` (FK to `teams`)
- `branch_id` (FK to `branches`)

**2. `sales_targets`**
- `target_id` (PK)
- `user_id` (FK to `users`, untuk target individu)
- `team_id` (FK to `teams`, untuk target tim)
- `period` (e.g., '2024-01')
- `target_revenue`
- `target_closing_count`

**3. `pipelines`**
- `pipeline_id` (PK)
- `user_id` (FK to `users`)
- `customer_id` (FK to `customers`)
- `product_category_id` (FK to `product_categories`)
- `status` (e.g., 'lead', 'opportunity', 'quotation', 'won', 'lost')
- `value` (Rp)
- `created_at`
- `closed_at`
- `lost_reason` (jika status = 'lost')

**4. `products`**
- `product_id` (PK)
- `product_name`
- `category_id` (FK to `product_categories`)
- `price`

**5. `product_categories`**
- `category_id` (PK)
- `category_name`

**6. `customers`**
- `customer_id` (PK)
- `customer_name`
- `industry`
- `status` (e.g., 'active', 'new', 'lost')
- `assigned_to` (FK to `users`)

**7. `activities`** (Opsional, untuk melacak KPI aktivitas)
- `activity_id` (PK)
- `user_id` (FK to `users`)
- `customer_id` (FK to `customers`)
- `type` (e.g., 'visit', 'call')
- `notes`
- `activity_date`

---

### 2.2 Contoh Desain Dashboard & Scoreboard

**Dashboard Utama (Untuk Sales Manager):**

- **Card KPI Utama (Atas):**
    - **Team Target (Month):** Rp 1.500.000.000
    - **Team Actual (Month):** Rp 950.000.000
    - **Achievement:** `[Progress Bar 63%]`
    - **Total PO (Month):** 45

- **Grafik (Kiri):**
    - **Grafik Batang: Monthly Sales Trend** (menampilkan perbandingan target vs. actual selama 6 bulan terakhir).

- **Tabel (Kanan):**
    - **Scoreboard Tim (Top 5)**
        | Rank | Sales Engineer | Revenue (Rp) | Achievement |
        | :--- | :--- | :--- | :--- |
        | 1    | Budi Santoso   | 350jt        | 115%        |
        | 2    | Ani Wijaya     | 310jt        | 103%        |
        | 3    | Candra Putra   | 250jt        | 83%         |
        | 4    | Dewi Lestari   | 200jt        | 67%         |
        | 5    | Eko Prasetyo   | 180jt        | 60%         |

- **Pie Chart (Bawah Kiri):**
    - **Kontribusi per Kategori Produk:** Menampilkan persentase penjualan dari setiap kategori.

- **Funnel Chart (Bawah Kanan):**
    - **Sales Pipeline Funnel:**
        - Leads (150)
        - Opportunity (100)
        - Quotation (80)
        - PO / Closing (45)

---

## BAGIAN 3: STRATEGI PENGEMBANGAN

### 3.1 Rekomendasi Teknologi

Mengingat kebutuhan akan visualisasi data yang kuat, akses real-time, dan skalabilitas di masa depan, berikut adalah rekomendasi tumpukan teknologi (tech stack) yang seimbang antara kecepatan pengembangan dan keandalan.

| Komponen | Rekomendasi | Alasan |
| :--- | :--- | :--- |
| **Pendekatan**| **Custom App** | Memberikan fleksibilitas penuh untuk menyesuaikan logika bisnis unik Kawan Lama dan pengalaman pengguna (UX) yang spesifik. Low-code/no-code mungkin membatasi kustomisasi KPI dan alur kerja di masa depan. |
| **Frontend** | **Web-based (React.js / Vue.js)** | - **Cepat & Responsif:** Memberikan pengalaman pengguna yang modern.<br>- **Ekosistem Kuat:** Banyaknya library untuk chart (e.g., Chart.js, D3.js) dan komponen UI.<br>- **Aksesibilitas:** Dapat diakses dari desktop mana pun tanpa instalasi. |
| **Backend** | **Node.js (Express.js) atau Golang** | - **Node.js:** Cepat untuk dikembangkan (JavaScript end-to-end), cocok untuk aplikasi berbasis data real-time.<br>- **Golang:** Performa sangat tinggi dan efisien, pilihan yang sangat baik untuk skalabilitas jangka panjang. |
| **Database** | **PostgreSQL** | - **Reliable & Robust:** Sangat andal untuk data transaksional seperti penjualan.<br>- **Fitur Advanced:** Mendukung query yang kompleks untuk analitik.<br>- **Skalabilitas:** Terbukti mampu menangani volume data yang besar. |
| **Mobile App (Opsional - Fase 2)** | **React Native / Flutter** | Memungkinkan pengembangan aplikasi cross-platform (iOS & Android) dari satu basis kode untuk efisiensi jika aplikasi mobile dibutuhkan di masa depan. |

---

### 3.2 Roadmap Pengembangan (Bertahap)

Kita akan menggunakan pendekatan **Minimum Viable Product (MVP)** untuk meluncurkan fungsionalitas inti secepat mungkin, mendapatkan umpan balik, dan melakukan iterasi.

**Fase 1: MVP - Core Monitoring & Scoreboard (Estimasi: 3 Bulan)**
*   **Tujuan:** Meluncurkan fungsionalitas paling krusial untuk monitoring dan scoreboard.
*   **Fitur:**
    *   Manajemen User (3 peran).
    *   Input Target Penjualan (oleh Admin/Manager).
    *   Fungsionalitas Pipeline dasar (input Lead, Quotation, Won, Lost).
    *   Dashboard Utama (Target, Actual, Achievement).
    *   Scoreboard Sales (berdasarkan Revenue).
    *   Struktur Database inti.

**Fase 2: Enhancement - Analytics & Deeper Insights (Estimasi: +2 Bulan)**
*   **Tujuan:** Memperkaya aplikasi dengan fitur analitik dan monitoring yang lebih dalam.
*   **Fitur:**
    *   Dashboard Produk & Kategori.
    *   Dashboard Customer (Active, New, Lost).
    *   Fitur Reporting (Export ke Excel/PDF).
    *   Scoreboard diperluas (Growth, Jumlah Closing).
    *   Tracking `lost reason` pada pipeline.

**Fase 3: Advanced - Automation & Intelligence (Estimasi: +3 Bulan)**
*   **Tujuan:** Menambahkan fitur cerdas dan otomasi.
*   **Fitur:**
    *   Forecasting penjualan sederhana.
    *   KPI Aktivitas (jika diperlukan).
    *   Notifikasi (e.g., "Selamat, target Anda tercapai!").
    *   Integrasi dengan sistem lain (e.g., ERP/CRM yang ada) via API.
    *   Versi Mobile App (jika diputuskan perlu).

---

## KESIMPULAN

Rancangan ini menyediakan fondasi yang kokoh untuk membangun aplikasi **Sales Monitoring & Scoreboard** yang tidak hanya memenuhi kebutuhan fungsional saat ini tetapi juga dapat berkembang seiring dengan pertumbuhan bisnis PT Kawan Lama Solusi.

Langkah selanjutnya adalah mendiskusikan proposal ini dengan para pemangku kepentingan (stakeholders), mendapatkan persetujuan, dan memulai **Fase 1 (MVP)** dari pengembangan.
