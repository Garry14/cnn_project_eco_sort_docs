# Panduan uji ponsel dan foto sendiri

Tujuan: mengukur seberapa jauh akurasi turun dari foto TrashNet (92,9%) ke sampah nyata yang difoto dengan ponsel (domain gap), dan memastikan aplikasi nyaman dipakai di ponsel.

Ada dua bagian yang bisa dikerjakan terpisah: **A. uji pemakaian di ponsel** (kualitatif) dan **B. uji akurasi dengan foto sendiri** (angka).

## A. Uji pemakaian di ponsel

Space masih private, jadi ponsel harus masuk akun Hugging Face yang sama.

1. Di ponsel, buka https://huggingface.co/spaces/grx114/ecosort dan login.
2. Tunggu sampai tulisan "Model v1.1 · 6 kelas" muncul (unduhan model 8,9 MB).
3. Coba dua jalur:
   - **Kamera langsung** (tombol biru di layar awal, lalu "Ambil Foto"). Izinkan kamera. Kalau halaman Space menampilkan aplikasi di dalam bingkai dan kamera diblokir, catat itu. Jalur berikutnya tetap bisa dipakai.
   - **Unggah dari file**. Di ponsel, tombol ini biasanya menawarkan kamera dan galeri.
4. Catat untuk tiap jalur: berhasil atau tidak, berapa detik hasil muncul, apakah teks terbaca di bawah sinar matahari, apakah tombol mudah ditekan satu tangan, apakah foto yang diambil miring ikut terbaca benar.

Kalau Space sudah publik, buka langsung https://grx114-ecosort.static.hf.space tanpa login.

Catatan: memegang ponsel secara tegak, miring, dan foto dari galeri adalah tiga kasus yang berbeda untuk EXIF. Cobalah ketiganya sekali.

## B. Uji akurasi dengan foto sendiri

### 1. Kumpulkan foto

- Target 60 foto, minimal 30. Usahakan seimbang, sekitar 10 per kelas (residu boleh lebih sedikit).
- Satu barang, satu foto, satu latar. Latar apa adanya (meja, lantai, tong), jangan latar polos seperti TrashNet. Itu justru yang ingin diuji.
- Variasikan: cahaya terang dan redup, jarak dekat dan agak jauh, barang kotor atau penyok, barang yang sama dari sudut berbeda.
- Jangan pilih hanya barang yang mudah. Sertakan barang ambigu (kertas berlapis plastik, kaleng penyok, plastik bening).
- Tentukan label asli **sebelum** melihat prediksi model.

### 2. Susun folder

Satu subfolder per kelas, dengan nama persis seperti ini:

```
foto/
  kaca/  kertas/  kardus/  plastik/  logam/  residu/
```

Foto langsung dari ponsel boleh (JPG/PNG/WebP). Orientasi EXIF dibaca otomatis.

### 3. Jalankan

Dari folder proyek (yang berisi `sources/` dan `space/`), setelah `hf download grx114/ecosort --repo-type space --local-dir space` bila folder `space/model` belum ada:

```
.venv-train\Scripts\python.exe sources\training\04_eval_own_photos.py --photos foto --model space\model --out hasil_foto
```

Tanpa `.venv-train`, cukup `pip install onnxruntime pillow numpy`.

Hasilnya di folder `hasil_foto/`:

- `ringkasan.md`: akurasi, cakupan di ambang 0,55, akurasi pada foto yang diterima, per kelas, confusion matrix, daftar foto yang salah.
- `predictions.csv`: prediksi tiap foto beserta confidence dan kandidat kedua.

Skrip memakai preprocessing yang sama dengan training dan aplikasi, jadi hasilnya mewakili apa yang akan dilihat aplikasi. Untuk uji langsung di aplikasi, unggah beberapa foto yang salah dan bandingkan hasilnya.

### 4. Cara membaca hasil

| Angka | Pembanding (TrashNet) | Artinya |
|---|---|---|
| Akurasi top-1 | 92,9% | Selisih besar berarti domain gap. |
| Akurasi pada foto yang diterima | 96,8% | Seharusnya tetap tinggi kalau ambang 0,55 masih cocok. |
| Cakupan diterima | 90,7% | Kalau turun jauh, aplikasi akan sering bilang "Tidak yakin". |

Dengan 30 sampai 60 foto, selisih beberapa persen masih bisa kebetulan. Laporkan angkanya dengan jumlah fotonya, dan jangan menyimpulkan lebih dari itu.

### 5. Laporkan

Salin temuan ke:

- deck presentasi, slide "pelajaran" dan "dampak" (placeholder temuan ponsel),
- deck panduan juri, slide "skenario" (`[catat temuan Anda di sini]`),
- `05-hasil-evaluasi-v1.md`, bagian baru "Uji foto sendiri".

Kalau hasilnya jauh lebih rendah, itu temuan yang sah. Tulis apa adanya beserta dugaan penyebab (latar, cahaya, kelas yang tertukar). Foto-foto itu bisa dipakai untuk melatih ulang di v2, tetapi jangan dipakai sekaligus untuk evaluasi.
