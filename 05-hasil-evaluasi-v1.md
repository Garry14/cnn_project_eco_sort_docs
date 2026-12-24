# Hasil Evaluasi EcoSort v1 (MobileNetV2, TrashNet)

Sumber angka: `sources/training/results/metrics.json`, `threshold.json`, `parity.json`. Seed 42. Test set (378 gambar) dipakai satu kali untuk model terpilih; model dan threshold dipilih dari data validasi.

## Ringkasan

- Akurasi test: **0.899**
- Macro-F1 test: **0.878** (target PRD di atas 0,85)
- Macro-F1 validasi terbaik: 0.874
- Waktu training penuh: 252 detik (GTX 1650), 5 epoch kepala + 12 epoch fine-tuning
- Ukuran model ONNX: 8,5 MB

## Per kelas (test)

| Kelas | Presisi | Recall | F1 | Jumlah |
|---|---|---|---|---|
| kaca | 0.984 | 0.838 | 0.905 | 74 |
| kertas | 0.943 | 0.921 | 0.932 | 89 |
| kardus | 0.964 | 0.885 | 0.923 | 61 |
| plastik | 0.955 | 0.875 | 0.913 | 72 |
| logam | 0.813 | 0.984 | 0.891 | 62 |
| residu | 0.581 | 0.900 | 0.706 | 20 |

## Confusion matrix (test; baris = sebenarnya, kolom = prediksi)

| | kaca | kertas | kardus | plastik | logam | residu |
|---|---|---|---|---|---|---|
| **kaca** | 62 | 0 | 1 | 2 | 8 | 1 |
| **kertas** | 0 | 82 | 1 | 0 | 1 | 5 |
| **kardus** | 0 | 4 | 54 | 1 | 0 | 2 |
| **plastik** | 0 | 1 | 0 | 63 | 3 | 5 |
| **logam** | 1 | 0 | 0 | 0 | 61 | 0 |
| **residu** | 0 | 0 | 0 | 0 | 2 | 18 |

## Threshold "tidak yakin"

Dipilih dari validasi: **0.7** (threshold terendah dengan akurasi prediksi yang diterima minimal 0,95).

- Validasi: 75.1% foto diterima, 95.1% di antaranya benar.
- Test: 71.4% foto diterima, 97.8% di antaranya benar. Sisanya (28.6%) dijawab "tidak yakin, cek manual".

| Threshold | Cakupan (val) | Akurasi diterima (val) |
|---|---|---|
| 0.30 | 100.0% | 88.6% |
| 0.35 | 99.2% | 89.1% |
| 0.40 | 97.6% | 89.4% |
| 0.45 | 93.4% | 90.9% |
| 0.50 | 89.7% | 91.7% |
| 0.55 | 87.6% | 91.8% |
| 0.60 | 83.3% | 94.0% |
| 0.65 | 78.6% | 94.9% |
| 0.70 | 75.1% | 95.1% |
| 0.75 | 69.8% | 97.0% |
| 0.80 | 61.6% | 98.3% |
| 0.85 | 52.9% | 99.0% |
| 0.90 | 40.2% | 99.3% |
| 0.95 | 18.5% | 98.6% |

## Kecocokan Python vs browser

Diuji di Chrome (headless) dengan 24 gambar test: **24 dari 24 prediksi sama**. Selisih probabilitas rata-rata 0,008, maksimum 0,079. Selisih ini berasal dari cara resize canvas browser yang berbeda dari PIL; foto yang confidence-nya sangat dekat dengan threshold bisa berbeda keputusan (yakin vs tidak yakin) antara Python dan browser.

## Catatan yang harus ikut ke presentasi

- **Kelas `residu` paling lemah** (137 gambar, 5,4% data): recall tinggi tetapi presisi rendah. Model terlalu sering menebak `residu` untuk kertas dan plastik. Dugaan penyebabnya class weight yang menaikkan recall kelas kecil (belum diuji). Dampaknya: bahan yang bisa didaur ulang salah masuk residu, sehingga nilai jual fraksinya hilang, tetapi fraksi daur ulang tidak tercemar.
- **Threshold 0,70 menolak sekitar 29% foto test.** Itu harga dari akurasi diterima di atas 97%. Di lapangan petugas akan sering diminta cek manual.
- **Metrik ini dari TrashNet** (latar terang, satu objek, foto studio). Performa dengan kamera ponsel nyata belum diukur; itu butuh foto uji sendiri dan harus dilaporkan terpisah.
- Tiga pasang gambar duplikat lintas kelas (6 file) dikeluarkan sebelum split, sehingga tidak ada kebocoran test.
- Run percobaan singkat (1 epoch) dilakukan untuk menguji skrip; hasilnya dibuang dan tidak dipakai untuk memilih apa pun.
