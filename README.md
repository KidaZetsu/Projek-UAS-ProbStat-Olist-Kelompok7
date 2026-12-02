# Projek UAS Probabilitas dan Statistika: Skor Kepuasan Pelanggan E-Commerce Olist

Analisis komparasi, korelasi, dan regresi linear skor kepuasan pelanggan berdasarkan waktu pengiriman dan ongkos kirim.

**Kelompok 7** (3 TI A, Politeknik Caltex Riau)
- Gede Abhita (2455301073)
- Farrell Fathurrahman (2455301067)
- Alif Fatan Akhlaqi (2455301020)

Dosen: Mona Elviyenti, S.Si., M.Si.

## Ringkasan
Data: 95.824 pesanan berstatus terkirim dari *Brazilian E-Commerce Public Dataset by Olist* (Kaggle), satu baris per pesanan.
Alur: EDA dan skala data, uji prasyarat (Kolmogorov-Smirnov, Levene), komparasi dan korelasi non-parametrik (Kruskal-Wallis, Mann-Whitney U, Spearman), regresi OLS, dan uji asumsi klasik (linearitas, VIF, Breusch-Pagan dengan galat baku HC3, normalitas residual).

## Isi repositori
| Berkas atau folder | Keterangan |
|---|---|
| `Projek_UAS_ProbStat_Olist_Kelompok7.ipynb` | Notebook Google Colab (Tahap 1 sampai 5) |
| `data/3TIA_07_ECommerceOlist.xlsx` | Data pesanan hasil pembersihan, beserta kamus dan catatan data |
| `hasil/` | Gambar keluaran analisis dan `hasil_analisis.xlsx` |
| `laporan/` | Laporan projek, kode Python, dan dokumentasi penggunaan AI (PDF) |
| `requirements.txt` | Pustaka Python yang dipakai |

## Cara menjalankan
1. Buka notebook di Google Colab (File, Upload notebook).
2. Jalankan sel pertama, lalu unggah `3TIA_07_ECommerceOlist.xlsx` ketika diminta.
3. Pilih Runtime, Run all. Keluaran tersimpan di folder `hasil/` pada Colab.

Opsional: sel "Tahap 0" dapat membentuk ulang data dari tiga berkas mentah Olist (`olist_orders_dataset.csv`, `olist_order_items_dataset.csv`, `olist_order_reviews_dataset.csv`) jika berkas tersebut diunggah.

## Sumber data
Olist. (2018). *Brazilian E-Commerce Public Dataset by Olist* [Data set]. Kaggle. https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
