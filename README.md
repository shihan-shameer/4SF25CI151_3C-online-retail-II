# Exploratory Data Analysis (EDA) & Feature Engineering — Online Retail II

An end-to-end, reproducible Exploratory Data Analysis and Feature Engineering project on the **Online Retail II** e-commerce transaction dataset (`1,067,371` raw line items spanning December 2009 – December 2011).

**Repository:** `4SF25CI151_3C-online-retail-II` (Public)  
**USN / Section:** `4SF25CI151` / `3C`

---

## Repository Structure

```text
.
├── online_retail_II_eda_fe.ipynb          # Complete executed notebook (code, markdown, tables & inline plots)
├── data/
│   ├── online_retail_II.csv               # Original raw CSV dataset (90.46 MB, under GitHub's 100 MB limit)
│   ├── online_retail_II_cleaned_features.csv.gz  # Cleaned & feature-engineered line items (33.54 MB gzipped CSV)
│   └── customer_features.csv              # Customer-level RFM & behavioral feature table (0.92 MB CSV)
├── figures/                               # 15 exported PNG charts (01–15)
├── requirements.txt                       # Python dependencies
└── README.md
```

---

## Dataset Overview

- **Domain:** UK-based non-store e-commerce / wholesale giftware retail
- **Source:** [Online Retail II (UCI via Hugging Face)](https://huggingface.co/datasets/attik/Online-Retail-II-UCI/resolve/main/online_retail_II.csv)
- **Period:** `2009-12-01 07:45:00` to `2011-12-09 12:50:00` (738 days)
- **Currency:** British Pound Sterling (GBP, £)
- **Raw Dimensions:** `1,067,371` rows × `8` columns (`90.46 MB` on disk; `345.12 MB` deep RAM usage)

### Original Attributes
| Column | Description |
|---|---|
| `Invoice` | 6-digit invoice ID (`C` prefix = cancellation/credit note, `A` prefix = bad-debt adjustment) |
| `StockCode` | Product identifier (standard items: 5 digits + optional 1–2 letters) |
| `Description` | Free-text item description |
| `Quantity` | Number of units per line item (negative for returns/write-offs) |
| `InvoiceDate` | Date and time of transaction |
| `Price` | Unit price in GBP (£) |
| `Customer ID` | 5-digit customer identifier (null for guest checkouts) |
| `Country` | Customer country |

---

## Methodology & Data Cleaning Summary

| Stage | Rows | Columns | Key Action |
|---|---:|---:|---|
| Raw CSV (`online_retail_II.csv`) | `1,067,371` | 8 | Original file as downloaded |
| Deduplicated Ledger (`df_clean`) | `1,033,036` | 21 | Removed **34,335** exact duplicates (**22,844** from the Dec 1–9, 2010 sheet overlap, saving £431,716.87 in double-counted revenue); parsed `InvoiceDate`, cast `Customer ID` to `Int64`, cast `Country` to `category`, trimmed **206,396** whitespace-padded descriptions, standardized `EIRE→Ireland` / `RSA→South Africa` / `USA→United States`, and flagged cancellations (`C`), bad debt (`A`/`B`), non-product codes (`POST`, `DOT`, `M`, `BANK CHARGES`, `AMAZONFEE`, etc.), and guest checkouts |
| Valid Product Sales (`df_feat`) | `1,003,214` | 45 | Positive qty & price, standard SKU, excluding cancellations/adjustments/fee codes; exported to `data/online_retail_II_cleaned_features.csv.gz` |
| Customer Feature Table (`cust_feat`) | `5,852` | 26 | Aggregated RFM, tenure, basket, cancellation & behavioral features across registered customers (excl. 2 cancelled mega-orders); exported to `data/customer_features.csv` |

### Notable Data Quality Discoveries
- **100% of the 4,382 raw rows missing `Description`** have `Price == 0` (inventory write-offs/adjustments).
- **243,007 raw rows (22.77%)** lack `Customer ID` — flagged as `IsGuestCustomer` rather than dropped, preserving **13.27% (£2.57M)** of valid product revenue.
- **Two mega-orders** (`80,995` units = £168,469.60 and `74,215` units = £77,183.60) were cancelled **12–16 minutes later** (`C581484` & `C541433`); flagging them prevents a **£245,653.20** gross-revenue overstatement.
- One cancellation invoice (`C496350`, `StockCode='M'`, £373.57) carries a positive quantity (`+1`).

---

## Key EDA Findings

1. **Duplicate Overlap Artifact:** `66.5%` (`22,844` of `34,335`) of exact duplicates occur during `2010-12-01`–`2010-12-09` (UCI two-sheet merge overlap), inflating net revenue by **£431,716.87**.
2. **UK Dominance vs High-AOV Exports:** The **UK accounts for 85.34% (£16.55M)** of valid product revenue, while top export markets (**Netherlands ~£2.5k AOV**, **Switzerland ~£1.09k**, **Ireland ~£1.04k**) act as larger-ticket wholesale accounts.
3. **Strong Q4 Seasonality & YoY Growth:** Valid revenue averaged **£1.07M/month** in Sep–Dec vs **£0.65M/month** in Jan–Aug (**1.64×** higher), peaking in **November 2011 (£1.45M, 2,751 orders)**. Jan–Nov grew **+2.11% YoY** (2010→2011).
4. **Business-Hours & Single-Saturday Pattern:** Orders peak at **12:00 (6,369 orders)** across Mon–Fri and Sunday. Across the entire two-year span, **Saturday had orders on just one date (`2009-12-05`, 30 invoices)**.
5. **Bulk Wholesale Elasticity:** Unit `Price` and `Quantity` have a **Spearman correlation of ρ = −0.426** (median line qty = **4 units**, mean = **11.00**, max fulfilled = **19,152**).
6. **Cancellation Leakage:** **14.21%** of standard-product invoices (`7,405 / 52,120`) are cancellations/credit notes (**£716,425.97**, `3.65%` of gross sales), highest in **Channel Islands (28.0%)** and **Germany (27.3%)** and lowest in **Netherlands (~5%)**.
7. **Severe Pareto Concentration:** Among `5,852` registered customers (**Gini = 0.738**), the **top 20% generate 76.9%** of revenue (top 10% = **63.4%**, top 1% = **31.3%**). The **top 10% of SKUs (487 items)** generate **62.1%** of sales.

---

## Engineered Features

### Line-Item Level (`data/online_retail_II_cleaned_features.csv.gz`)
- **Calendar & Cyclical:** `Year`, `Month`, `Quarter`, `DayOfWeek`, `Hour`, `IsWeekend`, `Hour_sin`, `Hour_cos`, `Month_sin`, `Month_cos`, `TimeOfDay`, `IsHolidaySeason`
- **Mathematical / Scaling:** `LineTotal`, `LogQuantity`, `LogPrice`, `LogLineTotal`, `ItemShareOfBasket`, `PriceDeviationFromProductMedian` *(note: fit SKU medians on train split only in supervised ML)*
- **Categorization & Domain:** `OrderSizeTier`, `PriceTier`, `Region` (9 business regions mapped from 43 countries), `IsGiftOrSeasonal` (regex keyword flag from cleaned descriptions)
- **Basket Context:** `InvoiceLineCount`, `InvoiceTotalValue`

### Customer Level (`data/customer_features.csv`)
- `RecencyDays`, `Frequency`, `Monetary`, `TotalUnits`, `AvgOrderValue`, `AvgBasketSize`, `UniqueProducts`, `CustomerTenureDays`, `AvgDaysBetweenOrders`, `IsRepeatCustomer`, `WeekendOrderShare`, `PreferredHour`, `SeasonalItemShare`, `PrimaryCountry`, `PrimaryRegion`, `CancellationCount`, `CancelledValue`, `CancellationRate`, `R_Score`, `F_Score`, `M_Score`, `RFM_TotalScore`, `RFM_Segment`

### Leak-Free Validation (Time-Based Split: Pre-`2011-09-01` → Sep–Dec 2011 Repurchase)
| Model | Feature Set | Holdout ROC-AUC |
|---|---|---:|
| Logistic Regression (Baseline) | `LogMonetary` only | `0.7374` |
| Logistic Regression | Engineered RFM + behavioral (10 features) | **`0.8006` (+0.0632)** |
| Random Forest | Engineered RFM + behavioral (10 features) | **`0.8038` (+0.0664)** |

---

## How to Run

1. Install dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Launch Jupyter and open `online_retail_II_eda_fe.ipynb`:
   ```bash
   jupyter notebook online_retail_II_eda_fe.ipynb
   ```
   Or execute headlessly:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace online_retail_II_eda_fe.ipynb
   ```
3. Reading the gzipped processed dataset directly in Pandas:
   ```python
   import pandas as pd
   df_feat = pd.read_csv("data/online_retail_II_cleaned_features.csv.gz")
   cust_feat = pd.read_csv("data/customer_features.csv")
   ```

> **Why is `online_retail_II_cleaned_features.csv.gz` compressed?**  
> Uncompressed, the 45-column line-item file exceeds GitHub's 100 MB single-file limit. Gzip compression reduces it to **33.54 MB** while remaining natively readable by `pd.read_csv()`. The original raw `data/online_retail_II.csv` (`90.46 MB`) and `data/customer_features.csv` (`0.92 MB`) are stored uncompressed.
