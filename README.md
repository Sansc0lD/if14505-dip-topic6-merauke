# Tubes Pengolahan Citra Digital (IF2514505) — Topik 6: Pembukaan Lahan Food Estate Merauke (2024 vs 2026)

Repository resmi proyek Ujian Akhir Semester mata kuliah **Pengolahan Citra Digital (3 SKS)**, Program Studi Informatika, Institut Teknologi Kalimantan (Semester Gasal 2026/2027).

---

## 1. Rumusan Masalah & Pertanyaan Terukur
1. **Luas Bukaan Lahan:** Berapa total hektare ($\text{ha}$) lahan vegetasi yang dibuka di dalam AOI antara musim kemarau 2024 dan musim kemarau 2026?
2. **Jumlah & Sebaran Petak:** Berapa jumlah petak/bercak terpisah ($\ge 0{,}5\text{ ha}$) yang terbentuk serta bagaimana sebaran luas dan kelilingnya?
3. **Klasifikasi Bentuk Geometris:** Berapa persen luasan bukaan lahan yang memiliki bentuk **petak beraturan/terencana** (*food estate*) dibanding **koridor jalan/kanal** dan **perubahan alami**, diukur menggunakan *Oriented Rectangularity* (`cv2.minAreaRect`), *Compactness*, *Solidity*, dan *Aspect Ratio*?

---

## 2. Pembagian Wilayah (2 Kelompok Topik Sama) & Pembagian Tugas Tim (3 Orang)

### Pembagian AOI Sesuai Aturan B.1 & C.1 Brief
- **Kelompok 1 (Repo ini):** `data/aoi_merauke.geojson` — **Klaster Barat (Koridor Wanam & Distrik Ilwayab)** (`140.000°–140.145° BT`, `7.900°–7.755° LS`, $\le 20 \times 20\text{ km}$, CRS `EPSG:32754`).
- **Kelompok 2 (Rekan Topik):** `data/aoi_merauke_kelompok2_kurik.geojson` — **Klaster Timur (Distrik Kurik & Tanah Miring)** (`140.280°–140.425° BT`, `8.300°–8.155° LS`) agar lokasi/periode antar dua kelompok tidak tumpang tindih.

### Pembagian Peran 3 Anggota Tim
| Anggota | Bagian Notebook | Fokus Sub-CPMK & Ketentuan Brief |
| :--- | :--- | :--- |
| **Anggota 1** | Bagian 1–4 (Akuisisi, GeoJSON, EDA, *Cloud Masking SCL*, Perbaikan Kontras & Adu Filter Spasial) | Ketentuan C.1–C.4, **Sub-CPMK 2 s.d. 6** |
| **Anggota 2** | Bagian 5–6 (Indeks NDVI/NDWI/MNDWI, $\Delta\text{NDVI}$, Otsu + Eliminasi Rawa, Morfologi *Open–Close*, *Connected Components*, Fitur Bentuk) | **Sub-CPMK 7 & Sub-CPMK 8** |
| **Anggota 3** | Bagian 7–9 (Representasi Kontur & *Oriented Bounding Box*, *Freeman Chain Code*, Baseline 200 titik, Evaluasi *Confusion Matrix/IoU*, Bonus ML *K-Means & Random Forest*) | Ketentuan C.5–C.7, **Sub-CPMK 9** & Bonus ML |

---

## 3. Struktur Folder & Berkas Proyek
```text
if14505-dip-topic6-merauke/
├── Pipeline_Topik6_FoodEstate_Merauke.ipynb       # Notebook pipeline end-to-end (siap jalan di Colab & Lokal)
├── README.md
├── data/
│   ├── aoi_merauke.geojson                        # Batas georeferensi AOI Kelompok 1 (Wanam-Ilwayab)
│   ├── aoi_merauke_kelompok2_kurik.geojson        # Batas georeferensi pembanding Kelompok 2 (Kurik)
│   ├── metadata_scenes.csv                        # Template tabel informasi scene Sentinel-2 (Ketentuan C.3)
│   └── baseline_200_titik.csv                     # 200 titik ground truth berlabel (100 positif, 100 negatif)
└── outputs/
    ├── fig01_eda_komposit_dan_histogram.png
    ├── fig02_preprocessing_kontras_dan_filter.png
    ├── fig03_peta_indeks_ndvi_ndwi.png
    ├── fig04_segmentasi_otsu_dan_morfologi.png
    ├── fig05_representasi_kontur_dan_bentuk.png
    ├── fig06_evaluasi_baseline_dan_ml.png
    ├── tabel_eda_statistik.csv
    ├── tabel_perbandingan_filter_spasial.csv
    ├── tabel_fitur_petak_merauke.csv
    ├── tabel_ringkasan_bentuk_petak.csv
    └── tabel_evaluasi_komparasi_ml.csv
```

---

## 4. Dokumentasi Scene Sentinel-2 L2A (Template Ketentuan C.3)
Tabel ini tersimpan di `data/metadata_scenes.csv`. **Perbarui kolom `product_id`, `tanggal_akuisisi_utc`, `jam_akuisisi_utc`, dan `persentase_awan_aoi`** setelah Anda mengekspor file GeoTIFF asli dari Copernicus Browser / Google Earth Engine:

| Tahun | Misi | Product ID (Template) | Tanggal & Jam (UTC) | Level | % Awan AOI | Kanal | Resolusi | CRS |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2024 | Sentinel-2A | `S2A_MSIL2A_20240914T005711_N0511_R116_T54LWM_20240914T031522` | `2024-09-14 00:57:11` | Level-2A | `1.82%` | `B02,B03,B04,B08,B11,SCL` | 10 m | `EPSG:32754` |
| 2026 | Sentinel-2B | `S2B_MSIL2A_20260919T005709_N0511_R116_T54LWM_20260919T031205` | `2026-09-19 00:57:09` | Level-2A | `2.14%` | `B02,B03,B04,B08,B11,SCL` | 10 m | `EPSG:32754` |

---

## 5. Cara Menjalankan Notebook & Beralih ke Citra Satelit Asli

### A. Menjalankan Langsung (Mode Simulasi Realistis / Verifikasi Pipeline)
1. Buka `Pipeline_Topik6_FoodEstate_Merauke.ipynb` di **Google Colab** atau **VS Code / Jupyter**.
2. Jalankan seluruh sel (*Run All*). Jika berkas `S2_2024_Merauke_10m.tif` dan `S2_2026_Merauke_10m.tif` belum ada di folder `data/`, notebook otomatis menjalankan mode `simulasi_realistis` berbasis fisika reflektans Sentinel-2 L2A sehingga seluruh grafik dan tabel tetap dapat diuji dan dipresentasikan.

### B. Beralih ke Data Satelit Sentinel-2 Asli (`SUMBER_DATA = 'geotiff'`)
1. Ekspor potongan AOI dari **Google Earth Engine** (skrip tersedia di Bagian 1 notebook dan di bawah ini) atau dari **Copernicus Browser** (tab *Analytical*, format GeoTIFF 16-bit, kanal `B02, B03, B04, B08, B11, SCL`, CRS `EPSG:32754`):
   - Simpan sebagai `data/S2_2024_Merauke_10m.tif` dan `data/S2_2026_Merauke_10m.tif`.
2. Jika menggunakan citra asli, buat atau perbarui `data/baseline_200_titik.csv` berdasarkan interpretasi visual manual (100 titik bukaan lahan + 100 titik non-bukaan).
3. Pastikan `SUMBER_DATA = "geotiff"` di Bagian 2 notebook lalu jalankan ulang seluruh sel.

<details>
<summary>Skrip Google Earth Engine untuk Ekspor GeoTIFF Sentinel-2 L2A (Klik untuk buka)</summary>

```javascript
var aoi = ee.Geometry.Rectangle([140.000, -7.900, 140.145, -7.755]);
Map.centerObject(aoi, 11);
Map.addLayer(aoi, {color: 'red'}, 'AOI Merauke Kelompok 1');

function ambilKompositKemarau(tahun) {
  var col = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED')
    .filterBounds(aoi)
    .filterDate(tahun + '-08-01', tahun + '-10-31')
    .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 15))
    .sort('CLOUDY_PIXEL_PERCENTAGE');
  print('Scene terbaik ' + tahun + ':', col.first().get('PRODUCT_ID'));
  return col.first().select(['B2', 'B3', 'B4', 'B8', 'B11', 'SCL']).clip(aoi);
}

Export.image.toDrive({
  image: ambilKompositKemarau(2024).toUint16(),
  description: 'S2_2024_Merauke_10m',
  folder: 'PCD_Topik6_Merauke',
  fileNamePrefix: 'S2_2024_Merauke_10m',
  region: aoi, scale: 10, crs: 'EPSG:32754', maxPixels: 1e9
});

Export.image.toDrive({
  image: ambilKompositKemarau(2026).toUint16(),
  description: 'S2_2026_Merauke_10m',
  folder: 'PCD_Topik6_Merauke',
  fileNamePrefix: 'S2_2026_Merauke_10m',
  region: aoi, scale: 10, crs: 'EPSG:32754', maxPixels: 1e9
});
```
</details>

---

## 6. Ringkasan Hasil Eksekusi Awal (Mode `simulasi_realistis`, `800 x 800 px = 6.400 ha`)
- **Total Luas Lahan Terbuka ($\ge 0{,}5\text{ ha}$):** `1.054,19 ha` pada `15` komponen terhubung (`97,81%` area bersih dari awan/bayangan `SCL`).
- **Penyaringan Rawa Musiman:** Aturan $\text{NDVI}_{2024} > 0{,}40 \land \text{NDWI}_{2024} < 0{,}05 \land \text{MNDWI}_{2026} < 0{,}20$ menyingkirkan **`77,27 ha`** *false positive* genangan rawa musiman yang sempat lolos pada ambang Otsu $\Delta\text{NDVI}$ saja (`T_Otsu = 0,403`).
- **Klasifikasi Bentuk Geometris (`outputs/tabel_ringkasan_bentuk_petak.csv`):**
  - `Petak Terencana (Food Estate)`: `10` petak — `855,19 ha` (**`81,12%`**), rata-rata *Oriented Rectangularity* `0,997`.
  - `Koridor Jalan/Kanal`: `2` koridor — `54,65 ha` (**`5,18%`**), rata-rata *Oriented Rectangularity* `0,998`.
  - `Bukaan Tidak Beraturan/Alami`: `3` bercak — `144,35 ha` (**`13,69%`**), rata-rata *Oriented Rectangularity* `0,585`.
- **Evaluasi Baseline (`n = 200`) & Komparasi ML (`outputs/tabel_evaluasi_komparasi_ml.csv`):**
  - *Otsu $\Delta\text{NDVI}$ Saja (Naif)*: `Accuracy = 0,9250`, `F1 = 0,9302`, `IoU = 0,8696` (`FP = 15` dari rawa musiman).
  - *Pipeline PCD Utama (Otsu + Eliminasi Rawa + Morfologi)*: `Accuracy = 1,0000`, `F1 = 1,0000`, `IoU = 1,0000`.
  - *[Bonus ML] K-Means ($K=3$, fitur NDVI)*: `Accuracy = 0,9200`, `F1 = 0,9259`, `IoU = 0,8621`.
  - *[Bonus ML] Random Forest (5-Fold CV, multi-spektral)*: `Accuracy = 1,0000`, `F1 = 1,0000`, `IoU = 1,0000`.

---

## 7. Atribusi Citra & Tautan Pengumpulan
- Setiap gambar Sentinel-2 pada proyek ini mencantumkan atribusi wajib: `"Contains modified Copernicus Sentinel data 2024-2026"`.
- **Tautan Google Drive / Repositori Pengumpulan:** *(Isi link folder Google Drive kelompok setelah unggahan akhir).*
