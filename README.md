# Dashboard Indeks Pembangunan Manusia (IPM) Jawa Timur 2024

Dashboard web interaktif untuk memantau capaian Indeks Pembangunan Manusia (IPM), ketimpangan antarklaster, serta perbandingan tiga dimensi dasar (kesehatan, ekonomi, dan pendidikan) pada 38 kabupaten dan kota di Provinsi Jawa Timur tahun 2024.

Seluruh angka, peringkat, grafik, dan ringkasan temuan dihitung secara dinamis langsung di browser dengan membaca berkas [`Data-IPM-Jatim-2024-Baru.xlsx`](./Data-IPM-Jatim-2024-Baru.xlsx) tanpa angka statis (*hardcode*) maupun layanan backend.

## Ringkasan Temuan Data (2024)

- **Kesenjangan Antarwilayah:** Rata-rata Skor IPM Gabungan Jawa Timur sebesar `0,719`, dengan rentang dari `0,629` (Kab. Sampang) hingga `0,822` (Kota Surabaya) atau selisih `0,193` poin.
- **Wilayah Prioritas:** Sebanyak `12 dari 38 wilayah (31,6%)` berada di **Klaster 1 - Prioritas**, dan seluruhnya berstatus kabupaten.
- **Sebaran Klaster Lainnya:** `16 wilayah` berada di **Klaster 3 - Menengah** dan `10 wilayah` berada di **Klaster 2 - Tinggi**.
- **Komponen Paling Tertinggal:** **Indeks Pendidikan (`0,63`)** memiliki skor rata-rata terendah dibanding **Indeks Ekonomi (`0,74`)** dan **Indeks Kesehatan (`0,79`)**.

## Fitur Dashboard

- **Import Excel Otomatis:** Memuat berkas `./Data-IPM-Jatim-2024-Baru.xlsx` secara otomatis lewat `fetch()` dan SheetJS saat dijalankan melalui HTTP/HTTPS. Jika dibuka langsung lewat protokol `file://`, banner fallback otomatis tampil untuk memilih berkas Excel secara manual.
- **Filter, Pencarian, dan Export CSV:** Empat tombol klaster (`Semua Klaster`, `Klaster 2 - Tinggi`, `Klaster 3 - Menengah`, `Klaster 1 - Prioritas`), kolom pencarian kabupaten/kota *real-time*, tombol `Reset`, dan tombol `Export CSV` untuk mengunduh data sesuai filter yang aktif.
- **Lima Kartu KPI Dinamis:** Menampilkan rata-rata Skor IPM, Indeks Kesehatan, Indeks Ekonomi, Indeks Pendidikan, dan jumlah Wilayah Prioritas (`K1`) beserta rentang nilai dan selisihnya.
- **Grafik Interaktif (*Cross-Filtering*):**
  - *Distribusi Wilayah per Klaster* (diagram batang horizontal).
  - *Perbandingan Indeks Komponen per Klaster* (diagram batang berkelompok untuk Kesehatan, Ekonomi, dan Pendidikan).
  - Mengklik batang pada kedua grafik akan mengaktifkan atau membersihkan filter klaster di seluruh komponen halaman.
- **Daftar 5 Wilayah Terendah vs 5 Wilayah Tertinggi:** Perbandingan langsung lima wilayah prioritas intervensi dan lima wilayah acuan provinsi menggunakan batang proporsional berdasar nol (*zero-baseline*).
- **Tabel Peringkat dan Heatmap:** Menampilkan peringkat global, nama wilayah, label klaster, dan empat skor numerik dengan gradasi *heatmap* oranye-putih-biru. Mendukung pengurutan setiap kolom (`aria-sort`), pergantian tampilan `10 Baris` atau `Semua 38`, serta pengoperasian lewat keyboard (`Tab`, `Enter`, `Space`).
- **Modal Profil Wilayah:** Klik baris pada daftar ekstrem atau tabel untuk melihat perbandingan skor wilayah terhadap rata-rata Provinsi Jawa Timur beserta selisih poin per komponen dan catatan rekomendasi kebijakan berbasis data.

## Struktur Berkas

```text
Dashboard-IPM-Jatim-2024/
├── dashboard_ipm_jawa_timur_2024.html   # Aplikasi dashboard (HTML, CSS, JS)
├── Data-IPM-Jatim-2024-Baru.xlsx        # Sumber data 38 kab./kota Jawa Timur 2024
├── .gitignore
└── README.md
```

### Struktur Kolom Excel

Dashboard membaca baris pada sheet pertama berkas `Data-IPM-Jatim-2024-Baru.xlsx` dengan kolom:

| Kolom | Tipe | Keterangan |
|---|---|---|
| `City` | Teks | Nama mentah wilayah dalam huruf kapital. |
| `Ekonomi` | Numerik (`0 - 1`) | Indeks dimensi ekonomi ternormalisasi. |
| `Kesehatan` | Numerik (`0 - 1`) | Indeks dimensi kesehatan ternormalisasi. |
| `Pendidikan` | Numerik (`0 - 1`) | Indeks dimensi pendidikan ternormalisasi. |
| `Cluster` | Numerik (`1`, `2`, `3`) | Kode klaster wilayah. |
| `Skor IPM Gabungan` | Numerik (`0 - 1`) | Rata-rata geometrik `(Ekonomi * Kesehatan * Pendidikan)^(1/3)` (opsional; otomatis dihitung di browser bila kosong). |
| `Label Klaster` | Teks | Label kategori `Prioritas`, `Menengah`, atau `Tinggi` (opsional; otomatis dipetakan dari `Cluster` bila kosong). |
| `Kabupaten/Kota` | Teks | Nama wilayah terformat `Kab.` atau `Kota` (opsional; otomatis diformat dari `City` bila kosong). |

Untuk memperbarui angka dashboard, cukup perbarui berkas `Data-IPM-Jatim-2024-Baru.xlsx` tanpa perlu mengubah kode HTML.

## Menjalankan Secara Lokal

Karena browser memblokir `fetch()` terhadap path lokal saat dibuka langsung lewat `file://`, jalankan server HTTP sederhana di dalam direktori proyek:

```bash
python -m http.server 8000
```

Kemudian buka di browser:

```text
http://localhost:8000/dashboard_ipm_jawa_timur_2024.html
```

Sebagai alternatif, buka `dashboard_ipm_jawa_timur_2024.html` menggunakan ekstensi **Live Server** di VS Code.

## Teknologi yang Digunakan

- **Antarmuka & Tata Letak:** HTML5, Tailwind CSS (CDN), Google Fonts (`Plus Jakarta Sans` & `Inter`)
- **Visualisasi Grafik:** Chart.js `4.4.1` dan `chartjs-plugin-datalabels` `2.2.0`
- **Pembacaan Excel Sisi Klien:** SheetJS (`xlsx` `0.20.3`, dengan fallback `0.18.5`)
- **Desain & Aksesibilitas:** Tata letak responsif hingga lebar layar mobile `375px`, kontras ramah buta warna, atribut `aria-sort` / `role="status"`, penutupan modal dengan tombol `Escape`, serta target interaktif minimal `44px`.

## Sumber Data

Data bersumber dari publikasi resmi **Badan Pusat Statistik (BPS) Provinsi Jawa Timur Tahun 2024**:

- [Indeks Pembangunan Manusia Provinsi Jawa Timur 2024 (Publikasi BPS Jawa Timur)](https://jatim.bps.go.id/id/publication/2025/05/27/47fde052cb353c601c21c209/indeks-pembangunan-manusia-provinsi-jawa-timur-2024.html)
- [Berita Resmi Statistik IPM Jawa Timur 2024 (2 Desember 2024)](https://jatim.bps.go.id/id/pressrelease/2024/12/02/1453/the-human-development-index--hdi--of-east-java-in-2024-reached-75-35--an-increase-of-0-70-points--0-94-percent--compared-to-the-previous-year--74-65-.html)
- [Tabel Indikator Statistik IPM Menurut Kabupaten/Kota (BPS Jawa Timur)](https://jatim.bps.go.id/indicator/26/36/2/indeks-pembangunan-manusiamenurut-kebupaten-kota.html)
