<?php
// penjualan 3 produk x 4 minggu, tiga toko
$A = [[14,16,9,18], [8,6,11,10], [24,21,19,27]];
$B = [[7,10,12,8], [9,5,6,4], [16,22,14,20]];
$C = [[5,4,8,3], [6,9,2,7], [10,12,11,6]];   // Toko C
$T = [];
for ($b = 0; $b < 3; $b++) {
    for ($k = 0; $k < 4; $k++) {
        $T[$b][$k] = $A[$b][$k] + $B[$b][$k] + $C[$b][$k];
    }
}
foreach ($T as $baris) {
    echo implode("\t", $baris) . "\n";
}
