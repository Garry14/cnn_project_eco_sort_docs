# Diskusi Perencanaan Project: EcoSort (Klasifikasi Sampah dengan CNN)

Catatan percakapan perencanaan untuk Final Project Portfolio AI Bootcamp (REA AI Engineering Batch 14). Sumber brief: `ai_portfolio.ipynb`.

---

## 1. Isi Brief `ai_portfolio.ipynb`

Notebook ini hanya berisi instruksi (tidak ada sel kode yang harus diisi). Sel terakhir kosong.

### Yang diminta
Membuat **satu aplikasi/model AI nyata** dengan topik bebas (teks, gambar, suara, atau multimodal).

Contoh ide di brief:
1. Analisis sentimen
2. Chatbot
3. Predictive text
4. Klasifikasi gambar (bunga/buah)
5. Klasifikasi artikel berita
6. Sistem rekomendasi
7. Deteksi penyakit tanaman
8. Pengenalan ekspresi wajah
9. Interpretasi rontgen dada
10. Klasifikasi makanan (misalnya makanan Indonesia)
11. Pengenalan rambu lalu lintas

### Yang dikumpulkan
- **Model dan aplikasi** diunggah ke Hugging Face atau GitHub pribadi.
- **Folder Google Drive** berisi semua file (kode, laporan, dokumen), diset **public**. Link dicantumkan di "Student Identity" dan sebagai parameter terakhir fungsi `submit`. Catatan: bagian "Student Identity" dan fungsi `submit` tidak ada di notebook ini, kemungkinan sisa template.
- **Link portfolio dan presentasi** dikirim lewat Google Form "Final Project REA AI Engineering Batch 14".

### Isi presentasi yang wajib
- Tujuan model
- Deskripsi lengkap model
- Metrik evaluasi
- Ringkasan dataset: sumber, pre-processing, insight
- Metodologi pengembangan
- Tantangan, cara mengatasi, dan pelajaran
- Saran perbaikan ke depan
- **Link demo yang berfungsi**

### Penilaian
Dinilai manual. Beberapa peserta terpilih presentasi di depan panel juri.

---

## 2. Keputusan Platform: GitHub vs Hugging Face

**Kesimpulan: pakai keduanya dengan pembagian peran.**

| Platform | Peran |
|---|---|
| **GitHub** | Kode, notebook, script training, README, riwayat commit (bukti proses kerja) |
| **Hugging Face** | Bobot model dan demo (Spaces dengan Gradio/Streamlit) |

Jika harus memilih satu: **Hugging Face**, karena satu repo Space memuat kode, model, dan demo sekaligus sehingga syarat "upload model + aplikasi" dan "link demo" terpenuhi dengan satu link.

Folder `cnn_project` belum menjadi repo git. Langkah awal: `git init`, lalu push ke GitHub, dan tambahkan Spaces sebagai remote kedua.

### Hugging Face: Bucket atau Spaces?
**Spaces.**
- **Spaces**: menjalankan aplikasi demo (Gradio/Streamlit), menghasilkan link demo yang berfungsi. Bobot model bisa disimpan di repo Space.
- **Buckets**: penyimpanan file mentah (checkpoint, data) tanpa versioning git dan tanpa aplikasi. Tidak memenuhi syarat demo.
- Opsional: repo **Model** terpisah agar model tampil mandiri. Untuk tugas ini satu Space sudah cukup.

### Apakah satu Space bisa terdiri dari 2 repo (dokumentasi + source code)?
**Tidak.** Satu Space adalah satu repo git. Pembagian yang disarankan:
- **GitHub**: repo dokumentasi (README panjang, laporan, slide, notebook eksplorasi)
- **HF Space**: repo source code (`app.py`, `requirements.txt`, bobot model)

Alternatif jika ingin semuanya di Hugging Face: **Space** untuk kode dan demo, **Model repo** untuk bobot dan model card sebagai dokumentasi. Dokumentasi di GitHub cukup mencantumkan link ke Space.

---

## 3. Deskripsi Project

Pendeteksi jenis sampah. Visi awal: kamera mendeteksi sampah yang masuk, sistem mengklasifikasikan ke kategori tertentu, lalu mesin memilah berdasarkan hasil klasifikasi tersebut.

Karena portfolio ini hanya software (tanpa hardware/robotik), bagian mesin disimulasikan.

### 3.1 Judul project

Opsi:
- **EcoSort: Klasifikasi Jenis Sampah Real-Time dengan CNN**
- **SmartSort: Sistem Pemilah Sampah Otomatis Berbasis Computer Vision**
- **WasteVision: Deteksi dan Rekomendasi Tempat Sampah via Kamera**

**Rekomendasi: EcoSort.** Singkat, mudah diingat, subjudul menjelaskan teknologinya.

### 3.2 Konsep tanpa hardware

Mesin pemilah diganti **simulasi keluaran sistem**. Pipeline inti tetap sama:

```
Kamera/Upload → Preprocessing → CNN → Kategori + confidence → Keputusan bin
```

- **Input**: webcam langsung di browser (Gradio mendukung `source="webcam"`) dan opsi upload foto.
- **Output pengganti mesin**: label kategori, skor confidence, dan indikator "Masuk ke Bin: Organik / Anorganik / B3 / dst." dalam bentuk visual (ikon bin berwarna).
- **Fallback**: jika confidence di bawah ambang (misalnya 60%), tampilkan "Tidak yakin, perlu pengecekan manual". Ini meniru perilaku mesin sungguhan.
- **Hardware sebagai future work**: keluaran sistem dapat dihubungkan ke aktuator (servo/konveyor lewat Raspberry Pi/Arduino) tanpa mengubah modelnya.

Sistem yang dibangun tetap utuh. Yang tidak ada hanya aktuator fisiknya.

### 3.3 Pemetaan ke poin presentasi

| Poin presentasi | Isi untuk project ini |
|---|---|
| **Objektif** | Mengklasifikasikan sampah dari gambar kamera agar pemilahan bisa diotomatisasi, mengurangi kesalahan pemilahan manual, dan mendukung daur ulang. |
| **Deskripsi model** | CNN dengan transfer learning (misalnya MobileNetV2 atau ResNet50) yang di-fine-tune untuk N kelas sampah. MobileNetV2 dipilih jika ingin ringan dan cepat di Spaces. |
| **Metrik** | Accuracy, precision, recall, F1-score per kelas, dan confusion matrix. Recall kelas B3/berbahaya paling penting. |
| **Dataset** | Sumber: TrashNet atau Garbage Classification (Kaggle). Pre-processing: resize, normalisasi, augmentasi (flip, rotasi, brightness). Insight: distribusi kelas dan kelas yang sering tertukar (misalnya plastik vs kaca). |
| **Metodologi** | Pengumpulan data → EDA → augmentasi → split train/val/test → transfer learning → fine-tuning → evaluasi → deployment ke Spaces. |
| **Tantangan** | Kelas tidak seimbang, objek mirip antar kelas, kondisi cahaya dan latar berbeda dengan kamera nyata, overfitting. Solusi: augmentasi, class weight, fine-tuning bertahap. |
| **Perbaikan ke depan** | Object detection (YOLO) untuk banyak sampah sekaligus, integrasi hardware (servo/konveyor), dataset lokal Indonesia, deploy ke edge device. |
| **Link demo** | Hugging Face Space dengan input webcam dan upload. |

---

## 4. Catatan dan Pertanyaan Terbuka

- Dataset publik umumnya hanya punya sekitar 6 kelas (kaca, kertas, kardus, plastik, logam, residu). Kategori **organik** dan **B3** sering tidak tersedia. **Daftar kelas harus diputuskan sebelum memilih dataset.**
- Tawaran lanjutan: menentukan dataset dan daftar kelas terlebih dahulu.

## 5. Langkah Berikutnya (usulan)

1. Tentukan daftar kelas sampah dan dataset.
2. `git init` di `cnn_project`, buat repo GitHub (dokumentasi) dan Space (source code).
3. EDA dan training model (transfer learning).
4. Bangun demo Gradio (webcam + upload + indikator bin).
5. Deploy ke Hugging Face Spaces.
6. Susun presentasi sesuai tabel pemetaan di atas.
