<?php
// nilai: 3 mahasiswa x 4 mapel
$A = [[78,82,90,65], [88,70,75,92], [60,85,80,77]];
$AT = [];
for ($b = 0; $b < 3; $b++) {
    for ($k = 0; $k < 4; $k++) {
        $AT[$k][$b] = $A[$b][$k];
    }
}
// hasil: 4 mapel x 3 mahasiswa
foreach ($AT as $baris) {
    echo implode("\t", $baris) . "\n";
}
// rata-rata tiap mapel
foreach ($AT as $i => $baris) {
    echo "Rata-rata mapel " . ($i + 1) . ": " . round(array_sum($baris) / 3, 2) . "\n";
}
