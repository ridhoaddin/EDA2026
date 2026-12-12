# Ngoding Jago
Nama Anggota:
1. Ugroseno Dwi Prakastyo
2. Riddho Addin
3. Muhammad Rayhan Maulana
4. Adbdul Aziz Alfariji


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
│   └── processed/            # hasil pembersihan
├── notebooks/
│   ├── 01_quality.ipynb      # diagnosis kualitas data (M2)
│   ├── 02_cleaning.ipynb     # pembersihan dan validasi (M2)
│   ├── 03_univariate.ipynb   # distribusi, sebaran, outlier (M3)
│   ├── 04_multivariate.ipynb # hubungan antarvariabel (M3)
│   └── 05_advanced.ipynb     # regresi, clustering, PCA (M5)
├── knime/                    # workflow .knwf (M4)
└── reports/
    ├── figures/              # grafik yang dipakai di laporan
    └── ...                   # laporan dan slide
