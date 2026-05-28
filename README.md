# ☕ Tomoro Coffee — Google Maps Data Collector

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-Async-green?logo=playwright&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-orange?logo=googlecolab&logoColor=white)
![Data](https://img.shields.io/badge/Branches%20Collected-300+-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

> **Individual Portfolio Project — Data Collection**
> Scraping data cabang Tomoro Coffee dari Google Maps menggunakan Playwright (async), dengan teknik multi-query, adaptive scroll, dan deduplikasi otomatis.

---

## 📌 Latar Belakang

Tomoro Coffee adalah salah satu jaringan kedai kopi dengan pertumbuhan tercepat di Indonesia. Proyek ini bertujuan mengumpulkan data lokasi seluruh cabang Tomoro Coffee secara otomatis dari Google Maps sebagai bagian dari portfolio data collection.

---

## 🎯 Tujuan

- Mengumpulkan data cabang Tomoro Coffee dari berbagai kota di Indonesia
- Mengekstrak informasi: nama cabang, alamat, nomor telepon, koordinat, dan link Maps
- Menghasilkan dataset bersih yang siap digunakan untuk analisis lanjutan

---

## 🔄 Development Journey

Proyek ini dikerjakan secara iteratif melalui tiga versi. Setiap versi adalah hasil evaluasi dan perbaikan dari versi sebelumnya.

| Versi | File | Pendekatan | Hasil |
|---|---|---|---|
| **v1** | `v1_Tomoro_Coffee_Scrap_GMap.ipynb` | Single query `"Tomoro Coffee Jabodetabek"`, scroll via `PageDown` 30x | ~13 unique |
| **v2** | `v2_Tomoro_Coffee_Scrap_GMap_Ultimate.ipynb` | Single query, scroll via JavaScript DOM 40x | ~62 unique |
| **v3** | `v3_Tomoro_Coffee_Scrap_GMap_Ultra.ipynb` | Multi-query 10 kota, adaptive scroll, deduplication, ekstraksi koordinat | **300 unique** |

> Ketiga notebook disertakan agar proses iterasi dan perbaikan dapat ditelusuri secara penuh.

---

## ⚙️ Metode & Teknik (v3 — Ultra)

| Teknik | Keterangan |
|---|---|
| **Multi-Query Scraping** | 10 query terpisah per kota untuk jangkauan maksimal |
| **Adaptive Scroll** | Scroll otomatis berhenti saat feed Maps sudah habis dimuat |
| **Auto-Deduplication** | Menggunakan `set()` untuk mencegah duplikat antar-query |
| **Coordinate Extraction** | Parse latitude & longitude langsung dari URL Google Maps |
| **Incremental Save** | Data disimpan per-baris ke CSV agar aman dari crash sesi |

---

## 🗂️ Struktur Repository

```
tomoro-coffee-gmaps-scraper/
│
├── notebooks/
│   ├── v1_Tomoro_Coffee_Scrap_GMap.ipynb              # Versi pertama
│   ├── v2_Tomoro_Coffee_Scrap_GMap_Ultimate.ipynb     # Versi kedua
│   └── v3_Tomoro_Coffee_Scrap_GMap_Ultra.ipynb        # Versi final
│
├── data/
│   └── Tomoro_Coffee_Realtime_Ultra.csv               # Dataset hasil scraping
│
├── requirements.txt                                    # Dependency Python
├── .gitignore                                          # File yang dikecualikan
└── README.md                                           # Dokumentasi ini
```

---

## 📊 Hasil Dataset

| Kolom | Keterangan |
|---|---|
| `Nama Cabang` | Nama resmi cabang dari Google Maps |
| `Jenis Cabang (direct atau mitra)` | Perlu verifikasi data internal |
| `Nomor Telepon` | Nomor publik (jika tersedia) |
| `Alamat` | Alamat lengkap |
| `Latitude` | Koordinat lintang |
| `Longitude` | Koordinat bujur |
| `Titik Map` | URL Google Maps langsung |

### Statistik Hasil (per run terakhir)

- ✅ **Total cabang terkumpul : 300 cabang unik**
- 🗺️ **Koordinat tersedia      : 100%**
- 📍 **Alamat terisi           : 96.7%**
- 📞 **Nomor telepon tersedia  : 43%**

### Distribusi per Kota

| Kota | Jumlah |
|---|---|
| Jakarta | 83 |
| Tangerang | 38 |
| Bekasi | 34 |
| Surabaya | 31 |
| Depok | 27 |
| Medan | 24 |
| Bandung | 23 |
| Bogor | 18 |
| Yogyakarta | 14 |
| Semarang | 10 |

---

## 🚀 Cara Penggunaan

### 1. Buka di Google Colab
Upload notebook yang diinginkan ke Google Colab secara manual.

> Proyek ini dirancang untuk berjalan di **Google Colab** karena keterbatasan hardware lokal.

### 2. Install Dependency
Cell pertama notebook sudah menangani instalasi otomatis:
```bash
!pip install playwright pandas openpyxl nest_asyncio
!playwright install chromium
!playwright install-deps
```

### 3. Mount Google Drive
Jalankan cell mount Drive, lalu pastikan folder tujuan tersedia:
```
/content/drive/MyDrive/Colab Project/Tomoro Coffee/
```

### 4. Jalankan Notebook
Jalankan semua cell secara berurutan. Output CSV akan tersimpan otomatis ke Google Drive.

---

## 🛠️ Tech Stack

- **Python 3.10+**
- **Playwright** (async) — browser automation & scraping
- **Pandas** — pengolahan dan penyimpanan data
- **nest_asyncio** — kompatibilitas async di Colab
- **Google Colab** — runtime & eksekusi
- **Google Drive** — penyimpanan persistent

---

## ⚠️ Disclaimer

Proyek ini dibuat **untuk tujuan edukasi dan portfolio** semata.
Data yang dikumpulkan bersumber dari informasi publik di Google Maps.
Penggunaan data untuk keperluan komersial tanpa izin pihak terkait bukan tanggung jawab penulis.

---

## 👤 Author

**[Wahid S. Darmadi]**
- GitHub: [@whddarmadi](https://github.com/whddarmadi)
- LinkedIn: [linkedin.com/in/whddarmadi](https://linkedin.com/in/whddarmadi)
- Instagram: [@wahwahcreative] (https://www.instagram.com/wahwahcreative/)

---

*Part of Data Science & AI Portfolio*
