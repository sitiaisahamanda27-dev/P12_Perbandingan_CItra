# Praktikum 12: Jaringan Saraf Konvolusi (CNN) dan Transfer Learning

| Keterangan | Isi |
|---|---|
| Mata kuliah | Computer Vision |
| Studi kasus | SIMUTEH |
| Nama | Siti Aisah Riski Amanda |
| NIM | 2330521007 |
| SEED | 1007 (4 digit terakhir NIM) |

## Deskripsi

Praktikum ini mengklasifikasikan citra daun menjadi **sehat** atau **sakit** dengan CNN yang dilatih dari awal, CNN dengan augmentasi data, dan transfer learning MobileNetV2. Hasilnya dibandingkan dengan SVM dari Praktikum 11.


## Berkas

- `Kode_P12_2330521007.ipynb`: notebook utama
- `Kode_P12_2330521007.zip`: arsip folder kerja, dibuat oleh sel terakhir
- `README_P12.md`: dokumen ini

## Kebutuhan

- Google Colab (disarankan dengan GPU T4) atau Jupyter
- `tensorflow`, `opencv-python`, `numpy`, `pandas`, `matplotlib`, `scikit-image`, `scikit-learn`
- Dijalankan di Colab dengan TensorFlow 2.22.0 dan GPU
- Koneksi internet untuk mengunduh bobot ImageNet MobileNetV2

```bash
pip install tensorflow opencv-python numpy pandas matplotlib scikit-image scikit-learn
```

## Cara Menjalankan

1. Buka notebook di Google Colab.
2. Pilih **Runtime > Change runtime type > T4 GPU**.
3. Periksa variabel `NAMA` pada sel identitas.
4. Pilih **Runtime > Restart session and run all**.
5. Simpan notebook beserta keluarannya, lalu ambil berkas ZIP.

Hasil pelatihan dapat sedikit berbeda antara GPU dan CPU walaupun SEED sama.

## Data

Data bersifat **sintetis** dan sama dengan Praktikum 11:

- 120 tanaman (60 sehat, 60 sakit), masing-masing 3 foto, total 360 citra.
- Pembagian per tanaman: 216 latih, 72 validasi, 72 uji.
- Citra diubah ke ukuran 96×96 untuk CNN.

## Daftar Tugas

| Tugas | Topik |
|---|---|
| 1 | Hitung manual konvolusi, parameter, pooling, dan bentuk keluaran |
| 2 | Dataset dan baseline SVM |
| 3 | CNN sederhana dari awal (36.066 parameter) |
| 4 | Augmentasi data: flip, rotasi, zoom |
| 5 | Transfer learning MobileNetV2: kepala baru, lalu fine-tuning |
| 6 | Evaluasi akhir dan perbandingan dengan SVM |
| 7 | Peta oklusi dan keputusan pendekatan akhir |

## Hasil

| Model | Akurasi validasi | Akurasi uji | Recall sakit | Presisi sakit | F1 sakit |
|---|---|---|---|---|---|
| CNN dasar | 0,847 | 0,569 | 0,500 | 0,581 | 0,537 |
| CNN augmentasi | 0,792 | 0,611 | 0,611 | 0,611 | 0,611 |
| MobileNetV2 (tahap 1) | 0,806 | 0,931 | 0,861 | 1,000 | 0,925 |
| SVM P11 (fitur rekayasa) | 0,861 | 0,944 | 0,889 | 1,000 | 0,941 |

**Keputusan:** SVM dengan fitur rekayasa. Akurasi ujinya tertinggi, lebih ringan, dan lebih mudah dijelaskan. Selisihnya dengan MobileNetV2 hanya satu citra dari 72, sehingga belum bermakna.

**Catatan pemilihan model:** berdasarkan akurasi validasi, CNN terbaik adalah CNN dasar, tetapi akurasi ujinya hanya 0,569. MobileNetV2 disebut CNN terbaik berdasarkan akurasi uji, sehingga angka 0,931 cenderung optimistis.

## Keluaran (`kerja_p12/`)

| Berkas | Isi |
|---|---|
| `riwayat_*.json` | Riwayat pelatihan tiap model |
| `kurva_cnn_dasar.png`, `kurva_augmentasi.png`, `kurva_transfer.png` | Kurva pelatihan |
| `contoh_augmentasi.png` | Contoh hasil augmentasi |
| `perbandingan_model.csv` | Perbandingan model pada data uji |
| `ringkasan_pelatihan.csv` | Ringkasan pelatihan dan diagnosis |
| `peta_oklusi.png` | Wilayah citra yang memengaruhi keputusan (bila ada kasus yang sesuai) |
| `parameter_p12.json` | SEED, versi TensorFlow, dan model terpilih |

## Keterbatasan

- Data latih hanya 216 citra, jauh lebih sedikit daripada yang lazim untuk CNN.
- Data uji kecil (72 citra dari 24 tanaman), sehingga selisih satu atau dua citra tidak bermakna.
- Hasil pada data sintetis bukan akurasi lapangan.
- Peta oklusi hanya alat bantu penjelasan, bukan bukti sebab-akibat.
