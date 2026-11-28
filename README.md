# Tubes Pengolahan Citra Digital (IF2514505) — Topik 6: Pembukaan Lahan Food Estate Merauke — Distrik Kurik (2024 vs 2026)

Repository resmi proyek Ujian Akhir Semester mata kuliah **Pengolahan Citra Digital (3 SKS)**, Program Studi Informatika, Institut Teknologi Kalimantan (Semester Gasal 2026/2027).

---

## 1. Rumusan Masalah & Pertanyaan Terukur
1. **Luas Bukaan Lahan:** Berapa total hektare ($\text{ha}$) lahan vegetasi yang dibuka di dalam AOI **Distrik Kurik, Kabupaten Merauke** antara musim kemarau 2024 dan musim kemarau 2026?
2. **Jumlah & Sebaran Petak:** Berapa jumlah petak/bercak terpisah ($\ge 0{,}5\text{ ha}$) yang terbentuk serta bagaimana sebaran luas dan kelilingnya?
3. **Klasifikasi Bentuk Geometris:** Berapa persen luasan bukaan lahan yang memiliki bentuk **petak beraturan/terencana** (*food estate*) dibanding **koridor jalan/kanal** dan **perubahan alami**, diukur menggunakan *Oriented Rectangularity* (`cv2.minAreaRect`), *Compactness*, *Solidity*, dan *Aspect Ratio*?

---

## 2. Wilayah Studi (AOI) & Pembagian Tugas Tim (3 Anggota)

### Batas Wilayah Studi (Sesuai Aturan B.1 & C.1 Brief)
- **AOI Utama (Proyek ini):** `data/aoi_merauke.geojson` — **Distrik Kurik, Kabupaten Merauke** (`140.280°–140.425° BT`, `-8.300°–-8.155° LS`, $\le 20 \times 20\text{ km}$, CRS `EPSG:32754`, Kemarau 2024 vs Kemarau 2026).
- **Arsip Pembanding Non-Tumpang-Tindih:** `data/aoi_pembanding_wanam_ilwayab.geojson` — Koridor Wanam–Ilwayab (`140.000°–140.145° BT`, `-7.900°–-7.755° LS`), disimpan sebagai arsip batas wilayah pembanding agar tidak tumpang tindih dengan kelompok lain pada Topik 6.

### Pembagian Tugas Tim (3 Anggota, Alokasi ~15 Jam/Orang)
Rincian lengkap tugas, jadwal 9 hari, dan alur **paralel–linear anti-blocker** tersedia di **[PLAN_KERJA.md](PLAN_KERJA.md)**.

| Anggota | Rincian Tugas Utama | Bagian Notebook & Deliverable |
| :--- | :--- | :--- |
| **Anggota 1** | Kalibrasi GeoTIFF asli Kurik, komputasi indeks (`NDVI`, `NDWI`, `MNDWI`, $\Delta\text{NDVI}$), segmentasi Otsu + eliminasi rawa/sawah tergenang, morfologi *Open–Close*, pelabelan komponen & fitur geometri (`minAreaRect`), representasi kontur & *Freeman Chain Code*, evaluasi 200 titik baseline + Bonus ML (*K-Means & Random Forest*) + Bonus UI (*Gradio*), integrasi akhir GitHub | **Bagian 5–7, 8.2, 9–10** (**Sub-CPMK 7–9**, Bonus ML & UI) |
| **Anggota 2** | Akuisisi citra Sentinel-2 L2A asli Distrik Kurik (GEE / Copernicus Browser), verifikasi `aoi_merauke.geojson` & pengisian `metadata_scenes.csv` asli, eksekusi + analisis EDA & Pra-pemrosesan (*cloud masking `SCL`*, CLAHE vs HE, adu filter spasial PSNR), pencarian 3–5 paper referensi terakreditasi, draf metodologi data | **Bagian 1–4** (Ketentuan C.1–C.4, **Sub-CPMK 2–6**, 3–5 paper) |
| **Anggota 3** | Pelabelan manual **200 titik baseline** (`baseline_200_titik.csv`) + cara pembuatan & keterbatasan, audit atribusi wajib seluruh gambar (`Contains modified Copernicus Sentinel data 2026`), penyusunan **Laporan Tertulis PDF (4–6 halaman, Nunito 11, spasi 1)** & **Slide Presentasi**, finalisasi `README.md` & pengelolaan Google Drive pengumpulan | **Bagian 8.1** (Ketentuan C.5–C.7), Laporan PDF, Slide & Drive |

### Ringkasan Alur Paralel & Linear (Anti-Blocker)
1. **Fase 1 — Paralel (28–29 Nov):** Anggota 2 mengekspor GeoTIFF asli Kurik + `metadata_scenes.csv`; bersamaan Anggota 1 menyiapkan Colab (`rasterio`, `gradio`) & kalibrasi; Anggota 3 menyiapkan template Laporan PDF (Nunito 11), kerangka Slide, dan menulis Bab Latar Belakang.
2. **Handoff 1 $\rightarrow$ Fase 2 (30 Nov – 1 Des):** Begitu `.tif` asli masuk Drive, Anggota 2 langsung menjalankan Bagian 1–3 untuk mengirim citra **RGB & SWIR** ke Anggota 3 (**Handoff 2**) agar digitasi 200 titik langsung berjalan, sementara Anggota 1 mengkalibrasi Bagian 5–7 dan Anggota 2 menyelesaikan Bagian 4 + 3–5 paper.
3. **Handoff 3 $\rightarrow$ Fase 3–4 (2–7 Des):** Anggota 3 menyerahkan `baseline_200_titik.csv` ke Anggota 1 untuk Bagian 8–10; seluruh grafik `fig01–fig07` & angka final masuk ke Laporan PDF, Slide, `README.md`, Google Drive, lalu gladi resik presentasi & Q&A individu.

---

## 3. Struktur Folder & Berkas Proyek
```text
if14505-dip-topic6-merauke/
├── Pipeline_Topik6_FoodEstate_Merauke.ipynb       # Notebook pipeline end-to-end + Bonus ML & Bonus UI Gradio
├── PLAN_KERJA.md                                  # Rencana kerja 9 hari, alur paralel-linear & checklist rubrik
├── README.md
├── .gitignore
├── data/
│   ├── aoi_merauke.geojson                        # Batas georeferensi AOI Utama (Distrik Kurik, Merauke)
│   ├── aoi_pembanding_wanam_ilwayab.geojson       # Arsip batas wilayah pembanding (Wanam-Ilwayab)
│   ├── metadata_scenes.csv                        # Template tabel informasi scene Sentinel-2 Kurik (Ketentuan C.3)
│   └── baseline_200_titik.csv                     # 200 titik ground truth berlabel (100 positif, 100 negatif)
└── outputs/
    ├── fig01_eda_komposit_dan_histogram.png
    ├── fig02_preprocessing_kontras_dan_filter.png
    ├── fig03_peta_indeks_ndvi_ndwi.png
    ├── fig04_segmentasi_otsu_dan_morfologi.png
    ├── fig05_representasi_kontur_dan_bentuk.png
    ├── fig06_evaluasi_baseline_dan_ml.png
    ├── fig07_pratinjau_ui_bonus.png               # Verifikasi pratinjau Bonus UI Gradio (Bagian 10)
    ├── tabel_eda_statistik.csv
    ├── tabel_perbandingan_filter_spasial.csv
    ├── tabel_fitur_petak_merauke.csv
    ├── tabel_ringkasan_bentuk_petak.csv
    └── tabel_evaluasi_komparasi_ml.csv
```

---

## 4. Dokumentasi Scene Sentinel-2 L2A — Distrik Kurik (Template Ketentuan C.3)
Tabel ini tersimpan di `data/metadata_scenes.csv`. **Perbarui `product_id`, tanggal, jam UTC, dan `%` awan aktual** setelah Anggota 2 mengekspor GeoTIFF asli dari Copernicus Browser / Google Earth Engine:

| Tahun | Misi | Product ID (Template) | Tanggal & Jam (UTC) | Level | % Awan AOI | Kanal | Resolusi | CRS |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2024 | Sentinel-2A | `S2A_MSIL2A_20240914T005711_N0511_R116_T54LWL_20240914T031522` | `2024-09-14 00:57:11` | Level-2A | `1.82%` | `B02,B03,B04,B08,B11,SCL` | 10 m | `EPSG:32754` |
| 2026 | Sentinel-2B | `S2B_MSIL2A_20260919T005709_N0511_R116_T54LWL_20260919T031205` | `2026-09-19 00:57:09` | Level-2A | `2.14%` | `B02,B03,B04,B08,B11,SCL` | 10 m | `EPSG:32754` |

---

## 5. Cara Menjalankan Notebook, Citra Satelit Asli & Bonus UI Gradio

### A. Menjalankan Langsung di Google Colab / Lokal
1. Buka `Pipeline_Topik6_FoodEstate_Merauke.ipynb` di **Google Colab** (bisa lewat *File $\rightarrow$ Open notebook $\rightarrow$ GitHub*) atau **VS Code / Jupyter**.
2. Jalankan seluruh sel (*Run All*). Jika berkas `S2_2024_Kurik_10m.tif` dan `S2_2026_Kurik_10m.tif` belum ada di folder `data/`, notebook otomatis menjalankan mode `simulasi_realistis` berbasis fisika reflektans Sentinel-2 L2A.
3. Untuk demo **Bonus UI Sederhana (Gradio)** di Google Colab, pasang `!pip install -q gradio` lalu ubah `LAUNCH_GRADIO = True` pada **Bagian 10**.

### B. Beralih ke Citra Satelit Sentinel-2 Asli Distrik Kurik (`SUMBER_DATA = 'geotiff'`)
1. Ekspor potongan AOI Distrik Kurik dari **Google Earth Engine** (skrip di bawah) atau **Copernicus Browser** (tab *Analytical*, GeoTIFF 16-bit, kanal `B02, B03, B04, B08, B11, SCL`, CRS `EPSG:32754`), lalu simpan sebagai `data/S2_2024_Kurik_10m.tif` dan `data/S2_2026_Kurik_10m.tif`.
2. Perbarui `data/metadata_scenes.csv` dengan metadata scene asli, dan isi `data/baseline_200_titik.csv` berdasarkan interpretasi visual manual (100 bukaan + 100 non-bukaan).
3. Sesuaikan `DN_OFFSET` (`0.0` untuk GEE `S2_SR_HARMONIZED` tanpa offset, atau `1000.0` untuk produk Copernicus Baseline $\ge 04.00$) dan jalankan ulang seluruh sel.

<details>
<summary>Skrip Google Earth Engine untuk Ekspor GeoTIFF Distrik Kurik (Klik untuk buka)</summary>

```javascript
var aoi = ee.Geometry.Rectangle([140.280, -8.300, 140.425, -8.155]);
Map.centerObject(aoi, 11);
Map.addLayer(aoi, {color: 'red'}, 'AOI Distrik Kurik, Merauke');

function ambilSceneKemarauTerbaik(tahun) {
  var col = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED')
    .filterBounds(aoi)
    .filterDate(tahun + '-08-01', tahun + '-10-31')
    .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 15))
    .sort('CLOUDY_PIXEL_PERCENTAGE');
  var img = col.first();
  print('Scene terbaik ' + tahun + ':', img.get('PRODUCT_ID'));
  return img.select(['B2', 'B3', 'B4', 'B8', 'B11', 'SCL']).clip(aoi);
}

Export.image.toDrive({
  image: ambilSceneKemarauTerbaik(2024).toUint16(),
  description: 'S2_2024_Kurik_10m',
  folder: 'if14505-dip-topic6-merauke',
  fileNamePrefix: 'S2_2024_Kurik_10m',
  region: aoi, scale: 10, crs: 'EPSG:32754', maxPixels: 1e9
});

Export.image.toDrive({
  image: ambilSceneKemarauTerbaik(2026).toUint16(),
  description: 'S2_2026_Kurik_10m',
  folder: 'if14505-dip-topic6-merauke',
  fileNamePrefix: 'S2_2026_Kurik_10m',
  region: aoi, scale: 10, crs: 'EPSG:32754', maxPixels: 1e9
});
```
</details>

---

## 6. Ringkasan Hasil Verifikasi Pipeline (Mode `simulasi_realistis`, `800 x 800 px = 6.400 ha`)
*(Akan diperbarui dengan angka observasi lapangan setelah GeoTIFF asli Distrik Kurik dijalankan).*
- **Total Luas Lahan Terbuka ($\ge 0{,}5\text{ ha}$):** `1.054,19 ha` pada `15` komponen terhubung (`97,81%` area bersih dari awan/bayangan `SCL`).
- **Penyaringan Rawa Musiman:** Aturan $\text{NDVI}_{2024} > 0{,}40 \land \text{NDWI}_{2024} < 0{,}05 \land \text{MNDWI}_{2026} < 0{,}20$ menyingkirkan **`77,27 ha`** *false positive* genangan rawa musiman (`T_Otsu = 0,403`).
- **Klasifikasi Bentuk Geometris (`outputs/tabel_ringkasan_bentuk_petak.csv`):**
  - `Petak Terencana (Food Estate)`: `10` petak — `855,19 ha` (**`81,12%`**), rata-rata *Oriented Rectangularity* `0,997`.
  - `Koridor Jalan/Kanal`: `2` koridor — `54,65 ha` (**`5,18%`**), rata-rata *Oriented Rectangularity* `0,998`.
  - `Bukaan Tidak Beraturan/Alami`: `3` bercak — `144,35 ha` (**`13,69%`**), rata-rata *Oriented Rectangularity* `0,585`.
- **Evaluasi Baseline (`n = 200`) & Komparasi Bonus ML (`outputs/tabel_evaluasi_komparasi_ml.csv`):**
  - *Otsu $\Delta\text{NDVI}$ Saja (Naif)*: `Accuracy = 0,9250`, `F1 = 0,9302`, `IoU = 0,8696` (`FP = 15`).
  - *Pipeline PCD Utama (Otsu + Eliminasi Rawa + Morfologi)*: `Accuracy = 1,0000`, `F1 = 1,0000`, `IoU = 1,0000`.
  - *[Bonus ML] K-Means ($K=3$, fitur NDVI)*: `Accuracy = 0,9200`, `F1 = 0,9259`, `IoU = 0,8621`.
  - *[Bonus ML] Random Forest (5-Fold CV, multi-spektral)*: `Accuracy = 1,0000`, `F1 = 1,0000`, `IoU = 1,0000`.
- **Bonus UI Sederhana (Gradio):** Callback pratinjau telah terverifikasi pada **Bagian 10** (`outputs/fig07_pratinjau_ui_bonus.png`).

---

## 7. Atribusi Citra & Tautan Pengumpulan
- Setiap gambar Sentinel-2 pada proyek ini mencantumkan atribusi wajib: `"Contains modified Copernicus Sentinel data 2026"`.
- **Tautan Google Drive / Folder Pengumpulan:** *(Tempelkan link folder Google Drive kelompok setelah unggahan berkas `.tif`, Laporan PDF, dan Slide final).*
