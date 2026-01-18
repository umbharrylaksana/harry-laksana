# Rekomendasi Teknologi Web

Dokumen ini memberikan rekomendasi tumpukan teknologi (tech stack) untuk pengembangan aplikasi Sales Monitoring & Scoreboard. Pilihan teknologi ini didasarkan pada kriteria utama: **pengembangan yang cepat, kemudahan pemeliharaan, dan biaya yang efisien.**

---

## Rekomendasi Utama

Tumpukan teknologi ini sangat ideal untuk membangun aplikasi berbasis data seperti ini dengan cepat tanpa mengorbankan kualitas dan skalabilitas di masa depan.

### 1. Backend: **PHP & Laravel Framework**

*   **Teknologi:** PHP versi 8.x dengan Framework Laravel.
*   **Alasan Pemilihan:**
    *   **Kecepatan Pengembangan:** Laravel dikenal dengan slogan "The PHP Framework for Web Artisans". Ia menyediakan banyak sekali fitur bawaan (out-of-the-box) yang sangat mempercepat proses development, seperti sistem login & autentikasi, routing, ORM (Eloquent) untuk interaksi database yang mudah, dan struktur MVC (Model-View-Controller) yang rapi.
    *   **Ekosistem Matang:** Memiliki ekosistem yang sangat besar dan matang. Banyak sekali library, tutorial, dan forum komunitas yang siap membantu jika ada kendala.
    *   **Keamanan:** Laravel memiliki proteksi bawaan terhadap ancaman web umum seperti SQL injection dan Cross-Site Scripting (XSS).
    *   **Cocok untuk Proyek Ini:** Untuk aplikasi yang berfokus pada operasi CRUD (Create, Read, Update, Delete) data seperti ini, Laravel adalah pilihan yang sangat efisien.

### 2. Frontend: **Blade & Bootstrap CSS**

*   **Teknologi:** Blade (Templating Engine bawaan Laravel) dan Bootstrap (Framework CSS).
*   **Alasan Pemilihan:**
    *   **Kesederhanaan:** Menggunakan Blade memungkinkan logika frontend ditulis langsung bersama HTML, menghindari kompleksitas setup framework JavaScript modern seperti React atau Vue.js yang mungkin berlebihan (overkill) untuk proyek ini.
    *   **UI Profesional & Responsif:** Bootstrap menyediakan koleksi komponen UI (tombol, form, tabel, navigasi) yang sudah jadi, terlihat profesional, dan sepenuhnya responsif. Ini memastikan aplikasi bisa diakses dengan baik di laptop maupun HP tanpa perlu coding CSS dari nol.
    *   **Integrasi Mulus:** Blade dan Bootstrap terintegrasi sangat baik dalam ekosistem Laravel.

### 3. Database: **MySQL**

*   **Teknologi:** MySQL atau MariaDB (alternatif open-source yang kompatibel).
*   **Alasan Pemilihan:**
    *   **Standar Industri:** MySQL adalah salah satu sistem manajemen database relasional (RDBMS) paling populer di dunia, terutama untuk aplikasi web berbasis PHP.
    *   **Andal dan Gratis:** Terbukti andal untuk berbagai skala aplikasi, bersifat open-source, dan didukung oleh hampir semua penyedia layanan hosting.
    *   **Kompatibilitas:** Didukung secara penuh oleh Laravel, membuat koneksi dan manipulasi data menjadi sangat mudah.

---

## Alternatif Teknologi

Jika tim pengembang memiliki keahlian di bidang lain, berikut adalah beberapa alternatif yang juga sangat mumpuni:

*   **Backend Node.js & Express.js:** Pilihan yang baik jika tim lebih familiar dengan JavaScript. Modern dan memiliki performa yang kencang.
*   **Backend Python & Django:** Django memiliki filosofi "batteries-included" yang mirip dengan Laravel, menyediakan banyak fitur bawaan. Pilihan yang sangat baik jika tim berasal dari latar belakang Python.
*   **Frontend React.js atau Vue.js:** Jika di masa depan aplikasi ini akan dikembangkan menjadi sangat kompleks dengan interaktivitas tinggi, penggunaan framework JavaScript bisa dipertimbangkan. Namun, untuk versi awal, ini akan memperlambat waktu pengembangan.
