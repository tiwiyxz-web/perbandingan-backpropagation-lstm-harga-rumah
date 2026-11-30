# Komparasi Backpropagation dan LSTM untuk Prediksi Harga Rumah di Kota Bandung

Repository ini berisi notebook eksperimen dan naskah artikel untuk penelitian komparasi model Backpropagation (MLP) dan Long Short-Term Memory (LSTM) dalam memprediksi harga rumah berdasarkan data numerik properti di Kota Bandung.

## Sumber dataset

Dataset: [Harga Rumah Seluruh Kecamatan di Kota Bandung](https://www.kaggle.com/datasets/khaleeel347/harga-rumah-seluruh-kecamatan-di-kota-bandung)

Unduh dataset dari Kaggle dan letakkan file bernama `DATASET_JST.csv` pada folder `data/raw/`. File dataset belum disertakan dalam repository ini sampai ketentuan lisensi dan redistribusi Kaggle dipastikan.

## Variabel penelitian

- Fitur masukan: `luas_bangunan`, `luas_tanah`, dan `kamar_tidur`.
- Target: `harga` (diolah menjadi harga dalam juta rupiah pada notebook).

## Struktur repository

```text
├── artikel/          # Naskah artikel Word dan PDF
├── bukti_pengujian/  # Bukti Turnitin dan deteksi AI yang sah
├── data/raw/         # Dataset yang diunduh dari Kaggle
├── hasil/            # Hasil eksperimen, prediksi, dan grafik
├── notebook/         # Notebook analisis dan eksperimen
├── template_jurnal/  # Template resmi BETRIK (setelah diperoleh)
├── README.md
├── requirements.txt
└── .gitignore
```

## Lingkungan dan instalasi

Disarankan menggunakan Python 3.11.

```bash
python -m venv .venv
```

Aktifkan lingkungan virtual, lalu jalankan:

```bash
pip install -r requirements.txt
jupyter notebook
```

Buka `notebook/Analisis_BP_vs_LSTM_Harga_Rumah.ipynb`, lalu jalankan sel dari atas ke bawah. Notebook akan mencari dataset pada `data/raw/DATASET_JST.csv`.

## Keluaran eksperimen

Notebook menyimpan keluaran ke folder `hasil/`:

- `hasil_penelitian.csv`
- `prediksi_uji.csv`
- `grafik_perbandingan.png`

## Catatan metodologi

LSTM pada eksperimen ini menerima fitur numerik sebagai urutan yang dibentuk dari data tabular. Data harga rumah bersifat potong lintang, bukan rangkaian waktu historis. Karena itu, interpretasi hasil LSTM perlu mempertimbangkan keterbatasan tersebut dan tidak boleh disimpulkan sebagai bukti keunggulan umum LSTM untuk prediksi harga rumah.

## Status kelengkapan

Beberapa berkas masih perlu dilengkapi sebelum repository dinyatakan final: PDF artikel, dua berkas template asli BETRIK, hasil Turnitin, dan hasil deteksi AI. Bukti pemeriksaan harus berasal dari layanan yang benar-benar digunakan; repository ini tidak menyediakan atau merekayasa hasil pemeriksaan.
