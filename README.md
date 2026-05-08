# Geo-Sentiment Kedai Bakso Purwokerto

Pipeline analisis geo-sentiment ulasan Google Maps untuk dua kedai bakso populer di Purwokerto — **Bakso Pekih** dan **Bakso & Soto Sami Asih** — dirangkum dalam satu notebook Colab run-all.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/issecrux/Geo-Sentiment-Kedai-Bakso-Purwokerto/blob/main/notebooks/colab/00_run_all_in_colab.ipynb)
![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white)
![IndoBERT](https://img.shields.io/badge/model-IndoBERT-F7DF1E)
![Reviews](https://img.shields.io/badge/ulasan-8.008-1f6feb)
![Status](https://img.shields.io/badge/data-publik-2ea44f)

## Sorotan

- **8.008 ulasan** Google Maps di-scrape dari dua kedai bakso, **4.199** di antaranya berteks dan dianalisis pipeline NLP penuh.
- **IndoBERT 3-kelas** (`mdhugol/indonesia-bert-sentiment-classification`) mencapai *accuracy* **0,8497** dan *weighted-F1* **0,8481** terhadap label proxy bintang.
- **Aspek "Suasana"** terbukti berbeda signifikan antar kedai pada uji Mann-Whitney (`p = 7,1×10⁻⁵`); aspek "Makanan" dan "Layanan" tidak berbeda signifikan.
- Distribusi rating bintang juga berbeda signifikan secara statistik (`U = 1.935.779,5`, `p = 1,1×10⁻⁶`).
- Output akhir terkemas otomatis sebagai `bakso_results.zip` di sel terakhir Colab — tidak perlu setup lokal apapun.

## Buka di Colab

1. Klik badge **Open in Colab** di atas, atau buka [`notebooks/colab/00_run_all_in_colab.ipynb`](notebooks/colab/00_run_all_in_colab.ipynb).
2. *(Disarankan)* `Runtime > Change runtime type > T4 GPU` agar inference IndoBERT selesai dalam ~3 menit. Tanpa GPU, total runtime sekitar 12 menit.
3. `Runtime > Run all`.
4. Saat sel upload diminta, sertakan dua file dari folder [`data/raw/`](data/raw/): `pekih.json` dan `sami_asih.json`. Ambil dengan tombol **Download raw** di GitHub atau lewat **Code > Download ZIP**.

## Pipeline

```mermaid
flowchart LR
    A[Raw JSON Apify<br/>8.008 ulasan] --> B[Preprocessing<br/>6 tahap + slang Banyumasan]
    B --> C[EDA<br/>distribusi, temporal, n-gram, wordcloud]
    B --> D[IndoBERT 3-kelas<br/>positif / netral / negatif]
    D --> E[ABSA Hybrid<br/>Google rating + leksikon Harga/Porsi]
    D --> F[Uji Statistik<br/>chi-square · Mann-Whitney]
    E --> F
    D --> G[Geo-Viz Folium<br/>2 peta interaktif]
    C --> H[bakso_results.zip]
    F --> H
    G --> H
```

Tahapan dieksekusi berurutan dalam satu notebook (22 sel, all-inline). Tidak ada dependensi eksternal di luar yang diinstall otomatis di sel awal (hanya `Sastrawi` dan corpus NLTK; sisanya sudah preinstalled di Colab).

## Hasil utama

### Distribusi sentimen (IndoBERT)

| Kedai | n total | n berteks | Positif | Netral | Negatif |
|---|---:|---:|---:|---:|---:|
| Bakso Pekih | 3.008 | 1.629 | 1.404 (86,2%) | 65 (4,0%) | 160 (9,8%) |
| Bakso & Soto Sami Asih | 5.000 | 2.570 | 2.236 (87,0%) | 61 (2,4%) | 273 (10,6%) |
| **Gabungan** | **8.008** | **4.199** | **3.640 (86,7%)** | **126 (3,0%)** | **433 (10,3%)** |

![Distribusi sentimen IndoBERT per kedai](assets/preview/sentiment_indobert.png)

### Performansi IndoBERT vs proxy bintang (n = 4.199)

| Metric | Nilai |
|---|---:|
| Accuracy | 0,8497 |
| Macro-F1 | 0,4727 |
| Weighted-F1 | 0,8481 |
| F1 positif (support 3.726) | 0,9272 |
| F1 netral (support 261) | 0,0413 |
| F1 negatif (support 212) | 0,4496 |

Macro-F1 yang relatif rendah didorong oleh kelas netral yang sangat minoritas — pola lazim pada data ulasan Google Maps yang sangat condong ke 5 bintang.

### Uji statistik antar kedai

| Uji | Statistik | p-value | Signifikan (α=0,05) |
|---|---:|---:|:---:|
| Chi-square sentiment (model IndoBERT) | χ² = 9,38 | 0,0092 | ya |
| Chi-square sentiment (proxy bintang) | χ² = 7,67 | 0,0216 | ya |
| Mann-Whitney rating bintang | U = 1.935.779,5 | 1,1×10⁻⁶ | ya |
| Mann-Whitney aspek **Makanan** | U = 111.753,5 | 0,690 | tidak |
| Mann-Whitney aspek **Layanan** | U = 117.161,5 | 0,134 | tidak |
| Mann-Whitney aspek **Suasana** | U = 124.690,0 | 7,1×10⁻⁵ | ya |

### Perbandingan rating per aspek

![Perbandingan rating aspek per kedai](assets/preview/aspect_comparison.png)

Pada aspek "Suasana", Bakso Pekih (mean 4,24) konsisten lebih tinggi dibanding Sami Asih (mean 3,91). Aspek "Makanan" dan "Layanan" menunjukkan kualitas yang setara secara statistik.

## Dataset

`data/raw/pekih.json` (3,7 MB · 3.008 ulasan) dan `data/raw/sami_asih.json` (6,2 MB · 5.000 ulasan) merupakan hasil scraping Apify Actor `compass/google-maps-reviews-scraper` (Mei 2026). Field yang dipakai: `text`, `stars`, `publishedAtDate`, `reviewDetailedRating`, dan metadata lokasi tempat usaha. Field PII (nama reviewer, ID, URL profil, foto) tidak digunakan dalam analisis maupun publikasi. Data ulasan Google Maps bersifat publik; pengumpulan mengikuti Apify Terms of Service.

## Struktur repo

```
Geo-Sentiment-Kedai-Bakso-Purwokerto/
├── README.md
├── assets/preview/                            # contoh chart hasil
├── data/raw/
│   ├── pekih.json                             # 3.008 ulasan Bakso Pekih
│   └── sami_asih.json                         # 5.000 ulasan Bakso & Soto Sami Asih
└── notebooks/colab/
    └── 00_run_all_in_colab.ipynb              # 22 sel, all-inline, run-all
```

## Catatan

Notebook ini bersifat self-contained: seluruh modul (`data_loader`, `preprocessing`, `sentiment`, `aspect`, `stats`, `eda`, `geo_viz`) ditulis inline dalam sel-sel awal sehingga tidak ada `import` dari `src/` eksternal. Pendekatan ini sengaja dipilih supaya satu file `.ipynb` cukup untuk reproduksi end-to-end di Colab tanpa clone repo.

Project lengkap (notebook 01–07 per-tahap CRISP-DM, modul `src/` versi production, hasil EDA penuh, laporan akademik) dikelola di workspace terpisah. Repo ini khusus sebagai *practical workflow* untuk reviewer dan publik yang ingin mereproduksi hasil dengan satu klik.
