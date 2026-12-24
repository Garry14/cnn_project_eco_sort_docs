# EcoSort: klasifikasi jenis sampah untuk petugas TPS3R

Final Project Portfolio AI Bootcamp (REA AI Engineering Batch 14).

EcoSort mengenali jenis sampah dari foto kamera ponsel dan menunjukkan **bin tujuan** beserta tingkat keyakinan sistem. Jika tidak yakin, aplikasi menolak menebak dan meminta petugas cek manual. Secara bawaan model berjalan **sepenuhnya di browser** (tanpa server), sehingga foto tidak pernah meninggalkan perangkat. Tersedia juga backend FastAPI opsional (belum di-deploy); jika diaktifkan, foto dikirim ke server dan aplikasi memberi tahu pengguna.

Mesin pemilah fisik tidak dibuat. Perannya disimulasikan oleh keluaran layar (label, confidence, indikator bin). Ini proyek software saja.

## Demo

Hugging Face Space: https://huggingface.co/spaces/grx114/ecosort

> Catatan: Space ini baru dibuka untuk publik setelah uji akhir. Jika tautan menolak akses, berarti masih privat.

## Panduan penggunaan

**Di ponsel atau browser (paling mudah):** buka tautan demo di atas.

1. Tunggu tulisan "Memuat model…" hilang (model 8,9 MB dimuat sekali). Pojok kanan atas harus menampilkan "Model v1.1 · 6 kelas".
2. Ketuk **Mulai Kamera**, izinkan kamera, arahkan ke **satu** sampah dengan cahaya cukup, ketuk **Ambil Foto**. Atau ketuk **Unggah dari file** untuk memakai foto dari galeri.
3. Baca hasil: **Masukkan ke bin** (nama dan warna bin), kelas terdeteksi, dan persentase yakin. **Lihat 3 kemungkinan teratas** menampilkan tiga kelas terdekat.
4. Jika muncul **Tidak yakin, cek manual**, keyakinan tertinggi di bawah 55% dan aplikasi sengaja tidak memberi bin. Periksa sendiri sampahnya.
5. Ketuk **Foto Lagi** untuk sampah berikutnya.

Kalau kamera ditolak, aplikasi menampilkan cara mengizinkannya, dan **Unggah dari file** tetap bisa dipakai. Kamera hanya berfungsi lewat HTTPS atau localhost.

**Dari kode (lokal):** unduh isi Space (`hf download grx114/ecosort --repo-type space --local-dir ecosort`), lalu `cd ecosort && python -m http.server 7860` dan buka http://localhost:7860. Jangan buka `index.html` langsung dari file. Foto diproses di perangkat.

**Memeriksa kode:** backend opsional dan 11 ujinya dijelaskan di `sources/backend/README.md` (`python -m pytest -q`); skrip training ada di `sources/training/`. Kode (training dan backend): https://github.com/Garry14/cnn_project_eco_sort_sources Panduan bergambar untuk juri tersedia sebagai deck terpisah.

## Hasil singkat

Angka lengkap, per kelas, confusion matrix, dan keterbatasannya ada di [05-hasil-evaluasi-v1.md](05-hasil-evaluasi-v1.md). Jangan mengutip angka dari README ini; rujuk dokumen itu.

Hal yang penting diketahui:
- Metrik dihitung pada test set TrashNet (foto studio, satu objek). Performa dengan kamera nyata dilaporkan terpisah dan bisa lebih rendah.
- Aplikasi sengaja menolak sebagian foto ("tidak yakin") demi akurasi jawaban yang diterima.

## Kelas

6 kelas v1: kaca, kertas, kardus, plastik, logam, residu. Setiap kelas dipetakan ke satu bin (pemetaan ada di `model/manifest.json` pada Space, dan masih draf yang belum divalidasi dengan praktik TPS3R). Kelas organik dan B3 direncanakan untuk v2.

## Cara kerja

```
Kamera/Unggah → potong persegi dari tengah → 224x224 → normalisasi ImageNet
  → MobileNetV2 (ONNX, onnxruntime-web, WASM) → softmax
  → confidence >= threshold ? bin tujuan : "tidak yakin, cek manual"
```

- **Model:** MobileNetV2 pretrained ImageNet, transfer learning dua tahap (kepala klasifikasi, lalu fine-tuning blok akhir), augmentasi, class weight, label smoothing.
- **Dataset:** [TrashNet](https://huggingface.co/datasets/garythung/trashnet) (lisensi MIT), 2.527 gambar. Tiga pasang gambar identik yang muncul di dua kelas berbeda dikeluarkan sebelum split. Split 70/15/15 stratified, seed 42.
- **Threshold:** dipilih dari data validasi, bukan dari test set.
- **Mengapa di browser:** Hugging Face Space bertipe Docker dan Gradio di CPU gratis membutuhkan langganan PRO, sedangkan Space statis gratis.

## Isi repo ini (dokumentasi)

| File | Isi |
|---|---|
| [01-diskusi-perencanaan-project.md](01-diskusi-perencanaan-project.md) | Brief, keputusan platform, konsep awal |
| [03-prd.md](03-prd.md) | Product Requirements Document |
| [04-progres-dan-rencana-kerja.md](04-progres-dan-rencana-kerja.md) | Progres, keputusan, rencana kerja |
| [05-hasil-evaluasi-v1.md](05-hasil-evaluasi-v1.md) | Metrik, threshold, kecocokan Python vs browser |
| `assessment_rubric.pdf`, `ai_portfolio.ipynb` | Rubrik dan brief dari penyelenggara |

Kode lain berada di folder terpisah di workspace:

| Folder | Isi | Status |
|---|---|---|
| `space/` | Aplikasi web (HTML, JS, model ONNX, runtime) | Diunggah ke Hugging Face Space |
| `sources/training/` | Skrip EDA, split, training, ekspor ONNX, hasil | Repo git lokal, belum dipublikasikan |
| `sources/backend/` | API FastAPI opsional, uji, Dockerfile | Repo git lokal (sama dengan di atas); teruji lokal, belum di-deploy |

## Mereproduksi hasil

Butuh Python 3.12, GPU NVIDIA (opsional, jauh lebih cepat), dan dataset TrashNet versi resized.

```bash
# 1. Dataset (hf CLI), lalu ekstrak dataset-resized.zip ke data/raw/
hf download garythung/trashnet --repo-type dataset --local-dir data/trashnet

# 2. Lingkungan
python -m venv .venv-train
.venv-train/Scripts/pip install torch torchvision --index-url https://download.pytorch.org/whl/cu124
.venv-train/Scripts/pip install scikit-learn pandas matplotlib onnx onnxruntime pillow numpy

# 3. EDA dan split (hasil: splits.csv, eda-report.md)
cd sources/training
python 01_eda_split.py ../../data/raw/dataset-resized .

# 4. Training (metrik di results/)
python 02_train.py --data ../../data/raw/dataset-resized --out ../../artifacts

# 5. Ekspor ONNX ke Space, perbarui threshold di manifest, uji kecocokan
python 03_export_onnx.py --ckpt ../../artifacts/best.pt --data ../../data/raw/dataset-resized --model-dir ../../space/model
```

Menjalankan aplikasi secara lokal: `python -m http.server 7860` dari folder `space/`, lalu buka http://localhost:7860.

## Keterbatasan

- Dilatih pada foto studio TrashNet; kamera nyata dengan latar berantakan dapat menurunkan akurasi.
- Hanya satu objek per foto; tidak ada deteksi banyak objek.
- Kelas `residu` hanya 137 gambar sehingga metriknya paling tidak stabil.
- Pemetaan bin belum divalidasi dengan praktik TPS3R.
- Belum ada kelas organik dan B3.

## Rencana v2

Tambah kelas organik dan baterai (dataset 12 kelas), foto sendiri dari kamera ponsel untuk menutup selisih domain, dan polesan antarmuka. Karena pemetaan bin dan threshold ada di `manifest.json`, v2 cukup mengganti model dan manifest tanpa mengubah kode aplikasi.

## Lisensi data

TrashNet: lisensi MIT (Gary Thung dan Mindy Yang).
