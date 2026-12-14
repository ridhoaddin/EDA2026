# Cleaning Log

**Tim:** [ISI: nama tim]  
**Dataset:** Sales_Transaction_v_4a.csv  
**Baris mentah:** 536.350 → **baris bersih:** 536.350 (tidak ada baris dibuang; kolom 8 → 16)  
**Terakhir diperbarui:** 14 Desember 2026

---

## Urutan langkah

| # | Langkah | Kolom | Baris terdampak | Keputusan | Alasan |
|---|---|---|---|---|---|
| 1 | Perbaiki tipe data | Date | 536.350 | Teks diubah ke datetime, format bulan/hari/tahun | Format %d/%m/%Y gagal pada 305.704 baris (hari > 12 tidak valid sebagai bulan), sedangkan %m/%d/%Y berhasil pada seluruh baris, jadi urutan bulan-dulu terbukti dari data |
| 2 | Perbaiki tipe data | CustomerNo | 536.295 | float64 diubah ke Int64 (bilangan bulat, boleh kosong) | ID pelanggan bukan besaran hitung; float menampilkan 17490.0 dan bisa salah dibaca sebagai angka. Seluruh nilai terisi adalah bilangan bulat, jadi tidak ada informasi hilang |
| 3 | Buang spasi | TransactionNo, ProductNo, ProductName, Country | 0 | Spasi awal/akhir dibuang dari seluruh kolom teks | Pemeriksaan dijalankan agar groupby dan nunique tidak terpecah; hasilnya 0 baris, jadi bagian ini bersih |
| 4 | Placeholder menjadi kosong | Country | 447 | 'Unspecified' diubah menjadi kosong (NA) | 'Unspecified' berarti negara tidak diketahui, bukan negara. Bila dibiarkan, ia ikut terhitung sebagai satu negara pada groupby dan nunique. Alternatif dipertahankan sebagai kategori ditolak karena tampil sebagai 'negara' pada peringkat kinerja per negara |
| 5 | Seragamkan kategori | Country | 8.105 | 'EIRE' menjadi 'Ireland'; 'RSA' menjadi 'South Africa' | Dua label ini memakai gaya penamaan lain daripada 36 negara lainnya (nama Inggris lengkap). Tidak ada 'Ireland' atau 'South Africa' di data, jadi tidak terjadi penggabungan keliru. Berdasarkan pengetahuan umum, belum dikonfirmasi pemilik data. 'European Community' dan 'Channel Islands' sengaja dibiarkan |
| 6 | Tangani duplikat | Seluruh kolom | 5.200 | Salinan ke-2 dan seterusnya DITANDAI (duplikat_persis=True), tidak dibuang | Tidak ada ID baris, sehingga dua baris kembar bisa berupa scan ganda atau dua item sah. Dari 9.956 pasangan transaksi-produk yang berulang, 5.553 berbeda isi, jadi pengulangan bisa sah. Dampak maksimalnya kecil (sekitar 0,3% total nilai), maka menandai lebih aman daripada menebak |
| 7 | Tangani nilai mustahil | Price, Quantity, TransactionNo | 0 | Tidak ada tindakan: Price<=0 = 0 baris, Quantity=0 = 0 baris, awalan C tidak sesuai tanda Quantity = 0 baris | Pemeriksaan wajib dijalankan dan hasilnya nol. Quantity negatif (8.585 baris) bukan nilai mustahil karena 100% cocok dengan awalan C pada TransactionNo, yaitu pembatalan yang sah dan dipertahankan |
| 8 | Tandai nilai ekstrem | Quantity | 117 | abs(Quantity) > 1000 DITANDAI (qty_ekstrem), tidak dibuang dan tidak dikoreksi | Belum diketahui sah atau salah input. Lima baris bernilai >= 10.000 unit, salah satunya 80.995 unit yang dibatalkan di hari yang sama dengan harga setengahnya. Ambang 1.000 dipilih karena kira-kira 2,3 kali persentil 99,9 (432), dan hanya 0,02% baris |
| 9 | Tangani nilai kosong | CustomerNo, Country | 502 | CustomerNo dan Country dibiarkan kosong, ditambah penanda pelanggan_tercatat | CustomerNo kosong hanya 0,01% dan 98% di antaranya baris pembatalan, jadi kekosongan terkait jenis transaksi (MAR). Mengarang ID pelanggan akan menciptakan pelanggan fiktif; membuang baris menghapus 54 pembatalan |
| 10 | Buat kolom turunan | LineTotal, Pembatalan, Bulan, NamaHari, bulan_parsial | 536.350 | 5 kolom baru: LineTotal=Price*Quantity, Pembatalan, Bulan, NamaHari, bulan_parsial | Hanya bermakna di atas data yang sudah bersih. Desember 2019 hanya sampai tanggal 9, jadi diberi penanda agar tidak dibandingkan dengan bulan penuh |

---

## Peta keputusan manual

| Nilai asal | Diubah menjadi | Dasar keputusan |
|---|---|---|
| EIRE (8.048 baris) | Ireland | EIRE adalah nama Irlandia dalam bahasa Irlandia. Tidak ada "Ireland" di data, jadi tidak terjadi penggabungan keliru. Pengetahuan umum, belum dikonfirmasi pemilik data |
| RSA (57 baris) | South Africa | Singkatan Republic of South Africa. Tidak ada "South Africa" di data. Pengetahuan umum, belum dikonfirmasi pemilik data |
| Unspecified (447 baris, 13 transaksi) | (kosong) | Berarti negara tidak diketahui, bukan nama negara. Dibiarkan kosong agar tidak terhitung sebagai negara |

---

## Yang sengaja TIDAK diubah

| Masalah | Mengapa dibiarkan | Akibat bagi analisis |
|---|---|---|
| Quantity negatif / pembatalan (8.585 baris, 3.414 transaksi = 14,71%) | Bukan nilai mustahil: 100% cocok dengan awalan C pada TransactionNo. Pembatalan adalah bahan pertanyaan analisis | Analisis penjualan harus memisahkan baris Pembatalan = True, atau hasilnya bercampur antara penjualan dan pembatalan |
| Quantity ekstrem > 1.000 (117 baris), hanya ditandai | Belum diketahui sah atau salah input; mengoreksi berarti menebak | Mengeluarkan 117 baris (0,02%) menurunkan std Quantity dari 216,66 menjadi 28,61. 106 baris penjualan ekstrem = 6,0% nilai penjualan. Peringkat produk teratas terdistorsi: Paper Craft Little Birdie (1.002.718) berasal dari satu transaksi 80.995 unit yang dibatalkan di hari yang sama |
| Duplikat persis (5.200 baris, 2.013 transaksi), hanya ditandai | Tidak ada ID baris; pengulangan bisa sah (5.553 dari 9.956 pasangan transaksi-produk berulang berbeda isi) | Bila semuanya salinan, total penjualan terlalu tinggi sekitar 0,29%; uji sensitivitas di M3 |
| CustomerNo kosong (55 baris, 36 transaksi) | Mengarang ID menciptakan pelanggan fiktif; membuang baris menghapus 54 pembatalan | Analisis per pelanggan (mis. RFM) tidak mencakup 55 baris ini |
| Country "European Community" (58 baris) dan "Channel Islands" (629 baris) | Bukan negara berdaulat, tetapi bukan placeholder; pemetaan ke negara tertentu akan menebak | Perlu disebut bila peringkat negara dilaporkan |
| Desember 2019 parsial (hanya sampai 9 Desember, 25.361 baris) | Itu batas cakupan data, bukan kesalahan | Tren bulanan akhir tampak turun; diberi penanda bulan_parsial |

---

## Pertanyaan yang belum terjawab

- [ ] Asal data: sumber, tautan, tanggal pengambilan, lisensi, dan kalimat sitasi belum tercatat
- [ ] Adakah ID baris/nomor urut item? Tanpanya, baris kembar tidak bisa dipastikan scan ganda atau item sah
- [ ] Mengapa pembatalan C581484 dihargai 6,19 padahal penjualan asli 581483 dihargai 12,38 (80.995 unit)? Selisih ini menyisakan nilai bersih 501.359 dari pesanan yang dibatalkan penuh
- [ ] Apakah Quantity 80.995, 74.215, dan 12.540 sah?
- [ ] Apa arti "Unspecified" dan "European Community"? Satuan mata uang Price juga belum diketahui
- [ ] Apakah data sudah disaring penyedia? Harga minimum 5,13 dan hanya 55 CustomerNo kosong terlihat tidak lazim untuk data transaksi mentah

---

## Dampak keseluruhan

| Ukuran | Sebelum | Sesudah | Catatan |
|---|---|---|---|
| Jumlah baris | 536.350 | 536.350 | Tidak ada baris dibuang |
| Jumlah kolom | 8 | 16 | 8 kolom baru: penanda (duplikat_persis, qty_ekstrem, pelanggan_tercatat, bulan_parsial) dan turunan (LineTotal, Pembatalan, Bulan, NamaHari) |
| Total sel kosong | 55 | 502 | Bertambah 447 karena "Unspecified" kini jujur mengaku kosong |
| Baris duplikat | 5.200 | 5.200 | Ditandai, tidak dibuang (kolom duplikat_persis) |
| Kategori pada kolom kunci (Country) | 38 | 37 | "Unspecified" menjadi kosong; EIRE dan RSA hanya berganti nama |

---

## Reproduktibilitas

- [x] Notebook berjalan dari awal sampai akhir (sudah diuji lewat nbconvert, 0 galat; ulangi Restart and run all di Colab)
- [x] Pembersihan dibungkus dalam satu fungsi `bersihkan()`; dijalankan dua kali menghasilkan data identik
- [ ] `data/raw/` tidak berubah dan tidak ikut diunggah (baris `data/raw/` sudah ada di `.gitignore` paket; pastikan ikut di-commit)
- [x] Hasil tersimpan di `data/processed/`
- [ ] `python cek_m2.py` berjalan tanpa status GAGAL (skrip tidak ada di berkas yang diterima, belum dijalankan)
