# Progres dan Rencana Kerja EcoSort

Diperbarui: 2026-12-19. Dokumen ini mencatat apa yang sudah dikerjakan, apa yang berjalan, apa yang tersisa, dan posisi terhadap rencana di `03-prd.md` bagian 14. Perbarui dokumen ini setiap selesai satu tahap.

## 1. Ringkasan

Fondasi sudah selesai: perencanaan, PRD, prototipe layar, keputusan arsitektur, repo dan Space, dataset terkunci dan ter-split, skrip training dan ekspor teruji. Setelah catatan awal ini, ditambahkan: perbaikan preprocessing (center-crop persegi), kalibrasi threshold dari data validasi, runtime `onnxruntime-web` disalin ke Space, dan frontend asli ditulis (`index.html`, `style.css`, `app.js`). **Training penuh selesai (macro-F1 test 0,878), model sudah diekspor ke ONNX dan frontend sudah diuji di Chrome (headless). Demo publik belum ada karena Space masih privat dan belum diuji dari ponsel.** Hasil lengkap: `05-hasil-evaluasi-v1.md`.

| Bagian | Status |
|---|---|
| Perencanaan dan dokumen (PRD, prototipe, rubrik, deck draf) | Selesai |
| Setup repo dan Space | Selesai (Space masih privat, `sources/` belum repo git) |
| Dataset dan EDA | Selesai |
| Training dan evaluasi | Selesai (macro-F1 test 0,878) |
| Modul inferensi browser | Selesai; diuji di Chrome, cocok dengan Python (24/24) |
| Frontend | Selesai dan diuji di Chrome (desktop, kamera palsu); belum diuji di ponsel |
| Deploy, uji ponsel, dokumentasi akhir, deck | Belum |

## 2. Sudah dikerjakan

### Perencanaan dan dokumen
- Diskusi awal, pemilihan nama EcoSort, pemetaan ke 8 poin presentasi: `01-diskusi-perencanaan-project.md`.
- Deck presentasi 15 slide (bahasa Indonesia) sesuai rubrik. Semua angka masih placeholder `[__]`.
- **PRD v0.2:** `03-prd.md` (persona petugas TPS3R, kebutuhan, spesifikasi layar, risiko). Sudah di GitHub.
- **Prototipe layar** (artifact, bisa diklik): https://claude.ai/artifact/NZnUPm19EyUiVMc6L53rjE. Berisi alur utama dan layar kamera ditolak.

### Keputusan yang sudah diambil
| Keputusan | Pilihan | Alasan |
|---|---|---|
| Pengguna sasaran | Petugas TPS3R, ponsel, mobile-first | Menentukan desain dan bahasa |
| Kelas v1 | 6: kaca, kertas, kardus, plastik, logam, residu | Cocok dengan dataset publik, muat di waktu |
| Dataset v1 | TrashNet saja | Kelas langsung cocok; dataset 12 kelas disimpan untuk v2 (organik, baterai) |
| Arsitektur | Space statis + inferensi di browser (`onnxruntime-web`) | Space Docker dan Gradio gratis butuh PRO (error 402) |
| Desain | Tanpa Figma; spesifikasi di PRD + prototipe HTML | Hemat waktu |
| Versi | v1 batas Sabtu 2026-12-19; v2 sekitar 2-3 hari setelahnya | Dari Anda |

### Repo dan infrastruktur
- **Repo dokumentasi:** `docs/`, remote GitHub `Garry14/cnn_project_eco_sort_docs`. PRD v0.2 sudah di-push (commit `6a5750f`).
- **HF Space:** `grx114/ecosort`, tipe statis, **privat**. Kerangka sudah diunggah. Host: `grx114-ecosort.static.hf.space`.
- **Repo kode Space:** `space/`, git lokal (commit `9a45d23`). Unggah ke HF memakai `hf upload` karena git tidak punya kredensial HF.
- **Lingkungan training:** `.venv-train/` dengan PyTorch 2.6.0 CUDA 12.4. GPU: GTX 1650 (4 GB), terdeteksi dan berfungsi.

### Data
- TrashNet (`garythung/trashnet`, lisensi MIT) terunduh. Versi resized (512x384) diekstrak ke `data/raw/`, 2.527 gambar. Zip asli 3,5 GB masih ada di `data/trashnet/` dan boleh dihapus kalau ruang disk dibutuhkan.
- **Split tetap:** `sources/training/splits.csv`, seed 42, stratified 70/15/15: 1.765 train, 378 val, 378 test. Dicek ulang: hasilnya identik byte demi byte saat dijalankan ulang.
- **Temuan EDA** (`sources/training/eda-report.md`):
  - 3 pasang gambar identik muncul di dua kelas berbeda (label bertentangan). 6 file dikeluarkan dari split. Total dipakai: 2.521.
  - Kelas `residu` hanya 137 gambar (5,4%), 4,3x lebih sedikit dari `kertas`. Ditangani dengan class weight.
  - Dugaan "latar putih" tidak sepenuhnya benar: kecerahan sudut gambar rata-rata 160-188 dari 255. Latarnya terang tapi bervariasi. Gunakan angka ini di slide dataset, bukan klaim "putih".
  - Semua gambar berukuran 512x384.

### Kode
- `sources/training/01_eda_split.py`: EDA, deteksi duplikat, split. Teruji, hasil deterministik.
- `sources/training/02_train.py`: MobileNetV2, 2 tahap (kepala lalu fine-tuning blok akhir), augmentasi, class weight, pemilihan model dari macro-F1 validasi, test set dipakai sekali. **Teruji dengan run singkat (1 epoch per tahap) di GPU; selesai tanpa galat.** Hasil run singkat itu bukan hasil resmi dan sudah dihapus.
- `sources/training/03_export_onnx.py`: ekspor ONNX, cek kecocokan dengan PyTorch, simpan logit sampel untuk uji pencocokan dengan JavaScript. **Teruji:** selisih logit maksimum 9e-06, prediksi sama 24 dari 24. Ukuran model sekitar 8,9 MB.
- `space/ecosort.js`: preprocessing, inferensi, aturan keputusan. Fungsi keputusan (`decide`, threshold, pemetaan bin) teruji di Node. **Belum teruji:** jalur ONNX dan preprocessing canvas di browser (butuh model nyata).
- `space/model/manifest.json`: kelas, threshold 0,6, pemetaan bin. Warna dan pemetaan masih draf.

### Perubahan setelah catatan awal
- **Preprocessing:** training, ekspor, dan `ecosort.js` kini memotong persegi dari tengah lalu mengecilkan ke 224x224 (sebelumnya diregangkan). Alasannya, frame kamera ponsel berbeda rasio dengan foto TrashNet 4:3.
- **Threshold:** dipilih dari data validasi (threshold terendah dengan akurasi prediksi yang diterima minimal 0,95), bukan 0,6 tetap. Ditulis ke `results/threshold.json` dan ke `manifest.json` saat ekspor.
- **Runtime lokal:** `onnxruntime-web` 1.20.1 disalin ke `space/vendor/ort/` (satu thread, karena Space statis tidak mendukung multi-thread).
- **Frontend:** `space/index.html`, `style.css`, `app.js`. Belum diuji di browser; skrip uji Playwright disiapkan tetapi belum dijalankan.

### Backend opsional (ditambahkan atas permintaan)
- `sources/backend/`: FastAPI, 11 uji otomatis lulus, Dockerfile. Container dibangun dan dijalankan lokal (sehat, non-root, 529 MB).
- Terhubung ke aplikasi web lewat `space/config.js` (`API_BASE`, kosong secara bawaan) dengan fallback otomatis ke model di perangkat. Diuji dalam 6 skenario di Chrome: bawaan, server hidup, server mati, server membalas 500, respons tidak valid, server terlalu lambat.
- **Belum di-deploy.** Space Docker gratis butuh PRO; pilihan hosting menunggu keputusan pemilik (lihat `sources/backend/README.md`).
- Konsekuensi privasi: bila mode server diaktifkan, foto meninggalkan perangkat.

## 3. Posisi terhadap rencana PRD (bagian 14)

| # | Tahap | Estimasi PRD | Status |
|---|---|---|---|
| 1 | Kunci kelas dan dataset | 0,5 jam | Selesai |
| 2 | Setup repo GitHub dan Space | 0,5 | Selesai (lihat catatan `sources/` di bagian 5) |
| 3 | EDA dan preprocessing | 1 | Selesai untuk angka dan split. Grafik dan contoh gambar untuk slide belum dibuat |
| 4 | Training dan ekspor ONNX | 1,5-2 | **Selesai** (training 252 detik; ONNX 8,5 MB) |
| 5 | Evaluasi | 0,5-1 | **Selesai** (`05-hasil-evaluasi-v1.md`). Perbaikan residu opsional |
| 6 | Modul inferensi browser | 0,5 | **Selesai** dan teruji |
| 7 | Frontend dari prototipe | 2-3 | **Selesai** (kamera, unggah, hasil, kamera ditolak, galat). Belum diuji di ponsel |
| 8 | Deploy Space statis dan uji ponsel | 0,5-1 | Terunggah ke Space privat. Uji dari ponsel dan publikasi belum |
| 9 | Dokumentasi, folder Drive, isi deck | 1,5 | Belum |

Sisa estimasi dari PRD: sekitar 6,25-8,75 jam kerja aktif (perkiraan, bukan hasil pengukuran).

## 4. Akan dikerjakan, berurutan

1. **Training penuh** (`02_train.py`): sekitar 17 epoch, waktu per epoch belum diukur. Hasilnya `metrics.json` dan `confusion_matrix.png`. Catat durasi run ini.
2. **Ekspor ONNX** (`03_export_onnx.py`) ke `space/model/model.onnx`, naikkan `model_version` di manifest ke `v1.0`.
3. **Uji pencocokan Python vs browser** memakai `results/parity.json`. Kalau prediksi berbeda, perbaiki preprocessing di `ecosort.js`.
4. **Analisis hasil:** kelas yang sering tertukar, per-kelas recall (terutama `residu` yang kecil).
5. **Uji foto sendiri:** minimal 10 foto per kelas dari kamera ponsel. Laporkan terpisah dari metrik test resmi (domain gap).
6. **Bangun frontend** dari prototipe: kamera belakang, unggah file, keadaan memuat, hasil yakin, tidak yakin, kamera ditolak, model gagal dimuat.
7. **Salin runtime `onnxruntime-web` ke Space** supaya demo tidak bergantung pada CDN.
8. **Deploy dan uji dari ponsel** lewat URL `*.hf.space` langsung (bukan iframe). Ukur latensi.
9. **Jadikan Space publik** sebelum link dikirim.
10. **Dokumentasi:** README GitHub yang rapi, folder Google Drive publik, link di form.
11. **Isi deck** dengan angka nyata dan hapus semua placeholder `[__]`.

## 5. Terbuka dan risiko

- **Soft Deadline belum jelas.** Hari ini Sabtu 2026-12-19, tenggat v1 menurut asumsi PRD. Perlu dikonfirmasi apakah itu setoran akhir atau tengah, dan jam batasnya.
- **`sources/` belum repo git.** Kode training belum punya riwayat versi atau cadangan. Perlu diputuskan: repo GitHub sendiri, atau digabung ke repo yang ada.
- **Pemetaan bin dan warna** masih draf, belum divalidasi dengan praktik TPS3R.
- **Domain gap:** akurasi di test set TrashNet akan lebih tinggi dari performa dengan kamera nyata. Karena itu uji foto sendiri wajib.
- **Kelas `residu` kecil (137 gambar):** metriknya akan paling tidak stabil. Jelaskan di slide.
- **Space masih privat.** Lupa mempublikkannya berarti juri tidak bisa membuka demo.
- **Load Meter:** belum ada card yang dicocokkan atau effort yang disubmit. Dilakukan di akhir task.

## 6. Peta folder

```
cnn_project_eco_sort/
  docs/                 repo git, GitHub: dokumentasi (PRD, catatan, rubrik, dokumen ini)
  sources/
    training/           kode EDA, training, ekspor (belum repo git)
  space/                repo git lokal; dideploy ke HF Space grx114/ecosort (lewat hf upload)
  data/                 dataset mentah dan hasil ekstrak (tidak di git)
  artifacts/            checkpoint model hasil training (belum ada; tidak di git)
  .venv-train/          lingkungan Python training (tidak di git)
```
