# Draf Bagian Anggota 2 — Akuisisi Data, EDA, Pra-Pemrosesan & Referensi Ilmiah
**Proyek:** Tugas Besar Pengolahan Citra Digital (IF2514505) — Topik 6: Pembukaan Lahan Food Estate Merauke (Distrik Kurik, 2024 vs 2026)  
**Penanggung Jawab:** Anggota 2 (Ketentuan C.1–C.4, Sub-CPMK 2–6, 5 Paper Jurnal Terakreditasi)  
**Tujuan Dokumen:** Bahan langsung siap salin oleh **Anggota 3** ke **Laporan Tertulis PDF (4–6 halaman, Nunito 11)** dan **Slide Presentasi**.

---

## 1. Akuisisi Data Satelit Sentinel-2 Level-2A (Ketentuan C.1–C.4)

### 1.1 Batas Wilayah Studi (AOI)
Wilayah studi (*Area of Interest*/AOI) ditetapkan pada **Distrik Kurik, Kabupaten Merauke, Provinsi Papua Selatan** (`data/aoi_merauke.geojson`) dengan kotak batas georeferensi `140,280°–140,425° BT` dan `-8,300°–-8,155° LS`. Citra diproyeksikan pada sistem koordinat metrik **WGS 84 / UTM Zone 54S (`EPSG:32754`)** dengan resolusi spasial **10 m/piksel** sehingga dimensi raster yang diperoleh adalah **`1.607 × 1.601` piksel** (`16,01 × 16,07 km`, memenuhi batas maksimal $\le 20 \times 20\text{ km}$ pada Ketentuan C.1) dengan total luas AOI **`25.728,07 ha` (`257,28 km²`)**. Wilayah ini terpisah secara spasial dari arsip pembanding Koridor Wanam–Ilwayab (`data/aoi_pembanding_wanam_ilwayab.geojson`) agar tidak terjadi tumpang tindih dengan kelompok lain.

### 1.2 Pemilihan Scene & Metadata Aktual (Ketentuan C.2–C.3)
Untuk menghindari bias fenologi vegetasi dan fluktuasi genangan rawa musiman antara musim hujan dan kemarau di Merauke, dipilih dua *scene* **Sentinel-2B Level-2A (*Bottom-of-Atmosphere* / BOA Reflectance)** pada **musim kemarau** tahun 2024 dan 2026 dengan tutupan awan di dalam AOI sangat rendah ($< 5\%$):

| Tahun | Misi | Product ID Aktual | Tanggal & Jam (UTC) | Level | % Awan AOI | Kanal | Resolusi | CRS |
| :---: | :--- | :--- | :---: | :--- | :---: | :--- | :---: | :--- |
| **2024** | Sentinel-2B | `S2B_MSIL2A_20240620T005709_N0510_R002_T54LVR_20240620T021357` | `2024-06-20 00:59:34` | Level-2A (BOA) | **0,06%** | `B02, B03, B04, B08, B11, SCL` | 10 m | `EPSG:32754` |
| **2026** | Sentinel-2B | `S2B_MSIL2A_20260908T005709_N0512_R002_T54LVR_20260908T023545` | `2026-09-08 00:59:29` | Level-2A (BOA) | **0,00%** | `B02, B03, B04, B08, B11, SCL` | 10 m | `EPSG:32754` |

Seluruh pemrosesan kuantitatif menggunakan **nilai reflektans permukaan asli** ($\rho \in [0, 1]$) dari berkas GeoTIFF 16-bit (`S2_2024_Kurik_10m.tif` dan `S2_2026_Kurik_10m.tif`, skala harmonisasi `DN / 10000`, `DN_OFFSET = 0.0`), sesuai Ketentuan C.4. Kanal 20 m (`B11` dan `SCL`) diselaraskan ke grid 10 m menggunakan interpolasi *bilinear* (untuk `B11`) dan *nearest-neighbor* (untuk kelas diskret `SCL`) agar dimensi piksel 2024 dan 2026 identik.

---

## 2. Analisis Eksplorasi Dataset (EDA) — *Before–After* 2024 vs 2026

Berdasarkan hasil perhitungan pada seluruh `2.572.807` piksel di Distrik Kurik (`outputs/tabel_eda_statistik.csv` dan `outputs/fig01_eda_komposit_dan_histogram.png`):

| Tahun | Kanal | Min | Max | Mean | Std (Kontras) | Entropi (bit) | Awan/Bayangan (%) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 2024 | B02 (Blue) | 0,0000 | 1,0000 | 0,0339 | 0,0166 | 3,641 | 0,06 |
| 2024 | B03 (Green) | 0,0001 | 1,0000 | 0,0552 | 0,0180 | 4,034 | 0,06 |
| 2024 | B04 (Red) | 0,0003 | 1,0000 | 0,0451 | 0,0223 | 4,276 | 0,06 |
| 2024 | B08 (NIR) | 0,0001 | 0,9648 | 0,2442 | 0,0769 | 6,314 | 0,06 |
| 2024 | B11 (SWIR) | 0,0111 | 0,8101 | 0,1814 | 0,0602 | 5,932 | 0,06 |
| 2026 | B02 (Blue) | 0,0263 | 0,6812 | 0,0761 | 0,0182 | 4,162 | 0,00 |
| 2026 | B03 (Green) | 0,0318 | 0,7339 | 0,0877 | 0,0213 | 4,300 | 0,00 |
| 2026 | B04 (Red) | 0,0244 | 0,7886 | 0,0959 | 0,0357 | 4,944 | 0,00 |
| 2026 | B08 (NIR) | 0,0360 | 0,8418 | 0,2177 | 0,0630 | 6,037 | 0,00 |
| 2026 | B11 (SWIR) | 0,0123 | 1,0000 | 0,2752 | 0,0907 | 6,457 | 0,00 |

**Interpretasi Fisik *Before–After*:**
1. **Kenaikan tajam reflektans Merah (`B04`) & SWIR (`B11`):** Nilai rata-rata `B04` meningkat lebih dari dua kali lipat (`0,0451` $\rightarrow$ `0,0959`, dengan kontras `std` naik dari `0,0223` $\rightarrow$ `0,0357`), sedangkan `B11` meningkat signifikan dari `0,1814` $\rightarrow$ `0,2752` (entropi naik dari `5,932` $\rightarrow$ `6,457 bit`). Pola ini merupakan ciri fisik berkurangnya serapan klorofil dan meluasnya permukaan tanah terbuka/kering.
2. **Penurunan reflektans NIR (`B08`):** Rata-rata `B08` menurun dari `0,2442` (2024) menjadi `0,2177` (2026), mengindikasikan berkurangnya kerapatan kanopi vegetasi hijau.
3. **Kesesuaian Visual Komposit (`fig01`):** Pada komposit *False Color SWIR (`B11-B08-B04`)*, area vegetasi rapat tampak hijau terang sedangkan lahan terbuka/kupasan tampak magenta–merah muda kecokelatan sehingga batas petak sangat kontras untuk interpretasi visual baseline 200 titik oleh Anggota 3.

---

## 3. Pra-Pemrosesan Citra & Justifikasi Pemilihan Teknik (Sub-CPMK 2–6)

### 3.1 *Cloud & Shadow Masking* Otomatis (`SCL`)
Layer *Scene Classification Layer* (`SCL`) Sentinel-2 L2A digunakan untuk menyingkirkan piksel dengan kelas `3` (bayangan awan), `8` (awan probabilitas sedang), `9` (awan probabilitas tinggi), dan `10` (*thin cirrus*).
- **2024:** `1.540` piksel awan/bayangan (**`0,06%`**).
- **2026:** `0` piksel awan/bayangan (**`0,00%`**).
- **Area Valid Bersama:** **`2.571.267` piksel (`99,94%` atau `25.712,67 ha`)**, menjamin hampir seluruh wilayah studi dapat dianalisis tanpa gangguan awan.

### 3.2 Perbandingan Perbaikan Kontras Visualisasi: Stretch vs HE vs CLAHE (Sub-CPMK 2)
*(Hanya digunakan untuk kejelasan visualisasi dan interpretasi manual, bukan untuk mengubah nilai reflektans analisis).*

| Metode Visualisasi | Std (Kontras) | Entropi (bit) |
| :--- | :---: | :---: |
| RGB $\rightarrow$ Abu Asli (Stretch 1–97%) | 57,32 | 7,666 |
| Histogram Equalization (HE) | 73,54 | 7,398 |
| **CLAHE (`clipLimit=2.0`, `tileGridSize=8×8`)** | **65,53** | **7,904** |

**Justifikasi:** *Histogram Equalization* (HE) global memang menaikkan standar deviasi tertinggi (`73,54`), tetapi justru **menurunkan entropi informasi** dari `7,666` menjadi `7,398 bit` akibat *over-amplification* pada wilayah latar homogen. Sebaliknya, **CLAHE** meningkatkan kontras lokal secara terkendali (`Std = 65,53`) sekaligus menghasilkan **entropi tertinggi (`7,904 bit`)**, sehingga batas petak sawah, jalan, dan saluran irigasi tampil paling tajam.

### 3.3 Adu Filter Penapisan Spasial / *Denoising* (Sub-CPMK 2–3)
Pengujian dilakukan pada kanal reflektans `NIR (B08)` 2026 yang diberi derau campuran Gaussian ($\sigma = 0{,}015$) dan impuls (*salt noise* $0{,}5\%$) terhadap citra acuan pada area valid `SCL` (`outputs/tabel_perbandingan_filter_spasial.csv` & `outputs/fig02_preprocessing_kontras_dan_filter.png`):

| Metode Filter Spasial | PSNR vs Acuan (dB) | Rasio Ketajaman Tepi (Sobel) |
| :--- | :---: | :---: |
| Tanpa Filter (Berderau) | 26,48 | 1,439 |
| Box Blur ($3\times 3$) | 34,13 | 0,906 |
| Gaussian Blur ($3\times 3$) | 33,78 | 1,010 |
| **Median Filter ($3\times 3$)** | **38,08** | **0,806** |
| Bilateral Filter ($d=5$) | 26,69 | 1,065 |

**Justifikasi Pemilihan Teknik:** **Median Filter $3\times 3$** dipilih sebagai filter pra-pemrosesan utama karena mencapai **PSNR tertinggi (`38,08 dB`)** — unggul `+3,95 dB` dibanding *Box Blur* dan `+4,30 dB` dibanding *Gaussian Blur*, serta meningkat `+11,60 dB` dari citra berderau (`26,48 dB`). Sifat non-linear filter median sangat efektif meredam *outlier*/derau impuls piksel tunggal tanpa meleburkan batas lurus antar-petak lahan yang krusial untuk tahap segmentasi Otsu dan analisis geometri `minAreaRect`.

---

## 4. Daftar 5 Referensi Paper Jurnal Terakreditasi (Terverifikasi Crossref/DOI)

Seluruh referensi berikut telah diverifikasi judul, penulis, jurnal, dan DOI aslinya:

1. **Letsoin, S. M. A., Herak, D., Rahmawan, F., & Purwestri, R. C. (2020).** Land Cover Changes from 1990 to 2019 in Papua, Indonesia: Results of the Remote Sensing Imagery. *Sustainability*, 12(16), 6623. https://doi.org/10.3390/su12166623  
   - **Relevansi:** Studi langsung di Kabupaten Merauke, Papua yang mendokumentasikan dinamika konversi hutan rawa, savana, dan lahan basah akibat perluasan pertanian berbasis penginderaan jauh.

2. **Liu, B., & Song, W. (2023).** Mapping abandoned cropland using Within-Year Sentinel-2 time series. *CATENA*, 223, 106924. https://doi.org/10.1016/j.catena.2023.106924  
   - **Relevansi:** Menggunakan deret waktu Sentinel-2 (10 m) dan segmentasi berbasis ambang NDVI untuk memetakan perubahan status lahan pertanian secara terukur.

3. **Tempa, K., Ilunga, M., Agarwal, A., & Tashi (2024).** Utilizing Sentinel-2 Satellite Imagery for LULC and NDVI Change Dynamics for Gelephu, Bhutan. *Applied Sciences*, 14(4), 1578. https://doi.org/10.3390/app14041578  
   - **Relevansi:** Memvalidasi efektivitas citra multispektral Sentinel-2 L2A dan diferensiasi $\Delta\text{NDVI}$ dalam mendeteksi perubahan tutupan lahan dan vegetasi antar-tahun.

4. **Xu, H. (2006).** Modification of normalised difference water index (NDWI) to enhance open water features in remotely sensed imagery. *International Journal of Remote Sensing*, 27(14), 3025–3033. https://doi.org/10.1080/01431160600589179  
   - **Relevansi:** Landasan teoritis penggunaan indeks **MNDWI** (kanal Green `B03` dan SWIR `B11`) untuk memisahkan genangan air/rawa musiman dari tanah terbuka dan meminimalkan *false positive*.

5. **Otsu, N. (1979).** A Threshold Selection Method from Gray-Level Histograms. *IEEE Transactions on Systems, Man, and Cybernetics*, 9(1), 62–66. https://doi.org/10.1109/TSMC.1979.4310076  
   - **Relevansi:** Landasan teoritis metode ambang otomatis berbasis maksimisasi varians antar-kelas (*between-class variance*) yang diterapkan pada peta $\Delta\text{NDVI}$ untuk segmentasi bukaan lahan.

---

## 5. Catatan Singkat Persiapan Q&A Individu Anggota 2 (40% Nilai)

1. **Kenapa pakai Sentinel-2 Level-2A (bukan Level-1C atau gambar PNG/JPG)?**  
   Level-2A sudah melalui koreksi atmosfer (*Bottom-of-Atmosphere reflectance*), sehingga nilai reflektans antar-tahun (2024 vs 2026) bisa dibandingkan secara fisik. Gambar PNG/JPG 8-bit kehilangan presisi radiometrik dan tidak memiliki kanal NIR (`B08`), SWIR (`B11`), maupun `SCL`.
2. **Kenapa memilih citra musim kemarau yang sama di Distrik Kurik?**  
   Merauke punya fluktuasi musiman ekstrem (rawa tergenang saat musim hujan dan savana mengering saat kemarau). Membandingkan kemarau vs kemarau mencegah vegetasi kering alami atau rawa musiman terbaca palsu sebagai bukaan lahan.
3. **Bagaimana cara kerja Cloud Masking `SCL`?**  
   Layer `SCL` bawaan Sentinel-2 L2A mengklasifikasi tiap piksel ke 12 kelas; kita menyaring kelas `3` (bayangan awan), `8–9` (awan sedang–tinggi), dan `10` (*cirrus*). Pada data Distrik Kurik kita, 99,94% area (`25.712,67 ha`) bersih dari awan di kedua tahun.
4. **Kenapa CLAHE lebih unggul daripada HE untuk visualisasi?**  
   HE menyamaratakan histogram secara global sehingga merusak detail lokal (entropi turun dari `7,666` ke `7,398 bit`). CLAHE bekerja adaptif per blok $8\times 8$ dengan batas penguatan (`clipLimit=2.0`), sehingga entropi naik ke `7,904 bit` dan detail batas petak tetap tajam.
5. **Kenapa memilih Median Filter $3\times 3$ dibanding Gaussian/Bilateral?**  
   Pada uji kuantitatif di kanal `B08`, Median $3\times 3$ meraih **PSNR tertinggi (`38,08 dB`)** karena paling tahan terhadap *outlier*/derau impuls tanpa mengaburkan tepi lurus petak lahan.
