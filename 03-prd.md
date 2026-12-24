# PRD: EcoSort (Klasifikasi Jenis Sampah untuk TPS3R)

Status: draf v0.2 (2026-12-18, arsitektur diubah ke inferensi di browser karena Space Docker gratis tidak tersedia). Angka target di dokumen ini adalah usulan, bukan hasil. Hasil nyata diisi setelah evaluasi.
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
| F3 | Foto diubah ke input model (224x224, normalisasi ImageNet) di browser | Wajib |
| F4 | Jalankan model ONNX di browser (`onnxruntime-web`), tampilkan label, confidence, bin | Wajib |
| F5 | Jika confidence < threshold (default 0,60), tampilkan status "Tidak yakin, cek manual" dan jangan tampilkan bin sebagai keputusan | Wajib |
| F6 | Tampilkan 3 kemungkinan teratas beserta persentase | Wajib |
| F7 | Tampilkan versi model dan daftar kelas dari `model/manifest.json` | Wajib |
| F8 | Tangani kegagalan: kamera ditolak, tidak ada kamera, model gagal dimuat (jaringan), file bukan gambar | Wajib |
| F9 | Pratinjau foto yang sedang diproses | Sebaiknya |
| F10 | Riwayat hasil selama sesi (hanya di memori browser) | Opsional, v2 |

## 8. Kebutuhan non-fungsional

| Aspek | Target (usulan) |
|---|---|
| Latensi inferensi | di bawah 2 detik per foto di ponsel menengah, tidak termasuk pemuatan model awal |
| Pemuatan awal | model terunduh sekali (di bawah 20 MB) lalu di-cache browser; tampilkan "Memuat model…" saat pertama |
| Ukuran model | di bawah 20 MB (ONNX MobileNetV2) |
| Privasi | foto tidak pernah meninggalkan perangkat (inferensi di browser), tidak ada penyimpanan |
| Keamanan | tanpa backend dan tanpa autentikasi di v1; validasi tipe file di klien |
| Aksesibilitas | kontras warna WCAG AA, status tidak hanya lewat warna (ikon dan teks), target sentuh minimal 48 px |
| Kompatibilitas | Chrome Android dan Chrome/Edge desktop terbaru; HTTPS wajib untuk kamera |
| Bahasa | Indonesia |

## 9. Model dan data

- **Kelas v1 (6):** kaca, kertas, kardus, plastik, logam, residu. Sumber dataset: TrashNet atau Garbage Classification (Kaggle); dipilih saat tahap EDA.
- **Arsitektur:** MobileNetV2 transfer learning (feature extraction, lalu fine-tuning bertahap). Dilatih dengan PyTorch, diekspor ke ONNX, dijalankan di browser.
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

HF Space gratis hanya mendukung tipe statis (Space Docker dan Gradio di CPU gratis butuh langganan PRO). Karena itu inferensi inti dijalankan **di browser**, tanpa backend. Sebuah backend opsional tersedia (lihat "Backend opsional" di bawah) tetapi belum di-deploy.

```
Browser (Space statis, HTTPS)
  kamera/upload → canvas 224x224 → normalisasi ImageNet
        ▼
  onnxruntime-web (WASM) → model.onnx → logits
        ▼
  softmax → aturan keputusan (threshold, pemetaan bin dari manifest.json)
        ▼
  hasil di layar
```

Satu Space statis memuat halaman, kode, dan model. Repo GitHub `docs/` memuat dokumentasi dan PRD. Kode EDA, training, dan ekspor model ada di `sources/training/`.

### Struktur repo Space

```
index.html       halaman
ecosort.js       preprocess, classify, decide
model/           model.onnx, manifest.json
README.md        konfigurasi Space (sdk: static)
```

### Antarmuka modul (`ecosort.js`)

- `loadModel()` memuat `manifest.json` dan `model.onnx`.
- `classify(source)` menerima gambar/canvas/video dan mengembalikan objek hasil.
- `decide(logits, manifest)` fungsi murni untuk threshold dan pemetaan bin (diuji terpisah).

Bentuk hasil:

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

### Backend opsional

`sources/backend/` berisi API FastAPI yang menjalankan model ONNX yang sama. Aplikasi web tidak membutuhkannya.

- Endpoint: `GET /api/health`, `GET /api/model-info`, `POST /api/predict` (multipart, field `image`). Bentuk hasil sama dengan hasil mode perangkat ditambah `"source": "server"`.
- Preprocessing identik dengan training (EXIF, center-crop, resize PIL, normalisasi ImageNet); diverifikasi oleh uji otomatis terhadap logit pipeline training.
- Mode server di aplikasi web dimatikan secara bawaan (`space/config.js`, `API_BASE` kosong). Jika diisi, foto dikirim ke server dan pengguna diberi tahu; bila server gagal atau lebih lambat dari 8 detik, aplikasi otomatis memakai model di perangkat.
- Pengiriman foto ke server mengubah klaim privasi: dengan mode server aktif, foto **meninggalkan perangkat** (tidak disimpan oleh kode backend ini, tetapi melewati jaringan dan server).
- Status: kode, 11 uji otomatis, dan container Docker diverifikasi secara lokal. Belum di-deploy karena Space Docker gratis tidak tersedia (butuh PRO) dan pilihan hosting menunggu keputusan pemilik.
- Belum ada: autentikasi dan pembatasan laju.

### Risiko khusus arsitektur ini

- **Kesesuaian preprocessing.** Resize canvas di browser tidak identik dengan PIL di training. Mitigasi: satu uji pencocokan antara prediksi Python dan JS pada sampel foto, dan model dilatih dengan augmentasi yang membuatnya toleran terhadap perbedaan kecil.
- **Ketergantungan CDN.** `onnxruntime-web` dimuat dari CDN. Untuk demo final, berkas runtime sebaiknya disalin ke Space.
- **Ponsel lama lambat.** Ukur latensi di ponsel nyata sebelum presentasi.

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
| Model gagal dimuat (jaringan) | Pesan singkat dan tombol "Coba lagi" |
| Memuat model (pertama kali) | Pesan "Memuat model…" dengan indikator, tombol nonaktif |

Prototipe klik tersedia sebagai artifact dan menjadi dasar frontend (lihat bagian 14).

## 12. Ruang lingkup versi

| | v1 (batas Sabtu, 2026-12-19) | v2 (sekitar 2–3 hari setelahnya) |
|---|---|---|
| Kelas | 6 | tambah organik, mungkin B3 |
| Data | dataset publik | tambah foto sendiri untuk menutup domain gap |
| Frontend | satu layar | riwayat sesi, polesan UI |
| Model | MobileNetV2 | evaluasi ulang, opsional perbandingan arsitektur |
| Deploy | Space statis | ganti `model.onnx` dan `manifest.json` saja |

## 13. Kriteria sukses v1

- Link Space terbuka dan memberi prediksi dari ponsel dan laptop tanpa langkah tambahan.
- Macro-F1 test dilaporkan jujur beserta confusion matrix; target usulan di atas 0,85.
- Uji dengan foto sendiri dilaporkan, termasuk hasil buruknya.
- Fallback "tidak yakin" terbukti bekerja pada foto yang bukan sampah atau buram.
- 8 poin presentasi terisi angka nyata, tanpa placeholder tersisa.

## 14. Rencana kerja ringkas

Estimasi sekitar 8,5–11 jam dengan frontend sendiri (tanpa backend), sehingga batas 10 jam masih ketat.

1. Kunci kelas dan dataset (0,5 jam)
2. Setup repo GitHub dan Space (0,5)
3. EDA dan preprocessing (1)
4. Training dan ekspor ONNX (1,5–2), termasuk uji pencocokan Python vs JS
5. Evaluasi (0,5–1)
6. Modul inferensi browser `ecosort.js` (0,5; kerangka sudah ada)
7. Frontend dari prototipe (2–3)
8. Deploy Space statis dan uji dari ponsel (0,5–1)
9. Dokumentasi, folder Drive, isi deck (1,5)

**Urutan kerja:** model, modul inferensi, lalu frontend. Jika frontend belum selesai di jam ke-9, pakai halaman minimal (upload dan hasil teks) sebagai jaring pengaman.

## 15. Risiko

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Domain gap (foto dataset vs kamera nyata) | Demo live jelek walau akurasi test tinggi | Augmentasi kuat, uji foto sendiri, tulis jujur di slide tantangan |
| Preprocessing JS tidak cocok dengan Python | Prediksi demo berbeda dari metrik | Uji pencocokan pada sampel foto; augmentasi saat training |
| Kamera diblokir (iframe, izin, HTTP) | Fitur utama tidak jalan | Buka lewat URL `*.hf.space`, sediakan upload file |
| Model 14 MB lambat diunduh pertama kali | Layar kosong sebentar | Pesan "Memuat model…" dan cache browser; buka Space sebelum presentasi |
| Waktu 10 jam terlewati | v1 tidak lengkap | Urutan model → API → frontend; potong riwayat dan polesan |
| Pemetaan bin tidak sesuai praktik TPS3R | Rekomendasi bin keliru | Konfirmasi ke pihak TPS3R; pemetaan ada di manifest sehingga mudah diubah |

## 16. Asumsi dan pertanyaan terbuka

1. Ketentuan "Soft Deadline" belum jelas (setoran tengah atau tanggal target akhir). Tanyakan ke penyelenggara.
2. Pemetaan bin di bagian 9 adalah draf, belum divalidasi dengan TPS3R.
3. Dataset final belum dipilih (TrashNet vs Garbage Classification).
4. Batas Sabtu diasumsikan 2026-12-19.
5. Angka target (macro-F1, latensi, ukuran) adalah usulan dan boleh diubah.
