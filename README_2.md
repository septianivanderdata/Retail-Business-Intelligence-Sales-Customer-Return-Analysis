# Retail Sales Analysis Dashboard

Dashboard analisis penjualan retail menggunakan Power BI, dibangun di atas star schema untuk mengungkap pola transaksi, retur, dan perilaku pelanggan.

## Latar Belakang

Dataset retail sering mengandung anomali yang bisa mendistorsi analisis jika tidak ditangani — outlier transaksi, retur yang tidak proporsional, atau agregasi yang menyesatkan pada segmen dengan volume kecil. Project ini dibangun untuk menjawab: **bagaimana pola penjualan dan retur retail bisa dibaca secara akurat, tanpa terjebak noise dari data mentah?**

## Data

- **Sumber:** Dataset publik dari Kaggle (data retail transaksional)
- **Format:** CSV, dimodelkan ke star schema di Power BI
- **Skala waktu:** Level harian, teragregasi ke bulanan/tahunan lewat `Dim_Date`

### Struktur Model

| Tabel | Peran | Kolom Utama |
|---|---|---|
| `Fact_Sales` | Fact table transaksi | Country, CustomerID, Date, InvoiceDate, InvoiceNo, IsReturn, Quantity, StockCode, UnitPrice |
| `Dim_Date` | Dimensi waktu | Date, MonthName, MonthNumber, Year, YearMonth |
| `Dim_Customer` | Dimensi pelanggan | CustomerID, CustomerType |
| `Dim_Product` | Dimensi produk | StockCode, Description |

Relasi: `Fact_Sales` terhubung one-to-many ke tiap tabel dimensi melalui `Date`, `CustomerID`, dan `StockCode`.

## Temuan Utama

- Terdeteksi outlier ekstrem pada volume transaksi (hingga 80.995 unit dalam satu baris) yang, jika tidak difilter, mendistorsi rata-rata penjualan secara signifikan.
- Return Rate mentah tercatat 4.88%, namun turun menjadi 2.15% setelah diterapkan guard-rail statistik (minimum 100 transaksi per segmen) untuk menghindari bias dari segmen bervolume kecil.
- Segmentasi `CustomerType` dan `Dim_Date` memungkinkan breakdown tren bulanan dan tahunan secara granular.

## Metodologi

1. **Data cleaning**: identifikasi dan penanganan outlier pada `Quantity` dan `UnitPrice`.
2. **Modeling**: transformasi data flat CSV menjadi star schema (1 fact table + 3 dimension table) untuk performa query dan kemudahan analisis di Power BI.
3. **Guard-rail statistik**: metrik seperti Return Rate hanya dihitung pada segmen dengan jumlah transaksi ≥ 100, agar tidak bias oleh sampel kecil.
4. **Visualisasi**: dashboard interaktif dengan filter waktu, kategori pelanggan, dan produk.

## Cara Mengakses

Dashboard di-publish melalui Power BI Service:

🔗 **[Link Dashboard]** — *(isi link publish-to-web atau share link di sini)*

> **Catatan:** Jika link mengarah ke `app.powerbi.com/groups/...`, tautan tersebut bersifat privat ke akun penulis dan tidak bisa diakses publik. Untuk demo publik, gunakan fitur **Publish to Web** di Power BI (File → Export → Publish to web) dan ganti link di atas dengan URL hasil publish tersebut.

## Keterbatasan

- Dataset merupakan sampel publik dari Kaggle, bukan data transaksi retail milik penulis secara langsung — insight bersifat ilustratif terhadap pola umum, bukan spesifik satu bisnis.
- Guard-rail 100 transaksi adalah threshold yang dipilih secara pragmatis, bukan hasil uji statistik formal (misal power analysis) — cocok untuk exploratory analysis, bukan pengambilan keputusan berisiko tinggi tanpa validasi lanjutan.
- Model belum memasukkan dimensi geografis granular (hanya `Country` di level fact table).

## Tech Stack

- Power BI Desktop (modeling, DAX, visualisasi)
- Power BI Service (publishing)
- Sumber data: Kaggle (CSV)

## Kontak

Septian Ivander Simangunsong
Portofolio: [septianivanderdata.github.io/portofolio](https://septianivanderdata.github.io/portofolio/)
