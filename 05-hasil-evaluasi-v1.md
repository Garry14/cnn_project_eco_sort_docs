# Hasil Evaluasi EcoSort v1.1 (MobileNetV2, TrashNet)

Sumber angka: `sources/training/results/metrics.json`, `threshold.json`, `parity.json`, `experiments_val_summary.txt`; baseline di `results/baseline_v1_cw1_uf10/`. Seed 42. Model final = konfigurasi D (di bawah), dipilih dari data validasi. Data test (378 gambar) dipakai untuk model final.

## Ringkasan

| | Baseline v1.0 | Final v1.1 |
|---|---|---|
| Akurasi test | 0.899 | **0.929** |
| Macro-F1 test | 0.878 | **0.918** |
| Macro-F1 validasi | 0.874 | 0.916 |
| Threshold "tidak yakin" | 0.70 | **0.55** |
| Cakupan test pada threshold | 71.4% | **90.7%** |
| Akurasi keputusan otomatis (test) | 97.8% | **96.8%** |

Target PRD (macro-F1 di atas 0,85) terpenuhi oleh kedua model. Konfigurasi final: `--unfreeze-from 5 --ft-epochs 20 --cw-power 0.5`, label smoothing 0,1, 5 epoch kepala. Training final 390 detik (GTX 1650). Ukuran ONNX 8,9 MB.

## Per kelas (test), baseline → final

| Kelas | Presisi | Recall | F1 | Jumlah |
|---|---|---|---|---|
| kaca | 0.984 → 0.970 | 0.838 → 0.878 | 0.905 → 0.922 | 74 |
| kertas | 0.943 → 0.943 | 0.921 → 0.921 | 0.932 → 0.932 | 89 |
| kardus | 0.964 → 0.983 | 0.885 → 0.951 | 0.923 → 0.967 | 61 |
| plastik | 0.955 → 0.971 | 0.875 → 0.917 | 0.913 → 0.943 | 72 |
| logam | 0.813 → 0.859 | 0.984 → 0.984 | 0.891 → 0.917 | 62 |
| residu | 0.581 → 0.731 | 0.900 → 0.950 | 0.706 → 0.826 | 20 |

Residu tetap kelas terlemah (presisi 0,731, dari 20 gambar test): banyak sampah kelas lain terbaca residu. Dengan hanya 20 sampel, angka ini bergeser besar oleh beberapa gambar.

## Confusion matrix final (test; baris = sebenarnya, kolom = prediksi)

| | kaca | kertas | kardus | plastik | logam | residu |
|---|---|---|---|---|---|---|
| **kaca** | 65 | 0 | 0 | 1 | 8 | 0 |
| **kertas** | 0 | 82 | 1 | 1 | 1 | 4 |
| **kardus** | 0 | 2 | 58 | 0 | 0 | 1 |
| **plastik** | 1 | 3 | 0 | 66 | 0 | 2 |
| **logam** | 1 | 0 | 0 | 0 | 61 | 0 |
| **residu** | 0 | 0 | 0 | 0 | 1 | 19 |

Kesalahan terbesar: kaca terbaca logam (8 dari 74). Dugaan awal plastik-kaca dan kertas-kardus tidak menjadi masalah utama.

## Threshold "tidak yakin"

Dipilih dari validasi: **0.55** (terendah dengan akurasi keputusan yang diterima minimal 0,95).

- Validasi: 88.6% gambar diputuskan otomatis, 95.8% di antaranya benar.
- Test: 90.7% diputuskan otomatis, 96.8% benar. Sisanya dijawab "tidak yakin, cek manual".

| Threshold | Cakupan (val) | Akurasi diterima (val) |
|---|---|---|
| 0.30 | 99.7% | 92.3% |
| 0.35 | 99.2% | 92.3% |
| 0.40 | 98.1% | 92.7% |
| 0.45 | 95.8% | 93.1% |
| 0.50 | 92.1% | 94.0% |
| 0.55 | 88.6% | 95.8% |
| 0.60 | 87.3% | 96.1% |
| 0.65 | 82.3% | 97.1% |
| 0.70 | 78.6% | 97.6% |
| 0.75 | 74.9% | 98.9% |
| 0.80 | 68.5% | 99.2% |
| 0.85 | 58.5% | 99.5% |
| 0.90 | 44.7% | 99.4% |
| 0.95 | 22.8% | 100.0% |

## Percobaan (hanya data validasi)

Aturan: konfigurasi baru menggantikan baseline hanya jika macro-F1 validasi naik minimal 0,01. Data test tidak dipakai (`--skip-test`).

```
=== A_base: 
VAL macroF1=0.8742 acc=0.8862 | residu P=0.720 R=0.857
=== B_cw05: --cw-power 0.5
VAL macroF1=0.8890 acc=0.9021 | residu P=0.773 R=0.810
=== C_cw0: --cw-power 0
VAL macroF1=0.8943 acc=0.9048 | residu P=0.889 R=0.762
=== D_uf5_cw05_e20: --unfreeze-from 5 --ft-epochs 20 --cw-power 0.5
VAL macroF1=0.9157 acc=0.9233 | residu P=0.857 R=0.857
=== E_uf5_cw1_e20: --unfreeze-from 5 --ft-epochs 20
VAL macroF1=0.8919 acc=0.9074 | residu P=0.692 R=0.857
=== F_ls0_uf7_cw05: --label-smoothing 0 --unfreeze-from 7 --ft-epochs 20 --cw-power 0.5
VAL macroF1=0.9074 acc=0.9206 | residu P=0.810 R=0.810
SELESAI
```

D menang dengan macro-F1 validasi 0,9157 (naik 0,0415 dari A_base 0,8742).

## Catatan jujur

- Enam konfigurasi dibandingkan pada satu set validasi kecil (21 gambar residu), sehingga skor validasi pemenang cenderung optimistis. Angka resmi adalah angka test.
- Baseline sudah dievaluasi di data test sebelum percobaan dimulai. Pemilihan konfigurasi memakai validasi saja, tetapi angka test baseline pernah terlihat.
- Hasil training bisa sedikit berbeda antar perangkat (GPU nondeterministik). Run ulang konfigurasi A dan D pada mesin ini mereproduksi skor validasi yang sama.
- Akurasi pada foto ponsel di lapangan belum diukur (domain gap).

## Kecocokan Python, ONNX, dan browser

- PyTorch vs ONNX: selisih logit maksimum 8,57e-06, argmax cocok 24 dari 24 sampel.
- Browser (Chrome, onnxruntime-web, 24 gambar test): argmax cocok 24 dari 24; selisih probabilitas maksimum 0,0578, rata-rata 0,0059. Tanpa galat konsol.
- Backend: 11 uji lulus, termasuk kecocokan dengan pipeline training.
