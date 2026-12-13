# Memory Project: EcoSort

Ringkasan keputusan dan status yang perlu diingat antar sesi. Detail perencanaan ada di `01-diskusi-perencanaan-project.md`. Terakhir diperbarui: 2026-12-13.

---

## 1. Ringkasan project

EcoSort adalah Final Project Portfolio AI Bootcamp (REA AI Engineering Batch 14): klasifikasi jenis sampah dari kamera dengan CNN (transfer learning, MobileNetV2 sebagai pilihan utama). Project ini software-only, jadi mesin pemilah disimulasikan lewat keluaran sistem.

```
Kamera/Upload → Preprocessing → CNN → Kategori + confidence → Keputusan bin
```

Jika confidence di bawah ambang (sekitar 60%), tampilkan "Tidak yakin, perlu pengecekan manual".

## 2. Keputusan yang sudah diambil

| Topik | Keputusan |
|---|---|
| Judul | EcoSort: Klasifikasi Jenis Sampah Real-Time dengan CNN |
| Platform | GitHub untuk dokumentasi, Hugging Face Space untuk kode, model, dan demo |
| HF Spaces vs Buckets | Spaces (Buckets tidak menjalankan aplikasi dan tanpa versioning git) |
| Struktur repo | Satu Space = satu repo git, jadi dokumentasi dipisah ke GitHub |
| Model | MobileNetV2, dua tahap training (backbone dibekukan, lalu fine-tuning bertahap) |
| Pemetaan bin | Ada di aplikasi, bukan di model, supaya bisa diubah tanpa training ulang |

## 3. Rubrik penilaian (`assessment_rubric.pdf`)

Skor 1 sampai 5 per kriteria, total 100 poin.

| Kriteria | Bobot | Yang dicari di level tinggi |
|---|---|---|
| Problem Definition | 25 | Masalah dengan konteks dan dampak pada pengguna atau industri tertentu |
| Technical Skills & Functionality | 30 | Teknologi tepat, efisien, fungsi lengkap dan inovatif |
| Problem-Solving & Approach | 25 | Pendekatan teknis kreatif dan terdefinisi baik |
| Impact & Future Potential | 20 | Dampak positif jelas, potensi penerapan nyata |

Dampak ke deck: slide Tujuan perlu menyebut pengguna sasaran spesifik, perlu slide Dampak terpisah, dan demo yang berjalan penting karena bobotnya terbesar.

Rubrik dan notebook brief tidak menyebut Soft Deadline.

## 4. Deck presentasi

- Link: https://claude.ai/artifact/SfogAyRNjEt57CLZaaGmJT
- 15 slide, Bahasa Indonesia, catatan pembicara ada di tiap slide.
- Urutan: cover, tujuan, alur, dataset, preproc, model, bin, metodologi, metrik, perkelas, tantangan, pelajaran, dampak, saran, demo.
- Semua angka (metrik, jumlah gambar, hasil per kelas), nama, URL Space, QR, dan temuan uji webcam masih placeholder `[__]`.
- Pemetaan bin, split 70/15/15, dan ambang 60% masih draf. Insight dataset masih hipotesis.
- Belum dicek visual di viewer.

Revisi sesuai rubrik sudah dilakukan (Tujuan ditulis ulang, Dampak ditambah, Metrik digabung dengan tabel per kelas). Versi ringkas hanya jika Soft Deadline ternyata menuntutnya.

## 5. Pertanyaan terbuka

1. **Daftar kelas dan dataset.** Rekomendasi: 6 kelas dataset (kaca, kertas, kardus, plastik, logam, residu), ditambah organik jika ada dataset tambahan (7 kelas). B3 masuk future work. Belum diputuskan.
2. **Pengguna sasaran** (misalnya TPS3R, sekolah, kantor). Dibutuhkan untuk slide Tujuan dan Dampak.
3. **Ketentuan Soft Deadline.** Tidak ada di notebook maupun rubrik. Soft deadline berarti tenggat target yang lentur. Belum jelas apakah ini setoran tengah dengan syarat sendiri atau hanya tanggal target pengumpulan akhir; tanyakan ke penyelenggara sebelum memangkas deck.
4. **Koreksi dokumen 01.** Kalimat "Recall kelas B3 paling penting" di tabel 3.3 perlu diganti jika B3 tidak masuk dataset, menjadi recall kelas yang paling berisiko salah pilah.

## 6. Langkah berikutnya

1. Putuskan daftar kelas dan dataset.
2. `git init`, buat repo GitHub (dokumentasi) dan Space (kode).
3. EDA dan training (transfer learning, lalu fine-tuning).
4. Bangun demo Gradio (webcam, upload, indikator bin).
5. Deploy ke Hugging Face Spaces.
6. Isi placeholder di deck dengan hasil nyata, lalu revisi slide Tujuan dan Dampak.
