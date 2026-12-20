<?php
// nilai: 4 mahasiswa x 3 komponen
$nilai = [[85,75,80], [70,80,90], [95,85,75], [60,70,80]];
$bobot = [[25], [35], [40]];   // 3 x 1 (persen)
$C = [];
for ($i = 0; $i < 4; $i++) {
    $C[$i][0] = 0;
    for ($k = 0; $k < 3; $k++) {
        $C[$i][0] += $nilai[$i][$k] * $bobot[$k][0];
    }
    $akhir = $C[$i][0] / 100;
    echo "Mahasiswa " . ($i + 1) . ": $akhir\n";
}

// pendapatan 3 toko = penjualan x harga
$jual  = [[12,6,9], [8,11,5], [11,4,7]];
$harga = [[5000], [8000], [3000]];   // 3 x 1
for ($i = 0; $i < 3; $i++) {
    $P = 0;
    for ($k = 0; $k < 3; $k++) {
        $P += $jual[$i][$k] * $harga[$k][0];
    }
    echo "Toko " . ($i + 1) . ": $P\n";
}
