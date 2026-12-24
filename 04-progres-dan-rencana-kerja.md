# Progres dan Rencana Kerja EcoSort

Diperbarui: 2026-12-24. Dokumen ini mencatat apa yang sudah dikerjakan, apa yang tersisa, dan posisi terhadap rencana di `03-prd.md` bagian 14.

## 1. Ringkasan

Model final (v1.1) sudah dilatih, dievaluasi, diekspor, dan terpasang di Space privat. Yang tersisa terutama pekerjaan yang hanya bisa dilakukan pemilik: uji di ponsel, foto sendiri, publikasi Space, folder Drive dan form.

| Bagian | Status |
|---|---|
| Perencanaan dan dokumen (PRD, prototipe, rubrik, deck draf) | Selesai |
| Setup repo dan Space | Selesai (Space masih privat, `sources/` di GitHub `Garry14/cnn_project_eco_sort_sources`) |
| Dataset dan EDA | Selesai |
| Training dan evaluasi | Selesai (macro-F1 test 0,918; akurasi 0,929). Lihat `05-hasil-evaluasi-v1.md` |
| Modul inferensi browser | Selesai; diuji di Chrome, cocok dengan Python (24/24) |
| Frontend | Selesai, diuji di Chrome (desktop, kamera palsu, 24/24 cocok dengan Python); belum diuji di ponsel |
| Deck presentasi dan panduan juri | Selesai dengan angka nyata; sisa placeholder: nama, statistik konteks, temuan uji ponsel, QR |
| Uji ponsel, foto sendiri, publikasi Space, Drive dan form | Belum (pemilik) |

## 2. Sudah dikerjakan

### Perencanaan dan dokumen
- Diskusi awal, pemilihan nama EcoSort, pemetaan ke 8 poin presentasi: `01-diskusi-perencanaan-project.md`.
- Deck presentasi 15 slide (bahasa Indonesia) sesuai rubrik, sudah diisi angka final. Deck kedua: panduan juri (13 slide, cara mencoba aplikasi dari kode).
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
- `space/model/manifest.json`: kelas, threshold 0,55 (dari validasi), model v1.1. Warna dan pemetaan bin masih draf.

### Perubahan setelah catatan awal
- **Preprocessing:** training, ekspor, dan `ecosort.js` kini memotong persegi dari tengah lalu mengecilkan ke 224x224 (sebelumnya diregangkan). Alasannya, frame kamera ponsel berbeda rasio dengan foto TrashNet 4:3.
- **Threshold:** dipilih dari data validasi (threshold terendah dengan akurasi prediksi yang diterima minimal 0,95), bukan 0,6 tetap. Ditulis ke `results/threshold.json` dan ke `manifest.json` saat ekspor.
- **Runtime lokal:** `onnxruntime-web` 1.20.1 disalin ke `space/vendor/ort/` (satu thread, karena Space statis tidak mendukung multi-thread).
- **Frontend:** `space/index.html`, `style.css`, `app.js`. Diuji di Chrome (unggah, kamera palsu, bukan gambar, kamera ditolak) dengan model v1.1 tanpa galat konsol.

### Perbaikan residu dan model final
- Enam konfigurasi dibandingkan hanya di validasi; pemenang D (`--unfreeze-from 5 --ft-epochs 20 --cw-power 0.5`), macro-F1 validasi 0,874 → 0,916. Test: akurasi 0,899 → 0,929, macro-F1 0,878 → 0,918, presisi residu 0,581 → 0,731.
- Threshold baru 0,55: 90,7% gambar test diputuskan otomatis dengan akurasi 96,8%.
- Model v1.1 terpasang di Space (privat).

### Backend opsional (ditambahkan atas permintaan)
- `sources/backend/`: FastAPI, 11 uji otomatis lulus, Dockerfile. Container dibangun dan dijalankan lokal (sehat, non-root, 529 MB).
- Terhubung ke aplikasi web lewat `space/config.js` (`API_BASE`, kosong secara bawaan) dengan fallback otomatis ke model di perangkat. Diuji dalam 6 skenario di Chrome: bawaan, server hidup, server mati, server membalas 500, respons tidak valid, server terlalu lambat.
- **Belum di-deploy.** Space Docker gratis butuh PRO; pilihan hosting menunggu keputusan pemilik (lihat `sources/backend/README.md`).
- Konsekuensi privasi: bila mode server diaktifkan, foto meninggalkan perangkat.

## 3. Posisi terhadap rencana PRD (bagian 14)

| # | Tahap | Status |
|---|---|---|
| 1-2 | Kunci kelas dan dataset; setup repo dan Space | Selesai |
| 3 | EDA dan preprocessing | Selesai |
| 4 | Training dan ekspor ONNX | Selesai (final 390 detik; ONNX 8,9 MB) |
| 5 | Evaluasi | Selesai, termasuk perbaikan residu |
| 6-7 | Modul inferensi browser dan frontend | Selesai dan teruji di Chrome |
| 8 | Deploy Space statis dan uji ponsel | Space terunggah (privat). Uji ponsel dan publikasi belum |
| 9 | Dokumentasi, folder Drive, isi deck | Dokumentasi dan deck selesai; folder Drive dan form belum |

## 4. Yang tersisa (pemilik)

1. **Uji dari ponsel** (kamera belakang) lewat `https://grx114-ecosort.static.hf.space` saat login HF (Space masih privat). Catat latensi.
2. **Foto sendiri:** target 60, minimal 30, dari kamera ponsel. Laporkan terpisah dari metrik test (domain gap). Isi temuan di slide Pelajaran.
3. **Jadikan Space publik** sebelum link dikirim.
4. Folder Google Drive publik dan Google Form.
5. Isi placeholder deck: nama, statistik konteks (sumber resmi), lisensi, angka dampak, QR.
6. Konfirmasi pemetaan bin dengan TPS3R.
7. Tentukan hosting backend (opsional). Kode `sources/` sudah di GitHub `Garry14/cnn_project_eco_sort_sources`.
8. Jawab pertanyaan Soft Deadline.

## 5. Terbuka dan risiko

- **Soft Deadline belum jelas.** Tenggat v1 menurut asumsi PRD adalah Sabtu 2026-12-19. Perlu dikonfirmasi apakah itu setoran akhir atau tengah, dan jam batasnya.
- **`sources/`** sudah di GitHub (`Garry14/cnn_project_eco_sort_sources`).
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
    training/           kode EDA, training, ekspor, hasil evaluasi
    backend/            API FastAPI opsional (repo GitHub terpisah)
  space/                repo git lokal; dideploy ke HF Space grx114/ecosort (lewat hf upload)
  data/                 dataset mentah dan hasil ekstrak (tidak di git)
  artifacts/            checkpoint model hasil training (best.pt final, best_baseline_v1.pt; tidak di git)
  .venv-train/          lingkungan Python training (tidak di git)
```
