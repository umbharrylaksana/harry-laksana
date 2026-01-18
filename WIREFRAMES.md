# Contoh Tampilan (Wireframe)

Dokumen ini berisi wireframe atau kerangka visual sederhana berbasis teks untuk halaman-halaman utama aplikasi Sales Monitoring. Tujuannya adalah untuk memberikan gambaran tata letak (layout) dan komponen antarmuka (UI) sebelum tahap desain grafis.

## A. Tampilan Dashboard

**Deskripsi:**
Tampilan ini adalah hal pertama yang dilihat sales setelah login. Desainnya dibuat minimalis dan langsung menyajikan informasi terpenting (KPI) tanpa distraksi.

```
/----------------------------------------------------------------------\\
| [Logo Perusahaan] Sales Monitoring      | Navigasi: [Dashboard] [Scoreboard] [Riwayat] | (Logout) |
|----------------------------------------------------------------------|
|                                                                      |
|  Selamat Datang, Budi Santoso!                                       |
|                                                                      |
|  RINGKASAN PERFORMA ANDA - (BULAN INI: OKTOBER 2023)                   |
|  +------------------------------------------------------------------+  |
|  |                                                                  |  |
|  |   TARGET BULANAN               ACTUAL SALES              ACHIEVEMENT     |  |
|  |   Rp 200.000.000,-             Rp 140.000.000,-          70.0%         |  |
|  |                                                                  |  |
|  +------------------------------------------------------------------+  |
|                                                                      |
|  PROGRESS PENCAPAIAN TARGET                                          |
|  [|||||||||||||||||||||||||||||                    ] 70%              |
|                                                                      |
|                                                                      |
|  [ +  Input Deal / Closing Baru ]                                    |
|                                                                      |
|                                                                      |
\\----------------------------------------------------------------------/
```

## B. Tampilan Scoreboard

**Deskripsi:**
Halaman ini dirancang untuk menampilkan leaderboard dengan jelas. Pengguna dapat dengan mudah memfilter dan menemukan posisinya. Baris pengguna yang sedang login akan di-highlight untuk visibilitas maksimal.

```
/----------------------------------------------------------------------\\
| [Logo Perusahaan] Sales Monitoring      | Navigasi: [Dashboard] [Scoreboard] [Riwayat] | (Logout) |
|----------------------------------------------------------------------|
|                                                                      |
|  SCOREBOARD PENJUALAN                                                |
|                                                                      |
|  Filter:                                                             |
|  Periode: [ Bulan Ini v]   Ranking Berdasarkan: [ Total Revenue v]    |
|                                                                      |
|  +-----+-------------------------+------------------------+-----------+  |
|  | NO. | NAMA SALES ENGINEER     | TOTAL REVENUE (RP)     | # CLOSING |  |
|  +-----+-------------------------+------------------------+-----------+  |
|  |  1  | Anton Wijaya            |      185.000.000       |     5     |  |
|  |  2  | Citra Lestari           |      160.000.000       |     8     |  |
|  |====================================================================|  |
|  |  3  | Budi Santoso (Anda)     |      140.000.000       |     6     |  |  <-- Highlighted Row
|  |====================================================================|  |
|  |  4  | Dedi Setiawan           |      110.000.000       |     4     |  |
|  |  5  | Eka Putri               |       95.000.000       |     7     |  |
|  +-----+-------------------------+------------------------+-----------+  |
|                                                                      |
\\----------------------------------------------------------------------/
```
