# Komputasi-Statistika_RA_8_2026
# ANALISIS PERBANDINGAN METODE RANDOM SAMPLING DAN BOOTSTRAP BERBASIS PEMBANGKITAN BILANGAN ACAK UNTUK MENGESTIMASI TINGKAT KEMISKINAN DI PROVINSI SUMATERA BAGIAN SELATAN (SUMBAGSEL) MENGGUNAKAN R

Repositori ini berisi source code, dataset, dan laporan tugas besar
untuk mata kuliah **Komputasi Statistik**. Proyek ini menggunakan bahasa
pemrograman R untuk membangkitkan sampel acak, melakukan estimasi
rata-rata tingkat kemiskinan, serta membandingkan metode **Simple Random
Sampling (SRS)** dan **Non-parametric Bootstrap** dalam mengevaluasi
kestabilan dan ketidakpastian estimasi.

## Latar Belakang

Kemiskinan merupakan salah satu indikator penting dalam menilai
kesejahteraan masyarakat dan keberhasilan pembangunan suatu wilayah.
Tingkat kemiskinan di wilayah Sumatera Bagian Selatan (Sumbagsel)
memiliki variasi antarprovinsi serta perbedaan antara wilayah perkotaan
dan perdesaan.

Penelitian ini berfokus pada estimasi Persentase Penduduk Miskin atau
*Headcount Index* (P0) di lima provinsi Sumbagsel, yaitu Jambi, Sumatera
Selatan, Bengkulu, Lampung, dan Kepulauan Bangka Belitung. Data utama
yang digunakan adalah P0 Total Semester 2 (September 2025).

Metode **Simple Random Sampling** digunakan untuk mengambil sampel tanpa
pengembalian dan mengestimasi rata-rata populasi. Selanjutnya, metode
**Bootstrap** dilakukan melalui proses pengambilan sampel ulang dengan
pengembalian untuk memperoleh distribusi empiris estimasi. Kedua metode
dibandingkan berdasarkan bias, standard error, Relative Standard Error
(RSE), dan selang kepercayaan.

## Rumusan Masalah & Tujuan

1.  Bagaimana membangkitkan sampel acak dari data tingkat kemiskinan di
    wilayah Sumbagsel menggunakan metode Random Sampling?
2.  Bagaimana hasil estimasi rata-rata tingkat kemiskinan menggunakan
    metode Random Sampling?
3.  Bagaimana hasil estimasi tingkat kemiskinan menggunakan metode
    Bootstrap melalui proses resampling?
4.  Bagaimana perbandingan hasil estimasi rata-rata tingkat kemiskinan
    antara Random Sampling dan Bootstrap?
5.  Bagaimana kestabilan dan tingkat ketidakpastian estimasi yang
    diperoleh dari kedua metode?

Tujuan penelitian ini adalah membangkitkan sampel acak, mengestimasi
rata-rata tingkat kemiskinan dengan kedua metode, membandingkan hasil
estimasi, serta mengevaluasi kestabilan dan ketidakpastian hasil
menggunakan R.

## Data

-   **Sumber Data:** Badan Pusat Statistik (BPS), dataset Persentase
    Penduduk Miskin (P0) Menurut Provinsi dan Daerah Tahun 2025.
-   **Jenis Data:** Data sekunder kuantitatif.
-   **Wilayah Penelitian:** Sumatera Bagian Selatan (Sumbagsel).
-   **Provinsi:** Jambi, Sumatera Selatan, Bengkulu, Lampung, dan
    Kepulauan Bangka Belitung.
-   **Periode:** Semester 1 (Maret 2025) dan Semester 2 (September
    2025).
-   **Variabel Utama:** Persentase Penduduk Miskin (P0) Total Semester 2
    tahun 2025.
-   **Ukuran Populasi Skenario Utama:** N = 5 provinsi.
-   **Ukuran Sampel Skenario Utama:** n = 3 provinsi.
-   **Skenario Pengembangan:** Panel P0 perkotaan dan perdesaan pada dua
    semester, dengan N = 20 titik amatan dan n = 8.

## Metode Analisis

1.  **Pra-pemrosesan Data:** Membaca dataset BPS, mengonversi indikator
    kemiskinan menjadi numerik, serta memilih lima provinsi Sumbagsel.
2.  **Simple Random Sampling (SRS):** Mengambil sampel secara acak tanpa
    pengembalian menggunakan fungsi `sample()` di R.
3.  **Enumerasi Ruang Sampel:** Menghitung seluruh kemungkinan kombinasi
    sampel SRS, yaitu C(5,3) = 10 kombinasi.
4.  **Estimasi Rata-rata:** Menghitung rata-rata sampel, simpangan baku,
    dan standard error dengan *Finite Population Correction* (FPC) serta
    tanpa FPC.
5.  **Selang Kepercayaan SRS:** Membentuk selang kepercayaan 95%
    menggunakan distribusi-t Student.
6.  **Non-parametric Bootstrap:** Melakukan resampling dengan
    pengembalian dari sampel terpilih, dengan B = 1.000 dan B = 10.000
    replikasi.
7.  **Bootstrap Percentile:** Mengestimasi bias, standard error
    Bootstrap, dan selang kepercayaan 95% berdasarkan kuantil empiris
    2,5% dan 97,5%.
8.  **Evaluasi Kinerja:** Membandingkan estimasi, bias, SE, RSE, dan
    lebar selang kepercayaan untuk menilai kestabilan serta
    ketidakpastian kedua metode.

## Temuan Utama (Hasil)

-   **Rata-rata Tingkat Kemiskinan:** Rata-rata P0 Total Sumbagsel pada
    Semester 2 tahun 2025 sebesar **8,6100%**, masih di atas rata-rata
    nasional sebesar **8,2500%**.
-   **Perbedaan Antarprovinsi:** Bengkulu memiliki tingkat kemiskinan
    tertinggi di Sumbagsel sebesar **11,88%**, sedangkan Kepulauan
    Bangka Belitung terendah sebesar **4,77%**.
-   **Hasil SRS:** Enumerasi 10 kombinasi sampel menghasilkan nilai
    harapan rata-rata sampel sebesar **8,6100%**, sama dengan rata-rata
    populasi. Sampel tunggal dengan `set.seed(123)` menghasilkan
    estimasi rata-rata **7,1067%**.
-   **Hasil Bootstrap:** Pada B = 10.000 replikasi, estimasi rata-rata
    Bootstrap sebesar **7,0989%**, dengan bias empiris **-0,0077%**
    terhadap rata-rata sampel dan SE Bootstrap **1,1591%**.
-   **Perbandingan Ketidakpastian:** Pada sampel utama n = 3, selang
    kepercayaan Bootstrap Percentile memiliki lebar **4,89%**, sedangkan
    selang SRS lebih lebar, yaitu **7,71% dengan FPC** dan **12,18%
    tanpa FPC**.
-   **Skenario Panel Kota--Desa:** Pada N = 20 dan n = 8, estimasi SRS
    sebesar **8,6288%** dan Bootstrap sebesar **8,6582%**. Lebar selang
    kepercayaan kedua metode hampir sama, sekitar **3,24%**.
-   **Kesimpulan Perbandingan:** SRS memiliki sifat tak bias secara
    teoretis pada penarikan sampel berulang, sedangkan Bootstrap
    membantu membentuk distribusi empiris estimasi dan memberikan selang
    kepercayaan yang lebih terkendali pada sampel kecil.

## Struktur Repositori

Struktur repositori dapat disesuaikan dengan berkas yang digunakan dalam
proyek:

-   `data/` : Berisi dataset Persentase Penduduk Miskin (P0) dari BPS.
-   `R/` atau `script/` : Berisi source code R untuk pra-pemrosesan
    data, Random Sampling, Bootstrap, dan perhitungan statistik.
-   `laporan/` : Berisi dokumen laporan tugas besar.
-   `README.md` : Dokumentasi proyek dan petunjuk penggunaan.

## Cara Menjalankan Script

Berikut langkah untuk menjalankan analisis menggunakan RStudio.

### 1. Unduh repositori

Clone repositori dari GitHub, kemudian masuk ke folder proyek:

```bash
git clone <URL_REPOSITORI>
cd <NAMA_FOLDER_REPOSITORI>
```

Ganti `<URL_REPOSITORI>` dengan alamat repositori Kelompok 8 dan `<NAMA_FOLDER_REPOSITORI>` dengan nama folder hasil clone.

### 2. Buka proyek di RStudio

Buka folder repositori melalui RStudio. Jika tersedia file proyek `.Rproj`, buka file tersebut agar working directory otomatis mengarah ke folder proyek.

### 3. Siapkan dataset

Pastikan file dataset BPS **Persentase Penduduk Miskin (P0) Menurut Provinsi dan Daerah Tahun 2025** sudah berada di folder yang sesuai dengan path pada script. Script menggunakan pembacaan CSV dengan melewati lima baris awal judul tabel BPS (`skip = 5`) dan kemudian melakukan penamaan serta konversi kolom indikator ke numerik.

Jika lokasi dataset berbeda, sesuaikan path pada bagian pembacaan data di script `codeR_1_RA.R`.

### 4. Jalankan script utama

Buka file `codeR_1_RA.R` di RStudio, lalu jalankan seluruh script dengan tombol **Source** atau gunakan `Ctrl + Shift + Enter`.

Script menjalankan tahapan pengolahan data, pemilihan lima provinsi Sumbagsel, pembangkitan sampel acak SRS, enumerasi kombinasi sampel, dan resampling Bootstrap. Pengaturan `set.seed(123)` digunakan agar hasil pembangkitan bilangan acak dapat direplikasi.

### 5. Periksa hasil analisis

Perhatikan output yang dihasilkan pada Console dan/atau file hasil yang ditentukan dalam script, meliputi:

- Sampel provinsi yang terpilih melalui SRS.
- Estimasi rata-rata dan simpangan baku sampel.
- Standard Error dengan FPC dan tanpa FPC.
- Hasil enumerasi seluruh 10 kombinasi SRS.
- Estimasi, bias, dan standard error Bootstrap.
- Selang kepercayaan 95% serta perbandingan ketidakpastian kedua metode.

### 6. Jalankan skenario panel kota–desa

Skenario pengembangan menggunakan 20 titik amatan yang menggabungkan data perkotaan dan perdesaan pada Semester 1 dan Semester 2 tahun 2025. Jalankan bagian panel dalam script untuk memperoleh estimasi SRS dan Bootstrap pada ukuran sampel `n = 8`.

## Anggota Kelompok 8 (Kelas RA)
1. Sherena Florencia (124450028)
2. Difanya Husakina (124450043)
3. Indah Julia Mawar Pratiwi (124450055)
4. Faiza Try Anjani (124450075)
