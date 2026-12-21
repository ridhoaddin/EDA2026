# Kamus Data

Kamus data proyek **Analisis Data Transaksi Penjualan (`Sales Transaction v.4a`)** disusun mengikuti struktur template `TEMPLATE_Kamus_Data.csv`.

## Informasi Umum

| Item | Keterangan |
|---|---|
| Nama dataset | `Sales Transaction v.4a.csv` |
| Sumber data | Gabriel Ramos / Toko Ritel Daring Berbasis London ([Kaggle](https://www.kaggle.com/datasets/gabrielramos87/an-online-shop-business)) — Lisensi CC0: Public Domain |
| Lokasi file mentah | `data/raw/Kelompok/Sales Transaction v.4a.csv.zip` |
| Lokasi file olahan | `data/processed/` |
| Tanggal diperoleh | 28 September 2026 |
| Pembuat kamus | Tim Ngoding Jago (Ugroseno Dwi Prakastyo, Ridho Addin, Muhamad Rayhan Maulana, Abdul Aziz Al Fariji) |
| Dimensi & satuan baris | 536.350 baris × 8 kolom mentah (16 kolom setelah pembersihan M2); 1 baris = 1 item produk dalam 1 transaksi (*line item*) |
| Cakupan waktu | 1 Desember 2018 – 9 Desember 2019 |

---

## Definisi Kolom Dataset Utama (`Sales Transaction v.4a.csv`)

| nama_kolom | deskripsi | tipe_data | skala_pengukuran | satuan | contoh_nilai | nilai_kosong | sumber | kategori_data_pribadi | tindakan_penanganan | catatan |
|---|---|---|---|---|---|---|---|---|---|---|
| `TransactionNo` | Kolom ini merekam kode pengenal unik untuk setiap transaksi penjualan atau pembatalan. | string | nominal | — | `581482` | tidak, 0 | `Sales Transaction v.4a.csv` | bukan data pribadi | pertahankan | 23.204 transaksi unik; awalan `C` (mis. `C581484`) menandakan pembatalan sebanyak 8.585 baris (100% cocok dengan `Quantity < 0`). |
| `Date` | Kolom ini merekam tanggal terjadinya transaksi penjualan atau pembatalan. | date | interval | tanggal (`MM/DD/YYYY`) | `12/9/2019` | tidak, 0 | `Sales Transaction v.4a.csv` | bukan data pribadi | pertahankan | Pada file mentah bertipe string format bulan/hari/tahun (`%m/%d/%Y`); cakupan 1 Des 2018 – 9 Des 2019 (305 tanggal unik; Des 2019 hanya 9 hari). |
| `ProductNo` | Kolom ini merekam kode pengenal unik (SKU) untuk setiap produk yang ditransaksikan. | string | nominal | — | `22485` | tidak, 0 | `Sales Transaction v.4a.csv` | bukan data pribadi | pertahankan | 3.768 produk unik (termasuk kode alfanumerik); berpasangan 1-ke-1 secara konsisten dengan `ProductName`. |
| `ProductName` | Kolom ini merekam nama deskriptif dari produk yang dibeli atau dibatalkan. | string | nominal | — | `Set Of 2 Wooden Market Crates` | tidak, 0 | `Sales Transaction v.4a.csv` | bukan data pribadi | pertahankan | 3.768 nama produk unik; bersih dari spasi awal/akhir dan konsisten 1-ke-1 dengan `ProductNo`. |
| `Price` | Kolom ini merekam harga satuan produk pada saat transaksi terjadi. | float | rasio | mata uang (tidak terdokumentasi di sumber) | `21.47` | tidak, 0 | `Sales Transaction v.4a.csv` | bukan data pribadi | pertahankan | Rentang 5,13 – 660,62 (median 11,94; 0 baris `<= 0`). Catatan kasus khusus: `C581484` berharga 6,19 vs 12,38 pada transaksi `581483`. |
| `Quantity` | Kolom ini merekam jumlah unit produk yang dibeli atau dibatalkan dalam satu baris item transaksi. | int | rasio | unit | `12` | tidak, 0 | `Sales Transaction v.4a.csv` | bukan data pribadi | pertahankan | Rentang -80.995 s.d. 80.995 (median 3; 0 baris bernilai 0). Nilai negatif (8.585 baris) adalah pembatalan; 117 baris dengan `|Quantity| > 1.000` ditandai sebagai nilai ekstrem. |
| `CustomerNo` | Kolom ini merekam nomor pengenal unik pelanggan yang melakukan transaksi. | int | nominal | — | `17490` | ya, 55 baris (0,01%) | `Sales Transaction v.4a.csv` | bukan data pribadi | pertahankan | 4.738 pelanggan unik (12004–18287); terbaca `float64` di CSV mentah karena 55 nilai kosong (36 transaksi UK, 54 di antaranya pembatalan) dan diubah ke `Int64` saat pembersihan. ID anonim tanpa nama/kontak. |
| `Country` | Kolom ini merekam negara asal pelanggan atau negara tempat transaksi tercatat. | string | nominal | — | `United Kingdom` | tidak di file mentah (0); 447 baris `'Unspecified'` diubah menjadi NA saat pembersihan | `Sales Transaction v.4a.csv` | bukan data pribadi | pertahankan | 38 nilai unik di file mentah (90,44% United Kingdom); pada pembersihan M2, `'Unspecified'` (447 baris) menjadi NA, `'EIRE'` (8.048) → `'Ireland'`, `'RSA'` (57) → `'South Africa'`, menjadi 37 kategori. |

---

## Definisi Kolom Turunan & Penanda Kualitas (Hasil Pembersihan M2)

Kolom berikut ditambahkan pada tahap pembersihan M2 (lihat [`reports/M2/cleaning_log.md`](reports/M2/cleaning_log.md)) sehingga jumlah kolom meningkat dari 8 menjadi 16 tanpa membuang baris.

| nama_kolom | deskripsi | tipe_data | skala_pengukuran | satuan | contoh_nilai | nilai_kosong | sumber | kategori_data_pribadi | tindakan_penanganan | catatan |
|---|---|---|---|---|---|---|---|---|---|---|
| `LineTotal` | Kolom ini merekam total nilai transaksi per baris item (`Price × Quantity`). | float | rasio | mata uang (mengikuti `Price`) | `257.64` | tidak, 0 | Turunan M2 (`Price`, `Quantity`) | bukan data pribadi | pertahankan | Bernilai negatif pada baris pembatalan (`Quantity < 0`). |
| `Pembatalan` | Kolom ini menandai apakah baris item merupakan transaksi pembatalan (`Quantity < 0`). | bool | nominal | — | `False` | tidak, 0 | Turunan M2 (`Quantity`, `TransactionNo`) | bukan data pribadi | pertahankan | 8.585 baris bernilai `True` (14,71% dari 23.204 transaksi); selalu pisahkan saat menghitung penjualan bersih. |
| `Bulan` | Kolom ini merekam periode tahun dan bulan terjadinya transaksi (`YYYY-MM`). | date | ordinal | bulan-tahun | `2019-12` | tidak, 0 | Turunan M2 (`Date`) | bukan data pribadi | pertahankan | Digunakan untuk agregasi tren penjualan dan pembatalan bulanan. |
| `NamaHari` | Kolom ini merekam nama hari terjadinya transaksi dalam bahasa Inggris. | string | nominal | hari | `Monday` | tidak, 0 | Turunan M2 (`Date`) | bukan data pribadi | pertahankan | Dihasilkan dari `Date.dt.day_name()` untuk analisis pola transaksi harian. |
| `duplikat_persis` | Kolom ini menandai baris salinan kedua dan seterusnya yang identik pada seluruh 8 kolom mentah. | bool | nominal | — | `False` | tidak, 0 | Penanda M2 (seluruh kolom mentah) | bukan data pribadi | pertahankan | 5.200 baris bernilai `True` (2.013 transaksi); dipertahankan karena tidak ada ID baris untuk membedakan scan ganda dan item sah. |
| `qty_ekstrem` | Kolom ini menandai baris dengan kuantitas ekstrem (`abs(Quantity) > 1000`). | bool | nominal | — | `False` | tidak, 0 | Penanda M2 (`Quantity`) | bukan data pribadi | pertahankan | 117 baris bernilai `True` (0,02% baris); analisis lanjutan wajib melaporkan hasil dengan dan tanpa baris ini. |
| `pelanggan_tercatat` | Kolom ini menandai apakah `CustomerNo` pada baris transaksi terisi atau kosong. | bool | nominal | — | `True` | tidak, 0 | Penanda M2 (`CustomerNo`) | bukan data pribadi | pertahankan | 55 baris bernilai `False` (54 di antaranya baris pembatalan); analisis berbasis pelanggan (mis. RFM) hanya memakai baris `True`. |
| `bulan_parsial` | Kolom ini menandai baris yang berada pada bulan Desember 2019 yang tidak penuh (1–9 Des 2019). | bool | nominal | — | `True` | tidak, 0 | Penanda M2 (`Date`) | bukan data pribadi | pertahankan | 25.361 baris bernilai `True`; jangan bandingkan langsung total Desember 2019 dengan bulan penuh lainnya. |

---

## Catatan Kualitas & Privasi Data

- **Tidak ada baris yang dibuang saat pembersihan:** Jumlah baris tetap **536.350**; total sel kosong bertambah dari 55 menjadi 502 setelah 447 nilai placeholder `'Unspecified'` pada `Country` diubah menjadi `NA`.
- **Privasi data:** Dataset tidak mengandung pengenal langsung manusia (nama, NIK, nomor telepon, email, atau alamat). `CustomerNo` dan `TransactionNo` adalah kode pengenal anonim/pseudonim yang dipertahankan untuk kebutuhan agregasi transaksi dan analisis pelanggan.
- **Keterbatasan utama:** Satuan mata uang `Price` belum terdokumentasi di sumber; label `'European Community'` (58 baris) dan `'Channel Islands'` (629 baris) tetap dipertahankan apa adanya agar tidak menebak pemetaan negara.
- **Aturan file:** Jangan ubah dataset mentah di `data/raw/`; seluruh transformasi dilakukan pada salinan di `data/processed/`.
