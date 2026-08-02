# Analisis Performa Ritel Superstore (2011-2013) - Portofolio Data Analyst
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-Business_Intelligence-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
---

## 🔥 Ikhtisar Proyek

Proyek ini bertujuan untuk menganalisis performa bisnis ritel global "Superstore" menggunakan data historis transaksi selama periode tahun 2011 hingga 2013. Tujuannya adalah untuk mengubah data mentah menjadi wawasan bisnis yang dapat ditindaklanjuti (*actionable insights*) bagi pemangku kepentingan.

Saya membangun dashboard interaktif menggunakan **Microsoft Power BI** untuk melacak KPI utama, memantau tren penjualan dan profit, menganalisis kontribusi produk dan segmen pelanggan, serta mengevaluasi kinerja operasional secara regional.

---

## 🎯 Problem Statement Bisnis

Sebagai Data Analyst, saya mencoba menjawab beberapa pertanyaan kunci dari manajemen Superstore:
1. Bagaimana tren pertumbuhan Penjualan dan Profitabilitas dari tahun ke tahun (YoY)?
2. Kategori produk dan segmen pelanggan mana yang memberikan kontribusi terbesar terhadap pendapatan?
3. Negara bagian mana di AS yang memiliki performa operasional (Order, Sales, Profit) terbaik dan terburuk?
4. Faktor apa saja (sub-kategori produk) yang paling memengaruhi peningkatan penjualan?

---

## 🛠️ Alat dan Teknologi

* **Microsoft Power BI Desktop:** Digunakan untuk ETL (Data Cleaning & Transformation via Power Query), Pemodelan Data, Pembuatan Metrik DAX, dan Visualisasi Data.

---

## 📊 Struktur & Fitur Dashboard Interaktif

Dashboard ini dirancang dengan beberapa tampilan fokus yang terintegrasi:

### 1. Dashboard Eksekutif (Ikhtisar Kinerja Utama)
* **KPI Ringkasan:** Menampilkan Total Sales ($608.5K), Total Order (1,310), Total Profit ($81.7K), Total Customer (637), dan Total Qty (9,810) beserta indikator pertumbuhan YoY.
* **Tren Sales & Profit:** Grafik garis gabungan untuk melihat fluktuasi bulanan dan keselarasan antara pendapatan dan keuntungan.
* **Analisis Kontribusi:** *Donut chart* untuk melihat porsi Penjualan berdasarkan Segmen Pelanggan (Consumer memimpin dengan 48.69%) dan Kategori Produk (Technology memimpin dengan 37.15%).
* **Tren Volume Order + Forecast:** Grafik garis yang menunjukkan tren pesanan bulanan dan prakiraan (*forecasting*) otomatis untuk tahun 2014 berdasarkan data historis.

### 2. Dashboard Regional & Operasional
* **Peta Regional Interaktif:** Visualisasi peta yang menunjukkan distribusi penjualan di AS berdasarkan gradasi warna.
* **Tabel Detail Negara Bagian:** Tabel komprehensif yang memuat metrik Total Order, Total Sales, dan Total Profit per negara bagian, lengkap dengan persentase YoY dan *sparklines* tren. Ini memudahkan manajemen mengidentifikasi area yang membutuhkan perhatian khusus (misalnya, Colorado dan North Carolina yang mengalami kerugian YoY).

### 3. Dashboard Analisis Faktor Kunci (*Key Influencers*)
* **AI-Driven Insights:** Analisis otomatis menggunakan visual bawaan Power BI yang menunjukkan bahwa Sub-Kategori 'Tables' (Meja), 'Chairs' (Kursi), dan 'Phones' (Telepon) memiliki pengaruh signifikan terhadap peningkatan rata-rata penjualan. Ini membantu dalam pengambilan keputusan inventaris dan strategi pemasaran.

---

## 💡 Wawasan Bisnis Utama

Berdasarkan analisis dashboard, berikut adalah beberapa wawasan utama yang ditemukan:
1. **Pertumbuhan Positif:** Bisnis menunjukkan pertumbuhan YoY yang kuat di tahun 2013, dengan Sales naik 29.3% dan Profit naik 32.6%.
2. **Pilar Pendapatan:** Segmen Consumer dan Kategori Technology adalah pendorong utama pendapatan Superstore.
3. **Kesehatan Regional:** Terdapat kesenjangan performa regional yang besar. Meskipun penjualan tinggi di beberapa area, negara bagian seperti Colorado dan North Carolina menunjukkan kerugian YoY yang signifikan, menunjukkan perlunya evaluasi strategi harga atau operasional di area tersebut.
4. **Peluang Produk:** Sub-kategori 'Tables' dan 'Chairs' adalah *influencer* utama peningkatan penjualan, menunjukkan permintaan pasar yang tinggi.

---

## 📂 Struktur Repositori

Business Intelligence Tool: Microsoft Power BI / Tableau
Dataset: Kaggle Superstore Dataset
Teknik Analisis: Time Series Forecasting, Geospatial Mapping, YoY Metric Calculations, AI-Driven Key Influencers analysis.
