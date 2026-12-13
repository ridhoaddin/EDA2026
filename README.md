# Ngoding Jago
| NO | NAMA | NIM |
|-------|-----------------|
| 1 | Ugroseno Dwi Prakastyo | |
| 2 | Riddho Addin | 0110225119 |
| 3 | Muhammad Rayhan Maulana | |
| 4 | Adbdul Aziz Alfariji | |

| Topik | Yang Dipelajari |
|-------|-----------------|
| **Statistik & Probabilitas** | Dasar statistik deskriptif, distribusi data, dan probabilitas sebagai fondasi ML |
| **Regresi Linear** | Memprediksi nilai kontinu, evaluasi model (MSE, RMSE, R²) |
| **Regresi Logistik** | Klasifikasi biner, probabilitas kelas, confusion matrix |
| **Decision Tree** | Model klasifikasi berbasis aturan pohon keputusan |
| **Random Forest** | Ensemble dari banyak decision tree untuk hasil yang lebih stabil |
| **Support Vector Machine (SVM)** | Klasifikasi dengan hyperplane dan kernel |
| **Naive Bayes** | Klasifikasi probabilistik berdasarkan teorema Bayes |
| **K-Nearest Neighbors (KNN)** | Klasifikasi berdasarkan kedekatan data (jarak) |
| **K-Means** | Clustering data tanpa label (unsupervised learning) |
| **Artificial Neural Network (ANN)** | Jaringan saraf tiruan: layer, bobot, fungsi aktivasi, dan proses pelatihan (backpropagation) |


**Dokumentasi Dataset: Sales Transaction v.4a.csv**

1. **Nama sumber:**
   Gabriel Ramos / Toko Ritel Daring Berbasis London (Kaggle)

2. **Tautan atau nama instansi:**
   https://www.kaggle.com/datasets/gabrielramos87/an-online-shop-business

3. **Tanggal pengambilan:**
   28 September 2026

4. **Lisensi atau nomor surat izin:**
   CC0: Public Domain (Bebas digunakan untuk keperluan publik dan edukasi tanpa hak cipta)

5. **Kalimat sitasi:**
   Ramos, G. (2022). E-commerce Business Transaction: Sales Transaction v.4a.csv [Data set]. Kaggle. https://www.kaggle.com/datasets/gabrielramos87/an-online-shop-business


## Struktur Repo

```text
├── README.md                 # tujuan, pertanyaan analisis, cara menjalankan, pembagian peran
├── requirements.txt          # daftar pustaka beserta versinya
├── data_dictionary.md        # kamus data: nama, tipe, satuan, deskripsi, sumber
├── cleaning_log.md           # catatan setiap keputusan pembersihan
├── AI_usage_log.md           # catatan penggunaan AI generatif
├── data/
│   ├── raw/                  # data asli, TIDAK PERNAH diubah
│   │   ├── P02/              # raw pertemuan 2
│   │   ├── P03/              # raw pertemuan 3
│   │   ├── P04/              # raw pertemuan 4
│   │   ├── P05/              # raw pertemuan 5
│   │   └── P10/              # raw pertemuan 10
│   └── processed/            # hasil pembersihan
│       ├── P02/              # processed pertemuan 2
│       ├── P03/              # processed pertemuan 3
│       ├── P04/              # processed pertemuan 4
│       ├── P05/              # processed pertemuan 5
│       └── P10/              # processed pertemuan 10
├── notebooks/
│   ├── M1/                   # 1
│   ├── M2/                   # 2
│   ├── M3/                   # 3
│   ├── M4/                   # 4
│   ├── P02/                  # Notebook pertemuan 2
│   ├── P03/                  # Notebook pertemuan 3
│   ├── P04/                  # Notebook pertemuan 4
│   ├── P05/                  # Notebook pertemuan 5
│   ├── P10/                  # Notebook pertemuan 10
│   ├── 04_multivariate.ipynb # hubungan antarvariabel (M3)
│   └── 05_advanced.ipynb     # regresi, clustering, PCA (M5)
├── knime/                    # workflow .knwf (M4)
│   ├── kelompok              # workflow .knwf kelompok
│   └── mandiri               # workflow .knwf mendiri
└── reports/
    ├── figures/              # grafik yang dipakai di laporan
    └── ...                   # laporan dan slide
