# 🚀 Trader Performance vs Market Sentiment Analysis

This project analyzes the relationship between trader performance and Bitcoin market sentiment using two real industry datasets:
- **feargradeindex.csv:** Daily Bitcoin market sentiment ("Fear", "Greed", etc.)
- **historical.csv:** Detailed historical trader transactions and performance.

Perfect for applications, portfolios, and interviews—this script demonstrates top-tier data science skills in the crypto space!

---

## 📦 Features

- **Data cleaning & smart feature engineering**
- **Robust merging and alignment of multi-source data**
- **Statistical analysis (t-test, profit impact by sentiment)**
- **Top trader benchmarking**
- **Portfolio-ready visualizations**
- **Automated tabular and Excel reporting**
- **Exported insights for presentations**

---

## 📝 Dataset Overview

- `feargradeindex.csv`  
  Columns: `timestamp`, `value`, `classification`, `date`
- `historical.csv`  
  Columns: `Account`, `Coin`, `Execution Price`, `Size Tokens`, `Size USD`, `Side`, `Timestamp IST`, `Closed PnL`, ...

---

## ⚡ Quickstart

1. **Clone/download this repo & place both CSV files in the folder.**
2. Install dependencies:
    ```
    pip install -r requirements.txt
    ```
3. Run the analysis:
    ```
    python main.py
    ```
4. Results, plots (`.png`), and tables (`.csv`, `.xlsx`) will be generated in the workspace!

---

## 📊 Outputs

- **Excel & CSV reports** for easy sharing
- **Boxplot:** Trader PnL distribution (Fear vs Greed)
- **Barplot:** Win percentage by sentiment
- **List of top 5 traders by total PnL**
- **Automatically tabulated insights for presentations or blog posts**

---


