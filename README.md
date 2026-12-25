# Indonesian Palm Oil Production Analysis & Dashboard (2020–2023)

End-to-end data analysis project and interactive **Looker Studio** dashboard exploring Indonesian plantation production from **2020 to 2023** using data from Badan Pusat Statistik (BPS).

## Live Dashboard & Report
- **Interactive Dashboard:** [View on Looker Studio](https://datastudio.google.com/reporting/e657a28c-33e0-43c8-b788-d2e943001fc3)
- **Analytical Report:** [View PDF Report](./Analisis%20Produksi%20Kelapa%20Sawit%20Indonesia%20(2020–2023).pdf)

![Dashboard Preview](./Indonesian_Palm_Oil_Production_Dashboard_(2020_2023).png)

## Dataset Overview
- **Source:** Badan Pusat Statistik (BPS) — Produksi Tanaman Perkebunan
- **Coverage:** 38 provinces × 4 years (2020–2023) = **152 rows**
- **Commodities:** Kelapa Sawit (primary focus), Kelapa, Karet, Kopi, Kakao, Tebu, Teh, Tembakau

## Key Insights
- **National Trend:** Production dropped **-4.29%** in 2021 (48,296.90k to 46,223.30k tons) and gradually recovered to 47,084.29k tons in 2023 (-2.51% below 2020).
- **Regional Dominance:** Sumatra (**54.83%**) and Kalimantan (**41.32%**) account for **96.15%** of total national output.
- **Top 5 Provinces:** Riau, Kalimantan Tengah, Kalimantan Barat, Sumatera Utara, and Kalimantan Timur contribute **67.97%** of national production.
- **Cross-Commodity Correlation:** Palm oil and rubber show the strongest positive correlation (**r = 0.59, R² = 0.35**).

## Tools Used
- **Google Colab (Python / pandas):** Data merging and initial standardization
- **Google Sheets:** Data cleaning, IQR outlier detection, Pearson correlation, and exploratory visuals
- **Looker Studio:** Interactive dark-mode dashboard design & deployment
