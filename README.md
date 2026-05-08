# Geo-Sentiment Kedai Bakso Purwokerto — Colab Workflow

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/issecrux/Geo-Sentiment-Kedai-Bakso-Purwokerto/blob/main/notebooks/colab/00_run_all_in_colab.ipynb)

Repo ini menyediakan **satu notebook Colab run-all** yang mengeksekusi seluruh pipeline analisis geo-sentiment ulasan Google Maps untuk dua kedai bakso di Purwokerto (Bakso Pekih, Bakso & Soto Sami Asih) tanpa perlu clone repo atau setup lokal.

## Cara pakai

1. Klik badge **Open in Colab** di atas, atau buka [`notebooks/colab/00_run_all_in_colab.ipynb`](notebooks/colab/00_run_all_in_colab.ipynb) langsung di Colab.
2. *(Opsional, sangat disarankan)* `Runtime > Change runtime type > T4 GPU` agar inference IndoBERT cepat (~3 menit). Tanpa GPU, total runtime sekitar 12 menit.
3. `Runtime > Run all`.
4. Saat sel upload diminta, sertakan dua file dari folder [`data/raw/`](data/raw/) repo ini: `pekih.json` dan `sami_asih.json`. Ambil dengan tombol **Download raw** di GitHub atau dari **Code > Download ZIP**.

Hasil akhir terbungkus jadi `bakso_results.zip` dan otomatis ter-trigger untuk diunduh di sel terakhir.

## Pipeline yang dijalankan

| Tahap | Output |
|---|---|
| Loading 2 file JSON Apify | DataFrame gabungan 8.008 ulasan |
| Preprocessing 6-tahap (cleaning, case folding, normalisasi slang Indonesia + Banyumasan/Ngapak, tokenisasi, stopword removal, stemming opsional) | `data/interim/reviews_preprocessed.csv` |
| EDA: rating, sentimen proxy, tren temporal, panjang teks, top words, wordcloud, radar aspek, local guide | 8 PNG di `output/eda/` |
| Klasifikasi sentimen IndoBERT (`mdhugol/indonesia-bert-sentiment-classification`, 3 kelas) | `data/processed/reviews_full.csv` + agreement vs proxy |
| ABSA: 3 aspek dari Google `reviewDetailedRating` (Makanan/Layanan/Suasana) + 2 aspek leksikon (Harga/Porsi) | tabel ringkasan + CSV |
| Uji statistik chi-square + Mann-Whitney rating + per-aspek | `output/reports/statistical_tests.json` |
| Geo-visualisasi Folium: peta marker per kedai dengan popup + peta timeline tahunan | 2 file HTML di `output/maps/` |

## Dataset

`data/raw/pekih.json` (3,7 MB · 3.008 ulasan) dan `data/raw/sami_asih.json` (6,2 MB · 5.000 ulasan) adalah hasil scraping Apify Actor `compass/google-maps-reviews-scraper` (Mei 2026). Data ulasan Google Maps bersifat **publik**; field PII (nama reviewer, foto, ID) tidak dipakai dalam analisis.

## Catatan

Project lengkap (notebook `01–07` per-tahap, modul `src/`, hasil EDA, laporan akademik) dikelola terpisah dari repo ini. Repo ini dirancang khusus sebagai workflow praktis Colab untuk reproduksi cepat tanpa setup environment.
