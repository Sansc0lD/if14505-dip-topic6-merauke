# Rencana Kerja, Alur Paralel–Linear & Pembagian Tugas Tim
## Tugas Besar PCD (IF2514505) — Topik 6: Pembukaan Lahan Food Estate Merauke (Distrik Kurik, 2024 vs 2026)

- **Wilayah Utama (AOI):** Distrik Kurik, Kabupaten Merauke, Papua Selatan (`140.280°–140.425° BT`, `-8.300°–-8.155° LS`, CRS `EPSG:32754`) — berkas `data/aoi_merauke.geojson`
- **Arsip Pembanding Non-Tumpang-Tindih:** Koridor Wanam–Ilwayab — berkas `data/aoi_pembanding_wanam_ilwayab.geojson`
- **Periode Studi:** Musim Kemarau 2024 (Agustus–Oktober) vs Musim Kemarau 2026 (Agustus–Oktober)
- **Periode Eksekusi:** 28 November 2026 – 7 Desember 2026 (9 Hari)
- **Alokasi Jam Kerja:** Seimbang **~15 jam kerja per anggota** (dilengkapi riwayat kontribusi *commit* GitHub / Drive untuk memenuhi aspek *Kerjasama Tim 10%* dan kesiapan *Presentasi & Q&A Individu 40%*)

---

## 1. Pembagian Tugas Rinci (3 Anggota)

### Anggota 1 — Pemrosesan Inti PCD, Segmentasi, Fitur Geometri, Evaluasi, Bonus ML & UI, Integrasi Akhir (~15 Jam)
Fokus pada **Bagian 5–7, 8.2, 9, dan 10** di `Pipeline_Topik6_FoodEstate_Merauke.ipynb`:

| No | Rincian Tugas | Output / Deliverable | Estimasi |
| :---: | :--- | :--- | :---: |
| 1.1 | Verifikasi pembacaan GeoTIFF asli Distrik Kurik via `rasterio` di Google Colab (`SUMBER_DATA = "geotiff"`), cek kesamaan dimensi $(H, W)$, CRS `EPSG:32754`, nilai *NoData*, dan kalibrasi skala reflektans (`DN_OFFSET = 0` untuk GEE Harmonized atau `1000` untuk Copernicus mentah) | Sel Bagian 2 berjalan 100% pada GeoTIFF asli Kurik | 2 jam |
| 1.2 | Kalibrasi komputasi indeks **NDVI**, **NDWI**, **MNDWI**, $\Delta\text{NDVI}$, ambang otomatis **Otsu**, aturan eliminasi rawa & sawah tergenang ($\text{NDVI}_{2024}$, $\text{NDWI}_{2024}$, $\text{MNDWI}_{2026}$), serta ukuran kernel morfologi (*Opening–Closing*) | `outputs/fig03_peta_indeks_ndvi_ndwi.png`, `outputs/fig04_segmentasi_otsu_dan_morfologi.png` | 4 jam |
| 1.3 | Pelabelan komponen (*Connected Components*), seleksi luas minimum (*area sieving*), ekstraksi fitur geometri (`luas_ha`, `keliling_m`, `compactness`, `oriented_rectangularity` via `cv2.minAreaRect`, `solidity`, `aspect_ratio`), representasi kontur + *Oriented Bounding Box*, dan *Freeman Chain Code* | `outputs/tabel_fitur_petak_merauke.csv`, `outputs/tabel_ringkasan_bentuk_petak.csv`, `outputs/fig05_representasi_kontur_dan_bentuk.png` | 3,5 jam |
| 1.4 | Jalankan evaluasi kuantitatif terhadap 200 titik `data/baseline_200_titik.csv` (*Confusion Matrix*, *Accuracy*, *Precision*, *Recall*, *F1-Score*, *IoU*) serta komparasi **Bonus ML** (*K-Means* & *Random Forest 5-Fold CV*) dan uji **Bonus UI Gradio** (Bagian 10) | `outputs/tabel_evaluasi_komparasi_ml.csv`, `outputs/fig06_evaluasi_baseline_dan_ml.png`, `outputs/fig07_pratinjau_ui_bonus.png` | 3,5 jam |
| 1.5 | Integrasi kode seluruh tim, uji `Run All` di Colab tanpa error, *merge* dan *push* final ke GitHub, serta persiapan materi Q&A bagian metodologi inti | Notebook final terverifikasi + riwayat *commit* GitHub | 2 jam |

**Penguasaan Presentasi & Q&A Anggota 1:** Rumus indeks spektral, mekanisme ambang Otsu & eliminasi rawa/sawah eksisting di Kurik, alasan `minAreaRect` tahan rotasi, analisis *Confusion Matrix*, Bonus ML & demo UI Gradio.

---

### Anggota 2 — Akuisisi Data Satelit Asli, Metadata Scene, EDA, Pra-Pemrosesan & Referensi Ilmiah (~15 Jam)
Fokus pada **Bagian 1–4** di `Pipeline_Topik6_FoodEstate_Merauke.ipynb` dan referensi ilmiah:

| No | Rincian Tugas | Output / Deliverable | Estimasi |
| :---: | :--- | :--- | :---: |
| 2.1 | Cari dan ekspor citra **Sentinel-2 L2A** asli wilayah **Distrik Kurik** (1 tanggal terbersih Kemarau 2024 dan 1 tanggal terbersih Kemarau 2026, tutupan awan AOI $< 5\%$, 6 kanal `B02, B03, B04, B08, B11, SCL`, 10 m, `EPSG:32754`) melalui **Google Earth Engine** (skrip ada di Bagian 1 notebook & `README.md`) atau **Copernicus Browser** | `S2_2024_Kurik_10m.tif` & `S2_2026_Kurik_10m.tif` di Google Drive kelompok | 4 jam |
| 2.2 | Pastikan batas kotak AOI benar-benar menangkap bukaan lahan baru di Distrik Kurik (perbarui `data/aoi_merauke.geojson` jika koordinat digeser) dan lengkapi seluruh kolom aktual di `data/metadata_scenes.csv` (misi `S2A/S2B`, `product_id`, tanggal & jam UTC, `%` awan aktual, CRS) | `data/aoi_merauke.geojson` (final), `data/metadata_scenes.csv` (data asli) | 2 jam |
| 2.3 | Jalankan Bagian 1–4 notebook di Google Colab pada GeoTIFF asli: hasilkan citra **True Color RGB** & **False Color SWIR** (2024 vs 2026) resolusi jelas untuk dikirim ke Anggota 3, hitung tabel statistik EDA (`min, max, mean, std, entropi`), lakukan *Cloud Masking `SCL`*, bandingkan **Stretch vs HE vs CLAHE**, serta adu filter spasial (**Box vs Gaussian vs Median vs Bilateral**) dengan **PSNR & Ketajaman Tepi** | `outputs/tabel_eda_statistik.csv`, `outputs/tabel_perbandingan_filter_spasial.csv`, `outputs/fig01_eda_komposit_dan_histogram.png`, `outputs/fig02_preprocessing_kontras_dan_filter.png` | 5 jam |
| 2.4 | Cari **3–5 paper jurnal terakreditasi nasional/internasional** tentang deteksi perubahan lahan/sawah berbasis Sentinel-2 (`NDVI`, `MNDWI`, `Otsu`, analisis bentuk) dan tulis draf narasi *before–after* EDA & Pra-pemrosesan untuk dimasukkan ke Laporan PDF & Slide | Daftar 3–5 referensi paper + ringkasan + draf bagian Akuisisi, EDA & Pra-pemrosesan (*commit* ke repo) | 4 jam |

**Penguasaan Presentasi & Q&A Anggota 2:** Sumber data Sentinel-2 L2A, alasan memilih musim kemarau yang sama di Kurik, mekanisme *Cloud Masking `SCL`*, perbandingan CLAHE vs HE, serta justifikasi pemilihan filter spasial berbasis PSNR.

---

### Anggota 3 — Baseline 200 Titik Manual, Audit Atribusi, Laporan PDF, Slide Presentasi & Manajemen Drive (~15 Jam)
Fokus pada **Bagian 8.1**, Ketentuan C.5–C.7, **Laporan Tertulis (15%)**, dan penyajian akhir:

| No | Rincian Tugas | Output / Deliverable | Estimasi |
| :---: | :--- | :--- | :---: |
| 3.1 | Buat dataset *ground truth* manual **200 titik berlabel** (`100` Bukaan Lahan = `1`, `100` Non-Bukaan = `0` yang terdiri dari hutan/savana tetap, sawah lama, dan rawa/air) melalui interpretasi visual citra RGB & SWIR asli Distrik Kurik (2024 vs 2026) menggunakan QGIS / Google Earth / koordinat piksel, lengkap dengan dokumentasi **cara pembuatan dan keterbatasannya** (wajib Ketentuan C.5) | `data/baseline_200_titik.csv` (data asli) + narasi metode & keterbatasan baseline | 5 jam |
| 3.2 | Susun **Laporan Tertulis Akhir** mengacu format rubrik (**PDF, 4–6 halaman, font Nunito 11 pt, spasi 1**): *Abstrak, Latar Belakang Kasus Merauke 2026 & Tinjauan Pustaka (3–5 paper dari Anggota 2), Metodologi, Hasil & Pembahasan (mengikuti struktur Colab), Kesimpulan & Saran, Daftar Pustaka* | `Laporan_Tubes_PCD_Topik6_Kurik.pdf` (4–6 halaman) | 5 jam |
| 3.3 | Susun **Slide Presentasi Minggu 16** (visualisasi *before–after* 2024 vs 2026, alur pipeline, peta kontur & bentuk petak, *Confusion Matrix*, serta ringkasan angka jawaban rumusan masalah) dan lakukan **audit atribusi wajib** pada seluruh gambar (`"Contains modified Copernicus Sentinel data 2026"`) | Slide Presentasi Final + checklist audit atribusi 100% | 3,5 jam |
| 3.4 | Finalisasi `README.md` (masukkan angka temuan asli Distrik Kurik + tautan Google Drive kelompok), tata struktur folder Google Drive pengumpulan (`.tif`, `.ipynb`, `.geojson`, `.csv`, `outputs/`, Laporan PDF, Slide), pastikan izin akses terbuka, dan koordinasi gladi resik presentasi | `README.md` final + link Google Drive siap kumpul | 1,5 jam |

**Penguasaan Presentasi & Q&A Anggota 3:** Latar belakang fenomena Food Estate Merauke 2026, cara pembuatan dan keterbatasan 200 titik *baseline* manual, pembacaan peta hasil akhir, serta kesimpulan & keterbatasan studi.

---

## 2. Alur Kerja Paralel vs Linear (Anti-Blocker)

Kunci agar **tidak ada anggota yang terhenti menunggu pekerjaan orang lain** adalah memisahkan pekerjaan menjadi **Jalur Paralel** (bisa jalan sejak Hari 1 menggunakan kerangka yang sudah ada) dan **Jalur Linear** (hanya menunggu 3 titik serah-terima/*handoff* singkat).

### Diagram Alur Dependensi & Titik Handoff
```mermaid
flowchart TD
    subgraph FASE1["FASE 1 — Hari 1-2 (28-29 Nov) | PARALEL PENUH"]
        A2_1["Anggota 2:<br/>Cari & Ekspor GeoTIFF Asli Kurik<br/>2024 & 2026 + Isi metadata_scenes.csv"]
        A1_1["Anggota 1 (Paralel):<br/>Siapkan Colab + rasterio + gradio,<br/>uji script pembacaan & skrip uji offset DN"]
        A3_1["Anggota 3 (Paralel):<br/>Buat template Laporan PDF (Nunito 11, 4-6 hal),<br/>kerangka Slide & tulis Bab Latar Belakang"]
    end

    H1{{"HANDOFF 1 (Maks 29 Nov Malam)<br/>S2_2024_Kurik_10m.tif & S2_2026_Kurik_10m.tif<br/>masuk Google Drive"}}

    subgraph FASE2["FASE 2 — Hari 3-4 (30 Nov - 1 Des) | PARALEL SETELAH HANDOFF 1"]
        A2_2["Anggota 2:<br/>Jalankan Bag 1-4 pada GeoTIFF Asli,<br/>ekspor PNG RGB & SWIR 2024 vs 2026,<br/>cari 3-5 paper referensi"]
        A1_2["Anggota 1 (Paralel):<br/>Kalibrasi Bag 5-7 pada GeoTIFF Asli<br/>(NDVI/MNDWI, Otsu, Morfologi, Fitur Bentuk)"]
        A3_2["Anggota 3 (Paralel):<br/>Siapkan alat/grid QGIS & tunggu PNG RGB/SWIR<br/>(lalu langsung mulai digitasi 200 titik)"]
    end

    H2{{"HANDOFF 2 (Maks 30 Nov Siang)<br/>Gambar RGB & SWIR Kurik Asli<br/>dari Anggota 2 -> Anggota 3"}}

    subgraph FASE3["FASE 3 — Hari 5-6 (2-3 Des) | KONVERGENSI"]
        A3_3["Anggota 3:<br/>Selesaikan 200 titik baseline_200_titik.csv<br/>(Handoff 3 ke Anggota 1)"]
        A1_3["Anggota 1:<br/>Jalankan Bag 8-10 (Evaluasi 200 titik,<br/>Bonus ML K-Means/RF, Bonus UI Gradio)"]
        A2_3["Anggota 2 (Paralel):<br/>Tulis narasi Analisis Before-After EDA & Preproc<br/>+ kirim 3-5 paper ke Anggota 3"]
    end

    H3{{"HANDOFF 3 (Maks 3 Des Malam)<br/>Semua Grafik (fig01-fig07) & Tabel Final<br/>+ 3-5 Paper -> Anggota 3"}}

    subgraph FASE4["FASE 4 — Hari 7-9 (4-7 Des) | FINALISASI & Q&A"]
        FINAL["Anggota 3: Finalisasi Laporan PDF, Slide, README & Drive<br/>Anggota 1 & 2: Review teknis, commit GitHub masing-masing<br/>Semua: Gladi Resik Presentasi & Latihan Q&A Individu (40%)"]
    end

    A2_1 --> H1
    A1_1 --> H1
    H1 --> A2_2
    H1 --> A1_2
    A2_2 --> H2
    H2 --> A3_3
    A3_3 --> A1_3
    A1_2 --> A1_3
    A1_3 --> H3
    A2_3 --> H3
    A3_1 --> H3
    H3 --> FINAL
```

### Matriks Tugas Paralel vs Linear & Protokol Anti-Blocker

| Jenis Jalur | Aktivitas | Bergantung Pada | Protokol Anti-Blocker (Apa yang dilakukan jika input belum siap?) |
| :--- | :--- | :--- | :--- |
| **PARALEL** *(Tanpa tunggu siapa pun)* | • **Anggota 2:** Ekspor GeoTIFF Kurik & isi `metadata_scenes.csv`<br/>• **Anggota 1:** Setup Colab (`rasterio`, `gradio`), siapkan skrip kalibrasi sawah eksisting Kurik<br/>• **Anggota 3:** Format dokumen Laporan PDF (Nunito 11), kerangka Slide, tulis Bab 1 (Latar Belakang kasus Merauke 2026) | Tidak ada (langsung jalan sejak Hari 1) | Seluruh anggota punya target kerja produktif pada Hari 1–2 tanpa saling menunggu. |
| **LINEAR 1** *(Jalur Kritis)* | Eksekusi Bagian 1–4 (Anggota 2) dan Bagian 5–7 (Anggota 1) pada citra asli | **Handoff 1:** `S2_2024_Kurik_10m.tif` & `S2_2026_Kurik_10m.tif` di Drive | **Batas waktu Handoff 1: 29 Nov malam.** Jika GEE masih antre, Anggota 2 langsung unduh potongan GeoTIFF via **Copernicus Browser (tab Analytical)** yang instan (~5 menit). |
| **LINEAR 2** | Digitasi manual 200 titik `baseline_200_titik.csv` (Anggota 3) | **Handoff 2:** Citra visual RGB & SWIR Kurik (2024 vs 2026) dari Anggota 2 | **Batas waktu Handoff 2: 30 Nov siang.** Anggota 2 cukup jalankan Bagian 1–3 terlebih dahulu (butuh <10 menit setelah `.tif` masuk) agar Anggota 3 langsung bisa mulai melabeli 200 titik sambil Anggota 2 meneruskan Bagian 4 & riset paper. |
| **LINEAR 3** | Evaluasi Bagian 8.2 (Anggota 1) & Finalisasi Bab Hasil Laporan/Slide (Anggota 3) | **Handoff 3:** `baseline_200_titik.csv` (Anggota 3 $\rightarrow$ Anggota 1) dan `fig01–fig07` + CSV final (Anggota 1 & 2 $\rightarrow$ Anggota 3) | Selama menunggu `baseline_200_titik.csv`, Anggota 1 sudah menyelesaikan seluruh Bagian 5–7 & Bagian 10 (UI Gradio) terlebih dahulu sehingga begitu CSV masuk, Bagian 8–9 hanya butuh <30 menit untuk dieksekusi. |

---

## 3. Jadwal Harian 9 Hari (28 November – 7 Desember 2026)

| Tanggal | Anggota 1 | Anggota 2 | Anggota 3 | Checkpoint Harian |
| :--- | :--- | :--- | :--- | :--- |
| **Sab, 28 Nov** | Cek struktur repo Kurik, uji Colab (`rasterio` & `gradio`), siapkan parameter uji sawah eksisting. | Buat/login akun GEE atau Copernicus Browser; inspeksi tutupan awan Kemarau 2024 & 2026 di Distrik Kurik. | Buat template Laporan PDF (Nunito 11, spasi 1) & kerangka Slide; tulis Latar Belakang Merauke 2026. | Koordinat Kurik terkonfirmasi bebas awan. |
| **Min, 29 Nov** | Verifikasi cepat format band, CRS, dan rentang DN GeoTIFF yang masuk. | Ekspor `S2_2024_Kurik_10m.tif` & `S2_2026_Kurik_10m.tif` ke Drive; isi `metadata_scenes.csv` asli. | Siapkan alur digitasi 200 titik (QGIS / Google Earth / koordinat piksel) & format kolom `baseline_200_titik.csv`. | **HANDOFF 1:** File `.tif` asli masuk Drive. |
| **Sen, 30 Nov** | Kalibrasi `DN_OFFSET`, jalankan Bagian 5 (`NDVI/NDWI/MNDWI`, Otsu, eliminasi rawa) pada data Kurik asli. | Jalankan Bagian 1–3 di Colab, kirim PNG **RGB & SWIR** Kurik ke Anggota 3; lanjutkan eksperimen Bagian 4. | Mulai digitasi manual 100 titik pertama (Positif Bukaan Lahan) dari citra RGB & SWIR asli. | **HANDOFF 2:** Citra RGB/SWIR diterima Anggota 3. |
| **Sel, 1 Des** | Kalibrasi morfologi *Open–Close*, *area sieving*, fitur `minAreaRect`, kontur & *Freeman Chain Code* (Bagian 6–7). | Selesaikan analisis *before–after* Bagian 4 (PSNR & CLAHE) + mulai kumpulkan 3–5 paper jurnal terakreditasi. | Selesaikan 100 titik kedua (Negatif: hutan/savana/sawah lama/rawa) $\rightarrow$ final `baseline_200_titik.csv`. | `baseline_200_titik.csv` 200 titik lengkap. |
| **Rab, 2 Des** | Jalankan Bagian 8.2 (Evaluasi 200 titik + Bonus ML K-Means & Random Forest) dan Bagian 9–10 (Bonus UI Gradio). | Selesaikan 3–5 referensi paper + tulis narasi Metodologi Data, EDA & Pra-pemrosesan; *commit* ke GitHub. | Tulis bagian Metode & Keterbatasan Baseline + mulai masukkan Tinjauan Pustaka (dari Anggota 2) ke Laporan. | Seluruh grafik `fig01–fig07` & tabel CSV final selesai. |
| **Kam, 3 Des** | Uji ulang `Run All` di Colab (0 error), sematkan seluruh output grafik & tabel, *commit* final notebook ke GitHub. | Review tabel & grafik Bagian 1–4 di notebook; bantu verifikasi interpretasi fisik hasil di Distrik Kurik. | Masukkan semua gambar `fig01–fig07` dan angka temuan asli ke Laporan PDF (4–6 hal) & Slide Presentasi. | **HANDOFF 3:** Draf Laporan & Slide 90% selesai. |
| **Jum, 4 Des** | Review konsistensi angka antara Notebook, Laporan PDF, Slide, dan `README.md`; tes live link Gradio di Colab. | Review bagian Metodologi & Daftar Pustaka di Laporan PDF; pastikan *commit* GitHub pribadi sudah tercatat. | Audit atribusi wajib `"Contains modified Copernicus Sentinel data 2026"` di semua gambar; rapikan format Nunito 11. | Audit atribusi & konsistensi angka 100% lolos. |
| **Sab, 5 Des** | Finalisasi *push* GitHub & pastikan *branch* `main` bersih; siapkan catatan jawaban Q&A teknis. | Bantu susun bank pertanyaan Q&A untuk bagian Akuisisi, EDA, & Pra-pemrosesan. | Upload seluruh berkas ke Google Drive kelompok, tempel link Drive di `README.md`, tes akses *Anyone with link*. | Repo GitHub & Folder Drive siap periksa. |
| **Min–Sen, 6–7 Des** | Gladi resik presentasi + simulasi tanya-jawab (40% nilai individu); final check sebelum submit. | Gladi resik presentasi + simulasi tanya-jawab bagian data & pra-pemrosesan. | Gladi resik presentasi + simulasi tanya-jawab bagian kasus, baseline & kesimpulan; **Submit sebelum 7 Des 2026**. | **PROYEK SELESAI & TERKUMPUL.** |

---

## 4. Checklist Kepatuhan Rubrik (Brief 26/27 + Gambaran Rubrik 25/26)

- [ ] **Ketentuan Akuisisi C.1–C.4:** AOI $\le 20\times 20\text{ km}$ (`aoi_merauke.geojson` Distrik Kurik), minimal 2 waktu akuisisi musim sama (Kemarau 2024 vs 2026), tabel `metadata_scenes.csv` lengkap dengan data asli, analisis memakai reflektans asli GeoTIFF.
- [ ] **Implementasi Teknik PCD (25% Kelompok):** $\ge 5$ teknik tepat guna (*Cloud Masking SCL*, *CLAHE*, *Median/Bilateral Filter*, *NDVI/NDWI/MNDWI*, *Otsu*, *Opening–Closing*, *Connected Components*, *Oriented Rectangularity*, *Freeman Chain Code*).
- [ ] **Analisis & Interpretasi (25% Kelompok):** Perbandingan *before–after* di tiap tahap + justifikasi pemilihan teknik + eliminasi *false positive* rawa/genangan.
- [ ] **Kualitas Code & Dokumentasi (25% Kelompok):** Notebook Colab rapi, terdokumentasi jelas, `Run All` tanpa error.
- [ ] **Ketentuan Baseline C.5:** 200 titik berlabel manual (`baseline_200_titik.csv`) lengkap dengan cara pembuatan dan keterbatasannya.
- [ ] **Laporan Tertulis (15% Kelompok):** Format PDF, 4–6 halaman, font Nunito 11 pt, spasi 1, dilengkapi 3–5 referensi paper terakreditasi.
- [ ] **Atribusi & Repository C.6–C.7:** Teks `"Contains modified Copernicus Sentinel data 2026"` pada setiap gambar + folder Google Drive tertaut dari `README.md`.
- [ ] **Kerjasama Tim (10% Kelompok):** Bukti riwayat kontribusi (*commit* GitHub / log Drive) dari ketiga anggota.
- [ ] **Bonus Opsional:** Klasifikasi ML + *Confusion Matrix* (`K-Means` & `Random Forest`, +5–10 poin) dan UI Sederhana (`Gradio`, +2–5 poin).
- [ ] **Kesiapan Individu (40% Total):** Ketiga anggota siap presentasi dan menjawab pertanyaan teknis sesuai bagiannya masing-masing.
