# Ngoding Jago

**Nama Anggota Kelompok**

| NIM | Nama |
|-------|-----------------|
| **0110225102** | Ugroseno Dwi Prakastyo |
| **0110225119** | Ridho Addin |
| **0110225071** | Muhammad Rayhan Maulana |
| **0110225133** | Adbdul Aziz Alfariji |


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
│   │   ├── kelompok/         # berisi data kelompok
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
│   ├── M1/                   # Notebook Pertemuan 2
│   ├── M2/                   # Notebook Pertemuan 5
│   ├── M3/                   # Notebook Pertemuan...
│   ├── M4/                   # Notebook Pertemuan...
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
    ├── M1/                   # Laporan 1 Pertemuan 2
    ├── M2/                   # Laporan 2 Pertemuan 5
    ├── M3/                   # Laporan 3 Pertemuan...
    ├── M4/                   # Laporan 4 Pertemuan...
    └── ...                   # laporan dan slide
