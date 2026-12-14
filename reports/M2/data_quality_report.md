**M2: DATA QUALITY REPORT**

Exploratory Data Analysis (KMTI21133) · Bobot 10% · Dikumpulkan pada pertemuan 5

**1. Ringkasan**

Laporan ini memeriksa dan membersihkan Sales Transaction v.4a: 536.350 baris dan 8 kolom, setiap baris adalah satu item produk dalam satu transaksi, mencakup 1 Desember 2018 sampai 9 Desember 2019. Tiga masalah terbesar adalah 8.585 baris pembatalan (Quantity negatif, 14,71% transaksi) yang bercampur dengan penjualan, 117 baris Quantity ekstrem (di atas 1.000 unit; 106 baris penjualannya bernilai 6,0% total penjualan) yang menaikkan simpangan baku Quantity dari 28,61 menjadi 216,66, serta 5.200 baris duplikat persis yang tidak bisa dipastikan salah. Keputusan paling berpengaruh adalah menandai, bukan membuang atau mengoreksi: pembatalan, nilai ekstrem, dan duplikat dipertahankan dengan kolom penanda karena tidak ada ID baris maupun konfirmasi pemilik data. Perubahan nilai hanya dilakukan pada hal yang terbukti: format tanggal bulan/hari/tahun, 'Unspecified' menjadi kosong (447 baris), serta EIRE dan RSA diseragamkan. Tidak ada baris dibuang, sehingga baris tetap 536.350 dan sel kosong naik dari 55 menjadi 502. Data layak dianalisis dengan syarat analisis penjualan memisahkan pembatalan, melaporkan hasil dengan dan tanpa nilai ekstrem, serta menghindari membandingkan Desember 2019 (parsial) dengan bulan penuh.

**2. Data dan cara memeriksanya**

**2.1 Asal data**

**2.2 Ukuran dan cakupan**

Data berisi 536.350 baris dan 8 kolom (TransactionNo, Date, ProductNo, ProductName, Price, Quantity, CustomerNo, Country). Satu baris mewakili satu item produk dalam satu transaksi (line item), bukan satu transaksi: terdapat 23.204 transaksi, 3.768 produk, 4.738 pelanggan, dan 38 negara (90,4% baris dari United Kingdom). Rentang waktu 1 Desember 2018 sampai 9 Desember 2019, sehingga Desember 2019 hanya sembilan hari.

**2.3 Cara pemeriksaan**

Pemeriksaan memakai pandas: bentuk dan tipe (shape, info, describe), nilai kosong (isna), duplikat persis (duplicated), jumlah nilai unik per kolom, spasi dan placeholder pada kolom teks, format tanggal diuji dengan dua format (%m/%d/%Y berhasil di seluruh baris, %d/%m/%Y gagal pada 305.704 baris), Price <= 0 dan Quantity = 0 (keduanya 0 baris), kecocokan awalan C pada TransactionNo dengan tanda negatif Quantity (cocok 100%), satu ProductNo satu ProductName (tidak ada pelanggaran), satu TransactionNo satu pelanggan dan satu tanggal (tidak ada pelanggaran), serta satu pelanggan satu negara (tidak ada pelanggaran). Yang belum bisa dilakukan: memeriksa kebenaran nilai terhadap sumber asli, membedakan duplikat sah dari scan ganda (tidak ada ID baris), dan menjalankan cek_m2.py (skrip tidak ada pada berkas yang diterima).

**3. Temuan kualitas data**

**3.1 Pola nilai kosong**



**4. Keputusan pembersihan dan alasannya**

**Keputusan tim**

**Keputusan 1**

**Keputusan 2**



**Keputusan 3**

**Keputusan 4**



**Keputusan 5**



**5. Dampak pembersihan terhadap data**

**5.1 Sebelum dan sesudah**

**5.2 Dampak terhadap sebaran**

Karena keputusan tim berupa penandaan, sebaran tidak bergeser sama sekali pada data bersih. Sebaran baru berubah bila analisis memilih mengeluarkan baris bertanda. Pengaruh terbesar datang dari 117 baris ekstrem (0,02% baris) yang menggerakkan simpangan baku Quantity lebih dari tujuh kali lipat; duplikat hanya menggeser mean sekitar 0,7%. Karena itu analisis lanjutan wajib dilaporkan dengan dan tanpa baris qty_ekstrem.

**6. Keterbatasan**

Kolom yang tidak dapat dipulihkan: Country pada 447 baris ('Unspecified', nilai asli tidak diketahui) dan CustomerNo pada 55 baris. Analisis per negara dan per pelanggan (mis. RFM) tidak mencakup baris tersebut.

Dugaan MNAR: tidak ada kolom dengan kekosongan di atas 5%, dan tidak ada dugaan MNAR yang kuat. Namun harga minimum 5,13 dan hanya 55 CustomerNo kosong tampak tidak lazim untuk data transaksi mentah; bila penyedia sudah menyaring baris, hasil kami hanya berlaku untuk subset itu, dengan arah kesalahan yang tidak bisa ditentukan.

Pemeriksaan belum dapat dilakukan: validasi nilai terhadap sumber asli, pembedaan duplikat sah dari scan ganda (tidak ada ID baris), alasan pembatalan, satuan mata uang Price, serta cek_m2.py (skrip tidak ada pada berkas yang diterima).

Asumsi yang perlu dikonfirmasi ke pemilik data: format tanggal bulan/hari/tahun (terbukti dari data, bukan dokumentasi); EIRE = Ireland dan RSA = South Africa; ambang Quantity ekstrem 1.000 unit; dan selisih harga pembatalan C581484 (6,19) terhadap penjualan 581483 (12,38) yang menyisakan nilai bersih 501.359 dari pesanan yang dibatalkan penuh.

Dampak ke kesimpulan: peringkat produk teratas rentan. Paper Craft Little Birdie (pendapatan 1.002.718, nomor satu pada analisis M1) hampir seluruhnya berasal dari satu transaksi 80.995 unit yang dibatalkan hari itu juga, sehingga peringkat dan total penjualan perlu dihitung dengan dan tanpa baris ekstrem. Desember 2019 (9 hari) tidak sebanding dengan bulan penuh.

**7. Penanganan data pribadi**

**8. Langkah berikutnya**

Analisis univariat Quantity, Price, dan LineTotal (M3) dengan dan tanpa baris qty_ekstrem, memakai skala logaritmik pada histogram.

Hitung ulang peringkat produk, total penjualan, dan rasio pembatalan dengan memisahkan Pembatalan, lalu uji pengaruh transaksi yang dibatalkan penuh pada peringkat M1.

Uji sensitivitas duplikat: ulangi ringkasan utama dengan dan tanpa duplikat_persis.

Tanyakan ke dosen atau pemilik data: sumber dan lisensi, ID baris, harga pembatalan C581484, keabsahan Quantity 80.995 / 74.215 / 12.540, serta arti 'Unspecified' dan 'European Community'.

Lengkapi provenans di README dan dua kolom [ISI] pada laporan ini, lalu jalankan cek_m2.py sebelum mengumpulkan.

**Lampiran A — Cleaning log**

**Lampiran B — Peta keputusan manual**

**Daftar periksa sebelum mengumpulkan**

Seluruh teks petunjuk bercetak miring sudah dihapus

Setiap temuan pada Bagian 3 punya keputusan yang bersesuaian di Bagian 4

Minimal satu keputusan menyebutkan alternatif yang ditolak

Dampak terhadap sebaran ditunjukkan untuk minimal satu kolom

Keterbatasan diisi, dan tidak berbunyi "tidak ada keterbatasan"

Notebook berjalan dari awal sampai akhir setelah Restart and run all

cleaning_log.md ada di akar repositori

data/raw/ tidak berubah dan tidak ikut diunggah

Perintah python cek_m2.py berjalan tanpa status GAGAL