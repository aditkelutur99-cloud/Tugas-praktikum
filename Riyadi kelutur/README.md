# Praktikum Operasi Matriks

- Nama : Riyadi Kelutur
- NIM  : I.2610019
-Kelas :Sory

## 1. Penjumlahan (jumlah.php)
Data yang dipakai: penjualan 3 produk selama 4 minggu di tiga toko (A, B, dan C).

Keluaran:
```
26  30  29  29
23  20  19  21
50  55  44  53
```

Penjelasan singkat: Kode menjumlahkan elemen yang posisinya sama dari matriks A, B, dan C memakai dua perulangan for bersarang. Hasilnya adalah total penjualan tiap produk per minggu.

## 2. Perkalian (kali.php)
Data yang dipakai: nilai 4 mahasiswa (3 komponen) dikali bobot 25, 35, 40, dan penjualan 3 toko dikali harga 3 produk.

Keluaran:
```
Mahasiswa 1: 79.5
Mahasiswa 2: 81.5
Mahasiswa 3: 83.5
Mahasiswa 4: 71.5
Toko 1: 135000
Toko 2: 143000
Toko 3: 108000
```

Penjelasan singkat: Setiap baris matriks nilai dikali kolom bobot lalu dijumlahkan, dan dibagi 100 untuk nilai akhir. Dengan cara yang sama, penjualan dikali harga menghasilkan pendapatan tiap toko.

## 3. Transpose (transpose.php)
Data yang dipakai: nilai 3 mahasiswa pada 4 mata pelajaran.

Keluaran:
```
78  88  60
82  70  85
90  75  80
65  92  77
Rata-rata mapel 1: 75.33
Rata-rata mapel 2: 79
Rata-rata mapel 3: 81.67
Rata-rata mapel 4: 78
```

Penjelasan singkat: Indeks baris dan kolom ditukar sehingga matriks 3x4 menjadi 4x3. Sekarang satu baris berisi satu mata pelajaran, jadi mudah dihitung rata-ratanya.

## 4. Determinan (determinan.php)
Data yang dipakai: satu matriks 3x3 dan satu matriks 2x2.

Keluaran:
```
Positif = 69, Negatif = 24
Determinan = 45
Jawaban tunggal
Determinan 2x2 = 14
```

Penjelasan singkat: Determinan 3x3 dihitung dengan metode Sarrus, yaitu jumlah 3 diagonal turun ke kanan dikurangi 3 diagonal turun ke kiri. Determinan 2x2 memakai fungsi a*d - b*c. Jika hasilnya bukan 0, jawabannya tunggal.

## Kendala
Awalnya saya salah memberi nama dan menaruh file di GitHub. Saya perbaiki dengan membuat ulang file di dalam folder Riyadi-Kelutur.
