# PRD: EcoSort (Klasifikasi Jenis Sampah untuk TPS3R)

Status: draf v0.1 (2026-12-18). Angka target di dokumen ini adalah usulan, bukan hasil. Hasil nyata diisi setelah evaluasi.
Dokumen terkait: `01-diskusi-perencanaan-project.md` (diskusi awal), `assessment_rubric.pdf` (rubrik).

---

## 1. Ringkasan

EcoSort adalah aplikasi web yang mengenali jenis sampah dari foto kamera dan menunjukkan **bin tujuan** beserta tingkat keyakinannya. Pengguna utamanya petugas pemilahan di TPS3R. Mesin pemilah fisik tidak dibuat; perannya disimulasikan oleh keluaran layar (label, confidence, indikator bin).

Proyek ini adalah Final Project Portfolio AI Bootcamp (REA AI Engineering Batch 14).

## 2. Latar belakang dan masalah

TPS3R (Tempat Pengolahan Sampah Reduce-Reuse-Recycle) memilah sampah menjadi fraksi yang bisa dijual atau didaur ulang. Pemilahan dilakukan manual dan bergantung pada pengalaman petugas. Petugas baru sering salah menggolongkan (misalnya kardus vs kertas, plastik vs kaca), dan fraksi yang tercampur menurunkan nilai jual.

Asumsi yang perlu diverifikasi dengan pengguna nyata: kesalahan pemilahan oleh petugas baru adalah masalah yang cukup sering untuk layak dibantu alat.

## 3. Tujuan dan non-tujuan

### Tujuan v1
1. Mengklasifikasikan satu objek sampah per foto ke 6 kelas dengan akurasi yang dapat dipertanggungjawabkan.
2. Menampilkan bin tujuan dan confidence dalam bentuk yang terbaca sekilas di layar ponsel.
3. Menolak menebak saat tidak yakin ("Tidak yakin, cek manual").
4. Tersedia sebagai demo publik dengan satu link yang berfungsi (syarat rubrik).

### Non-tujuan v1
- Deteksi banyak objek sekaligus (YOLO).
- Integrasi hardware (servo, konveyor).
- Kelas organik dan B3 (masuk v2).
- Akun pengguna, riwayat tersimpan di server, dasbor statistik.
- Aplikasi native (hanya web, mobile-first).

## 4. Pengguna

**Persona utama: petugas pilah TPS3R.** Berdiri, tangan sering kotor atau memegang sampah, memakai ponsel Android di tangan satu. Bacaan teknis minim. Butuh jawaban cepat dan jelas.

**Persona sekunder: juri bootcamp.** Membuka link demo di laptop, menguji dengan upload foto atau webcam, menilai kelengkapan 8 poin presentasi.

Implikasi desain: tombol besar, hasil dibaca dari jarak lengan, warna bin kontras tinggi dan tidak bergantung pada teks saja, bahasa Indonesia sederhana, ponsel sebagai target utama, laptop sebagai cadangan.

## 5. Cerita pengguna (v1)

| ID | Sebagai | Saya ingin | Agar |
|---|---|---|---|
| U1 | petugas | memotret sampah dengan kamera belakang ponsel | tidak perlu memindahkan file |
| U2 | petugas | melihat nama jenis dan bin tujuan dengan besar | langsung tahu ke mana memasukkannya |
| U3 | petugas | diberi tahu jika sistem tidak yakin | tidak salah pilah karena percaya buta |
| U4 | petugas | mengulang dengan satu ketukan | cepat lanjut ke sampah berikutnya |
| U5 | juri | mengunggah foto dari file | menguji tanpa kamera |
| U6 | juri | melihat 3 kemungkinan teratas dan versi model | menilai perilaku model |

## 6. Alur utama

```
Buka link → izinkan kamera → arahkan ke sampah → tekan "Ambil Foto"
 → (memuat) → hasil: [Yakin] jenis + bin + confidence
              atau  [Tidak yakin] "Cek manual" + 3 kemungkinan teratas
 → tekan "Foto Lagi"
```

## 7. Kebutuhan fungsional

| ID | Kebutuhan | Prioritas |
|---|---|---|
| F1 | Ambil foto dari kamera (default kamera belakang, `facingMode: environment`) | Wajib |
| F2 | Unggah foto dari file sebagai alternatif | Wajib |
| F3 | Foto dikecilkan di sisi klien (sisi terpanjang sekitar 640 px, JPEG) sebelum dikirim | Wajib |
| F4 | Kirim ke `POST /api/predict`, tampilkan label, confidence, bin | Wajib |
| F5 | Jika confidence < threshold (default 0,60), tampilkan status "Tidak yakin, cek manual" dan jangan tampilkan bin sebagai keputusan | Wajib |
| F6 | Tampilkan 3 kemungkinan teratas beserta persentase | Wajib |
| F7 | Tampilkan versi model dan daftar kelas dari `/api/model-info` | Wajib |
| F8 | Tangani kegagalan: kamera ditolak, tidak ada kamera, jaringan gagal, file bukan gambar, ukuran terlalu besar | Wajib |
| F9 | Pratinjau foto yang sedang diproses | Sebaiknya |
| F10 | Riwayat hasil selama sesi (hanya di memori browser) | Opsional, v2 |

## 8. Kebutuhan non-fungsional

| Aspek | Target (usulan) |
|---|---|
| Latensi inferensi | p95 di bawah 2 detik di Space CPU, tidak termasuk cold start |
| Cold start | di bawah 60 detik; tampilkan pesan "server sedang bangun" jika perlu |
| Ukuran model | di bawah 20 MB (ONNX MobileNetV2) |
| Privasi | foto tidak disimpan; diproses di memori lalu dibuang |
| Keamanan | batasi ukuran unggahan (misalnya 5 MB), validasi tipe konten, tanpa autentikasi di v1 |
| Aksesibilitas | kontras warna WCAG AA, status tidak hanya lewat warna (ikon dan teks), target sentuh minimal 48 px |
| Kompatibilitas | Chrome Android dan Chrome/Edge desktop terbaru; HTTPS wajib untuk kamera |
| Bahasa | Indonesia |

## 9. Model dan data

- **Kelas v1 (6):** kaca, kertas, kardus, plastik, logam, residu. Sumber dataset: TrashNet atau Garbage Classification (Kaggle); dipilih saat tahap EDA.
- **Arsitektur:** MobileNetV2 transfer learning (feature extraction, lalu fine-tuning bertahap). Dilatih dengan PyTorch, diekspor ke ONNX.
- **Split:** 70/15/15 (draf). Augmentasi: flip, rotasi, brightness/kontras, crop acak.
- **Metrik:** accuracy, precision/recall/F1 per kelas, macro-F1, confusion matrix. Target usulan: macro-F1 test di atas 0,85. Kelas yang paling berisiko salah pilah dilaporkan terpisah.
- **Domain gap:** dataset publik berlatar bersih, kamera nyata tidak. Uji tambahan dengan foto sendiri (minimal 10 foto per kelas) dilaporkan terpisah dari metrik test resmi.

### Pemetaan kelas ke bin (draf, untuk TPS3R)

| Kelas | Bin |
|---|---|
| kaca | Kaca |
| kertas | Kertas |
| kardus | Kardus |
| plastik | Plastik |
| logam | Logam |
| residu | Residu |

Pemetaan ada di `manifest.json`, bukan di model, sehingga bisa diubah tanpa melatih ulang. Perlu dikonfirmasi dengan praktik TPS3R yang sebenarnya.

## 10. Arsitektur

```
Browser (frontend statis)
  kamera/upload → kecilkan → POST /api/predict
        ▼
FastAPI di HF Space (Docker)
  preprocess → onnxruntime (CPU) → softmax
  → aturan keputusan (threshold, pemetaan bin dari manifest)
        ▼
JSON hasil
```

Satu HF Space bertipe Docker memuat API dan frontend. Repo GitHub memuat dokumentasi, PRD, dan notebook training.

### Struktur repo Space

```
app/            FastAPI (main.py, inference.py, schemas.py)
frontend/       index.html, app.js, styles.css
model/          model.onnx, manifest.json
Dockerfile
requirements.txt   (versi dipin)
README.md
```

### Kontrak API

`POST /api/predict` (multipart, field `image`)

```json
{
  "label": "plastik",
  "confidence": 0.91,
  "uncertain": false,
  "bin": { "id": "plastik", "name": "Plastik", "color": "#F2A900" },
  "top3": [
    { "label": "plastik", "confidence": 0.91 },
    { "label": "kaca", "confidence": 0.05 },
    { "label": "residu", "confidence": 0.02 }
  ],
  "model_version": "v1.0",
  "latency_ms": 180
}
```

Jika `uncertain` bernilai `true`, `bin` bernilai `null` dan frontend menampilkan status "Cek manual".

`GET /api/model-info` mengembalikan `model_version`, `classes[]`, `threshold`, dan pemetaan bin.
`GET /api/health` untuk cek hidup.

Kode galat: 400 (bukan gambar), 413 (terlalu besar), 500 (galat model). Pesan galat berbahasa Indonesia.

### manifest.json

```json
{
  "model_version": "v1.0",
  "threshold": 0.6,
  "input_size": 224,
  "classes": ["kaca", "kertas", "kardus", "plastik", "logam", "residu"],
  "bins": { "kaca": { "name": "Kaca", "color": "#..." } }
}
```

## 11. Spesifikasi layar

Satu halaman, satu kolom, mobile-first.

**Komponen:** header (nama dan versi model), area kamera/pratinjau, tombol utama "Ambil Foto" (besar, di bawah, terjangkau ibu jari), tautan "Unggah dari file", kartu hasil.

**Keadaan layar:**

| Keadaan | Tampilan |
|---|---|
| Awal | Penjelasan satu kalimat, tombol "Mulai Kamera" |
| Kamera aktif | Pratinjau penuh, tombol "Ambil Foto" |
| Memuat | Foto beku dengan penanda proses, tombol nonaktif |
| Hasil yakin | Warna bin memenuhi kartu, nama bin sangat besar, nama jenis, confidence, tombol "Foto Lagi", top 3 dilipat |
| Hasil tidak yakin | Kartu abu dengan ikon peringatan, "Tidak yakin, cek manual", top 3 terbuka, tombol "Foto Lagi" |
| Kamera ditolak/tidak ada | Penjelasan cara mengizinkan, tombol "Unggah dari file" menonjol |
| Galat jaringan/server | Pesan singkat dan tombol "Coba lagi" |
| Server sedang bangun | Pesan "Server sedang disiapkan, mohon tunggu" dengan penghitung |

Prototipe klik tersedia sebagai artifact dan menjadi dasar frontend (lihat bagian 14).

## 12. Ruang lingkup versi

| | v1 (batas Sabtu, 2026-12-19) | v2 (sekitar 2–3 hari setelahnya) |
|---|---|---|
| Kelas | 6 | tambah organik, mungkin B3 |
| Data | dataset publik | tambah foto sendiri untuk menutup domain gap |
| Frontend | satu layar | riwayat sesi, polesan UI |
| Model | MobileNetV2 | evaluasi ulang, opsional perbandingan arsitektur |
| Deploy | Space Docker | ganti `model.onnx` dan `manifest.json` saja |

## 13. Kriteria sukses v1

- Link Space terbuka dan memberi prediksi dari ponsel dan laptop tanpa langkah tambahan.
- Macro-F1 test dilaporkan jujur beserta confusion matrix; target usulan di atas 0,85.
- Uji dengan foto sendiri dilaporkan, termasuk hasil buruknya.
- Fallback "tidak yakin" terbukti bekerja pada foto yang bukan sampah atau buram.
- 8 poin presentasi terisi angka nyata, tanpa placeholder tersisa.

## 14. Rencana kerja ringkas

Estimasi sebelumnya 9–12 jam dengan frontend sendiri, sehingga batas 10 jam ketat.

1. Kunci kelas dan dataset (0,5 jam)
2. Setup repo GitHub dan Space (0,5)
3. EDA dan preprocessing (1)
4. Training dan ekspor ONNX (1,5–2)
5. Evaluasi (0,5–1)
6. API FastAPI (1)
7. Frontend dari prototipe (2–3)
8. Deploy Docker Space dan uji dari ponsel (1)
9. Dokumentasi, folder Drive, isi deck (1,5)

**Urutan kerja:** model, API, lalu frontend. Jika training belum selesai di jam ke-7, kembali ke demo Gradio sebagai jaring pengaman.

## 15. Risiko

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Domain gap (foto dataset vs kamera nyata) | Demo live jelek walau akurasi test tinggi | Augmentasi kuat, uji foto sendiri, tulis jujur di slide tantangan |
| Deploy Docker Space bermasalah | Tidak ada link demo | Pin versi, ONNX Runtime CPU, siapkan fallback Gradio |
| Kamera diblokir (iframe, izin, HTTP) | Fitur utama tidak jalan | Buka lewat URL `*.hf.space`, sediakan upload file |
| Cold start Space | Juri melihat layar kosong | Pesan status dan penghitung; buka Space sebelum presentasi |
| Waktu 10 jam terlewati | v1 tidak lengkap | Urutan model → API → frontend; potong riwayat dan polesan |
| Pemetaan bin tidak sesuai praktik TPS3R | Rekomendasi bin keliru | Konfirmasi ke pihak TPS3R; pemetaan ada di manifest sehingga mudah diubah |

## 16. Asumsi dan pertanyaan terbuka

1. Ketentuan "Soft Deadline" belum jelas (setoran tengah atau tanggal target akhir). Tanyakan ke penyelenggara.
2. Pemetaan bin di bagian 9 adalah draf, belum divalidasi dengan TPS3R.
3. Dataset final belum dipilih (TrashNet vs Garbage Classification).
4. Batas Sabtu diasumsikan 2026-12-19.
5. Angka target (macro-F1, latensi, ukuran) adalah usulan dan boleh diubah.
