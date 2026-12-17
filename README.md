# Prediksi Keselamatan Penumpang Titanic

Mini project Praktikum 12 Pembelajaran Mesin (Model dan Framework Machine Learning
Berbasis Python), Program Studi Pendidikan Informatika, Universitas PGRI Sumatera Barat.

**Pembuat:** Joesep Adriansyah (NIM 2401100089)

## Tujuan

Membangun aplikasi web sederhana yang memprediksi peluang selamat seorang penumpang
Titanic berdasarkan data seperti kelas tiket, jenis kelamin, usia, jumlah keluarga,
harga tiket, dan pelabuhan keberangkatan. Aplikasi menampilkan peluang selamat
beserta catatan keterbatasan model.

## Model

- Praproses: imputasi nilai kosong (median untuk angka, nilai tersering untuk kategori)
  dan One-Hot Encoding, dibungkus dalam `ColumnTransformer`.
- Algoritma: Random Forest (`n_estimators=300`, `max_depth=6`).
- Seluruh langkah digabung dalam satu `Pipeline` scikit-learn dan disimpan sebagai
  `model_titanic.joblib`.
- Evaluasi: cross-validation 5-fold dengan akurasi sekitar 82%.

## Struktur Repositori

```
mini-project-ml/
├── README.md
├── requirements.txt
├── notebook/
│   └── P12_2401100089_JoesepAdriansyah.ipynb
├── app_streamlit.py
└── model_titanic.joblib
```

## Cara Instalasi

1. Pastikan Python 3.9 atau lebih baru sudah terpasang.
2. Unduh atau clone repositori ini.
3. Pasang pustaka yang dibutuhkan:

```
pip install -r requirements.txt
```

## Cara Menjalankan

Dari folder repositori, jalankan:

```
streamlit run app_streamlit.py
```

Aplikasi akan terbuka otomatis di peramban (biasanya `http://localhost:8501`).
Isi data penumpang, lalu klik **Prediksi**.

Jika ingin membuat ulang model, jalankan sel Kegiatan 6 pada notebook di folder
`notebook/`. Hasilnya adalah berkas `model_titanic.joblib`.

## Sumber Data

Dataset Titanic (`train.csv`, 891 penumpang) dari repositori
[handson-ml2](https://github.com/ageron/handson-ml2) oleh Aurélien Géron.

## Keterbatasan

- Prediksi berasal dari pola data historis dan **bukan kepastian**.
- Data latih hanya sekitar 891 penumpang, sehingga model tidak mewakili seluruh
  penumpang Titanic.
- Beberapa nilai usia kosong dan diisi dengan median, yang dapat memengaruhi hasil.
- Model hanya memakai 7 fitur dan tidak mempertimbangkan faktor lain, seperti lokasi
  kabin atau kondisi saat evakuasi.
- Aplikasi dibuat untuk tujuan pembelajaran, bukan untuk pengambilan keputusan nyata.
