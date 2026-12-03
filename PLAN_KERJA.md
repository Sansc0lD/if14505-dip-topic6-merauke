# Rencana Kerja, Alur Paralel–Linear & Kepatuhan Rubrik (2026/2027)
## Tugas Besar PCD (IF2514505) — Topik 6: Pembukaan Lahan Food Estate Merauke (Distrik Kurik, 2024 vs 2026)

Diselaraskan penuh dengan **Brief Tugas Besar PCD Gasal 2026/2027 (`PPTX Brief`)** dan **Brief V1**:
- **Wilayah Utama (AOI):** Distrik Kurik, Kabupaten Merauke, Papua Selatan (`140.280°–140.425° BT`, `-8.300°–-8.155° LS`, `1.607 × 1.601 px`, `25.728,07 ha`, CRS `EPSG:32754`) — `data/aoi_merauke.geojson`
- **Arsip Pembanding Non-Tumpang-Tindih:** `data/aoi_pembanding_wanam_ilwayab.geojson`
- **Bobot Nilai Mata Kuliah:** **55% nilai akhir** (`Proposal 5%`, `Progres 10%`, `Laporan Teknis & Repositori 20%`, `Presentasi Akhir & Tanya Jawab 15%`, `Kontribusi & Kerja Sama 5%`) + **Poin Tambahan ML maksimal +10**.

---

## 1. Status Progres Terkini (Per 3 Desember 2026) & Sisa Tugas Menuju Pengumpulan (7 Desember 2026)

### Anggota 1 — Pemrosesan Inti, Segmentasi, Fitur, Evaluasi & Integrasi Akhir
| No | Rincian Tugas | Status | Deliverable |
| :---: | :--- | :---: | :--- |
| 1.1 | Verifikasi pembacaan GeoTIFF asli Distrik Kurik (`1.607 × 1.601 px`), CRS `EPSG:32754`, dan kalibrasi skala harmonisasi `DN_OFFSET = 0.0` | **Selesai** | Bagian 2 berjalan pada GeoTIFF Kurik asli |
| 1.2 | Kalibrasi segmentasi 2 metode (`Otsu ΔNDVI` vs `Otsu SWIR B11 + Multi-Otsu BSI + dNDBI + Non-Rawa`), tulis **Otsu dari definisi sendiri** & cocokkan ke `skimage`, serta **uji sensitivitas** kernel morfologi & `MIN_PIKSEL_PETAK` | **Selesai** | `fig03`, `fig04`, `tabel_uji_sensitivitas_parameter.csv` |
| 1.3 | Pelabelan komponen, fitur geometri (`minAreaRect`, `compactness`, `solidity`), tulis **Kode Rantai Freeman dari definisi** & cocokkan ke `cv2.arcLength`, serta peta hasil berlegenda + **skala `2 km` & arah Utara** + atribusi | **Selesai** | `fig05`, `tabel_fitur_petak_merauke.csv`, `tabel_ringkasan_bentuk_petak.csv` |
| 1.4 | Evaluasi terhadap 200 titik `baseline_200_titik.csv`, **Poin Tambahan ML (`Random Forest` dibagi per 4 blok kuadran wilayah `GroupKFold`, bukan per piksel acak + `K-Means`)**, penelusuran galat per tahap, 3 kalimat **klaim–bukti–batasan**, serta penjelasan kasus gagal nyata | **Selesai** | `fig06`, `fig07`, `tabel_evaluasi_komparasi_ml.csv` |
| 1.5 | Push final notebook & outputs ke GitHub, review konsistensi angka di Laporan Teknis & Slide, serta latihan Q&A teknis (wajib jawab min. 1 pertanyaan di Minggu 16) | **Sisa 4–7 Des** | Commit final GitHub + siap demo/Q&A |

### Anggota 2 — Akuisisi Data, Eksplorasi Dataset, Prapemrosesan & Referensi Harvard
| No | Rincian Tugas | Status | Deliverable |
| :---: | :--- | :---: | :--- |
| 2.1 | Akuisisi citra Sentinel-2 L2A asli Distrik Kurik (`2024-06-20` & `2026-09-08`, awan $\le 0,06\%$) via STAC Copernicus / AWS Earth Search | **Selesai** | `S2_2024_Kurik_10m.tif` & `S2_2026_Kurik_10m.tif` |
| 2.2 | Pembaruan batas AOI `data/aoi_merauke.geojson` & metadata aktual `data/metadata_scenes.csv` | **Selesai** | Commit `48844b8` |
| 2.3 | Eksekusi & analisis Tahap 2–3 (EDA statistik, histogram, komposit RGB & SWIR `handoff_*`, masking `SCL`, CLAHE vs HE, adu filter spasial PSNR) | **Selesai** | `fig01`, `fig02`, `tabel_eda_statistik.csv`, `tabel_perbandingan_filter_spasial.csv` |
| 2.4 | Penyusunan draf narasi Tahap 1–3 & 5 paper terverifikasi DOI (`docs/draf_anggota2_metodologi_dan_referensi.md`), lalu selaraskan sitasinya ke **gaya Harvard** untuk Laporan Teknis + siapkan Q&A bagian Data & Prapemrosesan | **Hampir Selesai** | Draf siap salin + sitasi gaya Harvard |

### Anggota 3 — Kebenaran Dasar, Laporan Teknis (Maks. 15 Hal), Slide Akhir, Log Kontribusi & Pengungkapan AI
| No | Rincian Tugas | Status | Deliverable |
| :---: | :--- | :---: | :--- |
| 3.1 | Pelabelan manual **200 titik kebenaran dasar** (`100` Bukaan Lahan, `75` Hutan/Savana Utuh, `25` Rawa Musiman/Air) pada citra Kurik asli (`data/baseline_200_titik.csv`) | **Selesai** | Commit `e6d9e44` |
| 3.2 | Menyusun **Laporan Teknis (maks. 15 halaman, kumpul akhir Minggu 15 di LMS)**: Pendahuluan & isu (sitasi berita gaya Harvard), Data, Metode (7 tahap + alasan parameter + 2 algoritma manual), Hasil, Analisis & diskusi (3 kalimat klaim–bukti–batasan + kasus gagal), Kesimpulan, Pustaka **gaya Harvard**, serta **3 Lampiran Wajib**: (a) Tabel Scene, (b) Log Kontribusi Mingguan + tautan commit, (c) **Pengungkapan Alat Bantu AI** (alat yang dipakai, untuk apa, bagian mana) | **Fokus 4–6 Des** | `Laporan_Teknis_PCD_Topik6_Kurik.pdf` (maks. 15 hal) |
| 3.3 | Menyusun **Slide Presentasi Akhir (kumpul di LMS sehari sebelum presentasi Minggu 16)** untuk durasi **15 menit presentasi + 10 menit tanya jawab**, serta audit atribusi `"Contains modified Copernicus Sentinel data 2026"` pada seluruh gambar | **Fokus 4–6 Des** | Slide Presentasi Akhir di LMS |
| 3.4 | Lengkapi **Log Kontribusi Mingguan & Formulir Penilaian Sejawat** (Minggu 16), unggah berkas lengkap + `.tif` ke Google Drive, dan tempel tautan Drive final di `README.md` | **Fokus 5–7 Des** | Link Drive di `README.md` + LMS |

---

## 2. Alur Kerja Sisa Hari (4 – 7 Desember 2026 | Paralel Tanpa Blocker)

```mermaid
flowchart LR
    PUSH["Hari Ini (3-4 Des)<br/>Anggota 1 push hasil kalibrasi<br/>(fig03-fig07 & tabel CSV final) ke GitHub"]
    PAR1["4-5 Des (Paralel):<br/>• Anggota 3: Susun Laporan Teknis (maks 15 hal)<br/>  + Lampiran Scene, Kontribusi & AI<br/>• Anggota 2: Cek sitasi Harvard 5 paper & berita<br/>• Anggota 1: Review angka & siapkan demo Colab"]
    PAR2["5-6 Des:<br/>• Semua: Audit atribusi & konsistensi angka<br/>• Upload Laporan Teknis + link GitHub/Drive ke LMS (akhir Mg 15)<br/>• Upload Slide Akhir ke LMS (H-1 Presentasi Mg 16)"]
    PRES["Minggu 16 (7 Des+):<br/>• Presentasi 15 mnt + Tanya Jawab 10 mnt<br/>• Setiap anggota jawab min. 1 pertanyaan<br/>• Isi formulir penilaian sejawat"]

    PUSH --> PAR1 --> PAR2 --> PRES
```

---

## 3. Checklist Kepatuhan Penuh Brief PPTX 2026/2027 (8 Aspek Rubrik)

1. **Perumusan Masalah & Relevansi Isu (10%):**
   - [x] Pertanyaan terukur dijawab dalam satuan fisik (`5.963,69 ha`, `257` komponen, `147` petak terencana).
   - [ ] Sitasi berita Merauke 2026 (*The Jakarta Post*, 6 Okt 2026) ditulis dengan **gaya Harvard** di Laporan Teknis.
2. **Akuisisi & Dokumentasi Data (10%):**
   - [x] Data asli Sentinel-2 L2A diunduh sendiri, AOI GeoJSON ($\le 20\times 20\text{ km}$), tabel scene lengkap, atribusi Copernicus di tiap gambar.
3. **Eksplorasi Dataset (10%):**
   - [x] Statistik per kanal (`min`, `max`, `mean`, `std`, `entropi`), histogram, `%` awan `SCL`, komposit RGB & SWIR (`fig01`), $\ge 3$ grafik beserta kalimat temuan.
4. **Prapemrosesan (15%):**
   - [x] Justifikasi setiap langkah dengan bukti sebelum–sesudah (`SCL masking`, CLAHE vs HE, adu 4 filter spasial dengan PSNR & Sobel di `fig02`).
5. **Pemrosesan & Segmentasi (15%):**
   - [x] Perbandingan kuantitatif 2 metode pada AOI yang sama (`Otsu ΔNDVI` vs `Otsu SWIR/BSI + Non-Rawa`), uji sensitivitas parameter morfologi, plus **Otsu ditulis dari definisi sendiri** dan dicocokkan ke `skimage` (`selisih 0,0`).
6. **Ekstraksi Fitur & Representasi (15%):**
   - [x] Fitur relevan bersatuan fisik (`ha`, `m`), **Kode Rantai Freeman ditulis dari definisi** & dicocokkan ke `cv2.arcLength` (`selisih 0,0000%`), serta peta hasil berlegenda, **batang skala (`2 km`)**, arah Utara, dan atribusi (`fig05`).
7. **Analisis, Evaluasi & Diskusi (15%):**
   - [x] Evaluasi terhadap 200 titik baseline (`IoU`, `Precision`, `Recall`, `F1`, `Accuracy`), penelusuran galat per tahap, 3 kalimat klaim–bukti–batasan, dan 2 contoh kasus gagal nyata dijelaskan.
   - [x] Poin tambahan ML (+10 maks): *K-Means* & *Random Forest* dibagi **per 4 blok kuadran wilayah (`GroupKFold`)**, bukan per piksel acak (`fig06`).
8. **Komunikasi, Reprodusibilitas & Aturan Akademik (10% + 5% Kontribusi):**
   - [x] `README.md` mencantumkan cara menjalankan, versi pustaka, benih acak (`2026`), dan berkas AOI.
   - [ ] Laporan Teknis (maks. 15 hal, gaya Harvard), **Lampiran Pengungkapan Alat Bantu AI**, **Lampiran Log Kontribusi + tautan commit**, **Slide Akhir (H-1)**, dan **Penilaian Sejawat (Minggu 16)**.
