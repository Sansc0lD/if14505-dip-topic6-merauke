# Tubes Pengolahan Citra Digital (IF2514505) — Topik 6: Pembukaan Lahan Food Estate Merauke — Distrik Kurik (2024 vs 2026)

Repository resmi proyek Ujian Akhir Semester mata kuliah **Pengolahan Citra Digital (3 SKS)**, Program Studi Informatika, Institut Teknologi Kalimantan (Semester Gasal 2026/2027).

---

## 1. Rumusan Masalah & Pertanyaan Terukur
1. **Luas Bukaan Lahan:** Berapa total hektare ($\text{ha}$) lahan vegetasi yang dibuka di dalam AOI **Distrik Kurik, Kabupaten Merauke** antara 2024 dan 2026 (`0,01 ha` per piksel $10\times 10\text{ m}$)?
2. **Jumlah & Sebaran Petak:** Berapa jumlah petak/komponen terpisah ($\ge 1{,}0\text{ ha}$) yang terbentuk serta bagaimana sebaran luas dan kelilingnya?
3. **Klasifikasi Bentuk Geometris:** Berapa persen luasan bukaan lahan yang memiliki bentuk **petak beraturan/terencana** (*food estate*) dibanding **koridor jalan/kanal** dan **klaster gabungan/tidak beraturan**, diukur menggunakan *Oriented Rectangularity* (`cv2.minAreaRect`), *Compactness*, *Solidity*, dan *Aspect Ratio*?

---

## 2. Wilayah Studi (AOI) & Pembagian Tugas Tim (3 Anggota)

### Batas Wilayah Studi (Sesuai Aturan Tema & Ketentuan Akuisisi)
- **AOI Utama (Proyek ini):** `data/aoi_merauke.geojson` — **Distrik Kurik, Kabupaten Merauke** (`140.280°–140.425° BT`, `-8.300°–-8.155° LS`, `16,01 × 16,07 km`, CRS `EPSG:32754`).
- **Arsip Pembanding Non-Tumpang-Tindih:** `data/aoi_pembanding_wanam_ilwayab.geojson` — Koridor Wanam–Ilwayab (`140.000°–140.145° BT`, `-7.900°–-7.755° LS`).

### Pembagian Tugas Tim (3 Anggota, Selaras 7 Tahap Pipeline & Luaran PPTX 2026/2027)
Rincian lengkap tugas, alur **paralel–linear**, dan checklist rubrik tersedia di **[PLAN_KERJA.md](PLAN_KERJA.md)**.

| Anggota | Rincian Tugas Utama | Tahap Pipeline & Deliverable |
| :--- | :--- | :--- |
| **Anggota 1** | Pemrosesan & segmentasi dua metode (`Otsu ΔNDVI` vs `Otsu SWIR/BSI + Non-Rawa`, dengan **Otsu ditulis dari definisi** & dicocokkan ke `skimage`), uji sensitivitas morfologi, fitur bentuk (`minAreaRect`), kontur + **Kode Rantai Freeman dari definisi** & dicocokkan ke `cv2.arcLength`, peta berlegenda + skala + atribusi, evaluasi 200 titik + **Model ML (*Spatial Block Split 4 Kuadran*)**, penelusuran galat & kasus gagal, demo interaktif opsional, serta integrasi akhir Git | **Bagian 5–7, 8.2, 9–10** (**Tahap 4–7 & Poin Tambahan ML**) |
| **Anggota 2** | Akuisisi citra asli Sentinel-2 L2A **Distrik Kurik** (2024 & 2026), berkas AOI (`aoi_merauke.geojson`) & tabel scene (`metadata_scenes.csv`), eksplorasi dataset (statistik, histogram, RGB & SWIR), prapemrosesan (*cloud masking `SCL`*, CLAHE vs HE, adu filter spasial PSNR), serta 5 paper referensi gaya Harvard | **Bagian 1–4** (**Tahap 1–3**, `docs/draf_anggota2_metodologi_dan_referensi.md`) |
| **Anggota 3** | Pelabelan manual **200 titik kebenaran dasar** (`baseline_200_titik.csv`) + cara pembuatan & keterbatasan, audit atribusi seluruh gambar, penyusunan **Laporan Teknis (maks. 15 halaman, pustaka gaya Harvard, lampiran tabel scene, log kontribusi & pengungkapan alat bantu AI)**, **Slide Presentasi Akhir**, finalisasi `README.md` & Google Drive | **Bagian 8.1** (Ketentuan C.5–C.7), Laporan Teknis, Slide & Drive |

---

## 3. Struktur Folder & Berkas Proyek
```text
if14505-dip-topic6-merauke/
├── Pipeline_Topik6_FoodEstate_Merauke.ipynb       # Notebook utama (Tahap 1-7, Verifikasi 2 Algoritma Inti, ML Spatial Split)
├── PLAN_KERJA.md                                  # Rencana kerja paralel-linear, jadwal & checklist rubrik 2026/2027
├── README.md
├── .gitignore
├── docs/
│   └── draf_anggota2_metodologi_dan_referensi.md  # Draf Akuisisi, EDA, Prapemrosesan & 5 Paper Jurnal
├── data/
│   ├── aoi_merauke.geojson                        # Batas georeferensi AOI Utama (Distrik Kurik, Merauke)
│   ├── aoi_pembanding_wanam_ilwayab.geojson       # Arsip batas wilayah pembanding (Wanam-Ilwayab)
│   ├── metadata_scenes.csv                        # Tabel informasi scene Sentinel-2 Kurik (Ketentuan C.3)
│   └── baseline_200_titik.csv                     # 200 titik kebenaran dasar manual (100 positif, 100 negatif)
└── outputs/
    ├── fig01_eda_komposit_dan_histogram.png
    ├── fig02_preprocessing_kontras_dan_filter.png
    ├── fig03_peta_indeks_ndvi_ndwi.png
    ├── fig04_segmentasi_otsu_dan_morfologi.png
    ├── fig05_representasi_kontur_dan_bentuk.png   # Peta hasil berlegenda, skala (2 km), arah Utara & atribusi
    ├── fig06_evaluasi_baseline_dan_ml.png         # Confusion Matrix & Perbandingan Metrik (Spatial Block Split)
    ├── fig07_pratinjau_ui_bonus.png               # Pratinjau demo interaktif opsional (Bagian 10)
    ├── handoff_{rgb,swir}_{2024,2026}_kurik.png   # Citra handoff resolusi penuh untuk interpretasi baseline
    ├── tabel_eda_statistik.csv
    ├── tabel_perbandingan_filter_spasial.csv
    ├── tabel_uji_sensitivitas_parameter.csv
    ├── tabel_fitur_petak_merauke.csv
    ├── tabel_ringkasan_bentuk_petak.csv
    └── tabel_evaluasi_komparasi_ml.csv
```

---

## 4. Dokumentasi Scene Sentinel-2 L2A — Distrik Kurik (Aktual, Ketentuan C.3)
Tersimpan di `data/metadata_scenes.csv` (diekspor via STAC Copernicus / AWS Earth Search, `DN_OFFSET = 0.0`):

| Tahun | Misi | Product ID Aktual | Tanggal & Jam (UTC) | Level | % Awan AOI | Kanal | Resolusi | CRS |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2024 | Sentinel-2B | `S2B_MSIL2A_20240620T005709_N0510_R002_T54LVR_20240620T021357` | `2024-06-20 00:59:34` | Level-2A | `0.06%` | `B02,B03,B04,B08,B11,SCL` | 10 m | `EPSG:32754` |
| 2026 | Sentinel-2B | `S2B_MSIL2A_20260908T005709_N0512_R002_T54LVR_20260908T023545` | `2026-09-08 00:59:29` | Level-2A | `0.00%` | `B02,B03,B04,B08,B11,SCL` | 10 m | `EPSG:32754` |

---

## 5. Reprodusibilitas: Cara Menjalankan, Versi Pustaka & Benih Acak (Slide 17)

### A. Versi Pustaka & Benih Acak (*Random Seed*)
Eksekusi terverifikasi pada environment berikut dengan **benih acak terkunci `SEED_ACAK = 2026`**:
- `Python`: `3.13.7`
- `NumPy`: `2.3.3`
- `OpenCV`: `5.0.0`
- `Pandas`: `2.3.3`
- `Matplotlib`: `3.10.6`
- `Scikit-learn`: `1.8.0`
- `Rasterio`: `1.5.2`
- `Scikit-image`: `0.26.0`

### B. Cara Menjalankan di Lokal maupun Google Colab
1. **Siapkan data GeoTIFF asli:** Letakkan `S2_2024_Kurik_10m.tif` dan `S2_2026_Kurik_10m.tif` (tautan Drive di Bagian 7) ke folder `data/` (lokal atau `MyDrive/if14505-dip-topic6-merauke/data/`).
2. **Di Google Colab:** Buka `Pipeline_Topik6_FoodEstate_Merauke.ipynb`, aktifkan `!pip install -q rasterio` pada Sel 2, ubah `PAKAI_DRIVE = True` jika memakai Google Drive, lalu jalankan *Run All* (`DN_OFFSET = 0.0` untuk produk harmonized STAC/GEE).
3. *(Opsional demo presentasi)*: Pasang `gradio` lalu ubah `LAUNCH_GRADIO = True` pada Sel 27.

---

## 6. Ringkasan Hasil Kalibrasi Data Asli (Mode `geotiff`, `1.607 × 1.601 px = 25.728,07 ha`)
- **Verifikasi $\ge 2$ Algoritma Inti dari Definisi vs Pustaka:**
  - *Otsu manual* vs `skimage.filters.threshold_otsu`: `0,34359` vs `0,34359` ($\Delta\text{NDVI}$) dan `0,29623` vs `0,29623` ($\text{B11}_{2026}$), **selisih `0,0`**.
  - *Kode Rantai Freeman 8-arah manual* vs `cv2.arcLength` (Petak ID #214, `49,79 ha`): `3.867,18 m` vs `3.867,18 m`, **selisih `0,0000%`**.
- **Total Luas Lahan Terbuka ($\ge 1{,}0\text{ ha}$):** `5.963,69 ha` pada `257` komponen terhubung (`99,94%` / `25.712,67 ha` area bersih `SCL`).
- **Penyaringan Rawa & Savana Kering Musiman:** Kombinasi Otsu `B11` (`0,280`), Multi-Otsu `BSI` (`0,1235`), $\Delta\text{NDBI} > 0{,}12$, serta aturan non-rawa ($\text{NDVI}_{2024} > 0{,}35 \land \text{NDWI}_{2024} < 0{,}05 \land \text{MNDWI}_{2026} < 0{,}00$) menyaring **`2.529,62 ha`** kandidat palsu dari `Otsu ΔNDVI` (`9.553,81 ha`).
- **Klasifikasi Bentuk Geometris (`outputs/tabel_ringkasan_bentuk_petak.csv`):**
  - `Petak Terencana (Food Estate)`: `147` petak mandiri — `439,65 ha` (**`7,37%`**), rata-rata *Oriented Rectangularity* `0,831`.
  - `Koridor Jalan/Kanal`: `1` koridor — `3,78 ha` (**`0,06%`**), *Oriented Rectangularity* `0,785`.
  - `Klaster Gabungan / Tidak Beraturan`: `109` komponen — `5.520,26 ha` (**`92,56%`**).
- **Evaluasi Baseline (`n = 200`) & Poin Tambahan Model ML (Pembagian 4 Blok Wilayah, `outputs/tabel_evaluasi_komparasi_ml.csv`):**
  - *Otsu $\Delta\text{NDVI}$ Saja (Naif)*: `Accuracy = 0,6850`, `Precision = 0,6832`, `Recall = 0,6900`, `F1 = 0,6866`, `IoU = 0,5227`.
  - **Pipeline PCD Utama (Terkalibrasi):** **`Accuracy = 0,8100`**, **`Precision = 0,8605`**, `Recall = 0,7400`, **`F1 = 0,7957`**, **`IoU = 0,6607`**.
  - *[Model ML] K-Means ($K=3$, SWIR/BSI)*: `Accuracy = 0,7450`, `Precision = 0,7168`, `Recall = 0,8100`, `F1 = 0,7606`, `IoU = 0,6136`.
  - *[Model ML] Random Forest (4-Blok Wilayah `GroupKFold`)*: `Accuracy = 0,7650`, `Precision = 0,7624`, `Recall = 0,7700`, `F1 = 0,7662`, `IoU = 0,6210`.

---

## 7. Atribusi Citra, Etika Akademik & Tautan Data
- Setiap citra Sentinel-2 mencantumkan atribusi wajib: `"Contains modified Copernicus Sentinel data 2026"`.
- **Sitasi & Pengungkapan Alat Bantu AI:** Laporan teknis memakai pustaka **gaya Harvard** serta melampirkan rincian penggunaan alat bantu AI (alat, tujuan, dan bagian yang dibantu) sesuai ketentuan akademik.
- **Tautan Data GeoTIFF & Folder Drive Pengumpulan:** *(Tempelkan link Google Drive kelompok di sini setelah seluruh berkas Laporan Teknis dan Slide diunggah).*
