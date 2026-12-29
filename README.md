<p align="center"><img src="assets/banner.svg" alt="BCG Financial Analysis" width="100%"></p>

<p align="center">
<a href="https://www.python.org"><img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python"></a>
<a href="https://pandas.pydata.org"><img src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white" alt="pandas"></a>
<a href="https://matplotlib.org"><img src="https://img.shields.io/badge/Matplotlib-11557C" alt="Matplotlib"></a>
<a href="https://jupyter.org"><img src="https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter"></a>
</p>

## 📌 Overview

This project compares the financial performance of **Microsoft, Tesla and Apple** for fiscal years 2023–2025, using figures from their 10-K filings (SEC EDGAR). It was built as part of the **BCG GenAI Job Simulation on Forage**, to find trends that can be useful for a financial chatbot.

## 🔄 Workflow

```mermaid
flowchart LR
    A[10-K filings] --> B[Excel / CSV] --> C[pandas] --> D[Growth & ratios] --> E[Charts] --> F[Insights]
```

## 📊 Results

<img src="assets/revenue.svg" alt="Total revenue by company and year" width="100%">
<br><br>
<img src="assets/net_income.svg" alt="Net income trend" width="100%">
<br><br>
<img src="assets/margin.svg" alt="Profit margin by company and year" width="100%">

## 💡 Key Insights (2023 → 2025)

| Company | Revenue change | Net income change | Profit margin (2025) | Liabilities to assets (2025) |
|---|---:|---:|---:|---:|
| Microsoft | +32.9% | +40.7% | 36.1% | 44.5% |
| Apple | +8.6% | +15.5% | 26.9% | 79.5% |
| Tesla | -2.0% | -74.3% | 4.1% | 39.9% |

- **Microsoft** had the most consistent growth and the best profit margin.
- **Apple** is the largest by revenue, but has the most liabilities compared to its assets. Its 2024 net income dip was mainly due to a one-time EU tax charge.
- **Tesla** was the weakest on profit, although its operating cash flow was higher in 2025 than in 2023. Its 2023 profit was boosted by a one-time tax benefit.

## 📁 Project Structure

```
├── BCG_Financial_Analysis_.ipynb
├── financial_data.csv
├── financial_data.xlsx
├── assets/          # animated SVG charts
└── README.md
```

## 🚀 How to Run

```bash
pip install pandas matplotlib jupyter
jupyter notebook BCG_Financial_Analysis_.ipynb
```

## ⚠️ Limitations

Only three companies, three years and five metrics are covered. Fiscal years end in different months (Apple: September, Microsoft: June, Tesla: December).

## 👩‍💻 Author

**Khevna Goyani**, BCA and data science student

[GitHub](https://github.com/khevnagoyani-bit) • [LinkedIn](https://www.linkedin.com/in/khevnagoyani) • [Email](mailto:khevnagoyani@gmail.com)
