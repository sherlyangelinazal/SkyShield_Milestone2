# Sky Shield - Milestone 2

Klasifikasi tingkat ancaman objek udara dari fitur sinyal micro-Doppler (data sintetis).

Anggota: Aleshi Agung Wicaksono (231112598), Sherly Angelina Zalukhu (231112721), Richardo Lieberio (231112175).

## Isi
| Berkas | Keterangan |
|---|---|
| Laporan_Sky-Shield_Milestone2.pdf | Laporan |
| SkyShield_Milestone2_BabJ.ipynb | Kode seluruh eksperimen (bagian J.0 sampai J.9) |
| hasil_J/J8_perbandingan_cv.csv | Tabel perbandingan hasil validasi |
| hasil_J/J8_hasil_uji.csv | Hasil pada data uji |
| hasil_J/J7_tuning.csv | Parameter terpilih |
| hasil_J/J9_skor_per_pembagian.csv | Skor tiap model pada 15 pembagian |
| hasil_J/*.png | Visualisasi |
| hasil_J/hasil_J.json | Rekaman angka eksperimen |

## Dataset
https://www.kaggle.com/datasets/mithula05/micro-doppler-aerial-classification-dataset (file astra_dataset.csv)

## Cara menjalankan
1. `pip install -r requirements.txt`
2. Letakkan `astra_dataset.csv` di folder ini, atau biarkan kagglehub mengunduhnya.
3. Buka notebook, lalu jalankan semua sel dari atas ke bawah.

## Konfigurasi eksperimen
- Pembagian 80:20 berstrata, random_state = 42
- StratifiedKFold 5-fold (seleksi dan tuning); RepeatedStratifiedKFold 5 x 3 (perbandingan)
- Metrik utama: macro F1
- Ruang pencarian hyperparameter: kamus `RUANG` di notebook (J.7)

## Hasil utama (data uji, macro F1)
| Model | Macro F1 |
|---|---|
| KNN k=9, 18 fitur (UTS) | 0,7220 |
| KNN, 2 fitur terpilih | 0,7779 |
| Random Forest, 18 fitur | 0,7957 |
| SVM (RBF), 2 fitur terpilih | 0,7955 |
