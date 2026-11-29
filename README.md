# UPI Fraud & Anomaly Detection Analysis

An exploratory data analysis and rule-based risk scoring project built in **Google Colab** using **Python, Pandas, and NumPy** to investigate behavioral patterns behind UPI transaction fraud.

## Project Overview
Digital payment fraud in UPI rarely happens from a single indicator—it usually involves a combination of unusual device activity, screen-sharing apps, unverified receiver handles, and social-engineering tactics like fake collect requests. 

In this project, I analyzed **26,393 UPI transactions** across **65 raw behavioral and technical features** to clean the data, build a vectorized risk-scoring system using NumPy, and identify which transaction patterns carry the highest fraud risk.

## Folder Structure
```text
UPI-Fraud-Anomaly-Detection-Analysis/
├── data/
│   ├── fraud_dataset.csv              # Raw dataset (26,393 rows x 65 columns)
│   └── cleaned_upi_fraud_scored.csv   # Cleaned subset with calculated risk scores & tiers
├── upi_fraud_analysis.ipynb           # Main Google Colab notebook with step-by-step EDA & scoring
└── README.md
```

## What I Did Step-by-Step
1. **Data Audit & Feature Selection (Pandas):** Inspected 65 columns for missing values and duplicates. Handled missing metadata in `url_referrer` and `request_description` by labeling direct payments explicitly, and narrowed the working table down to 18 business-critical columns.
2. **Outlier Detection (NumPy):** Computed transaction amount Z-scores using `np.mean()` and `np.std()`, flagging transactions more than 2.5 standard deviations above the mean (`np.where`).
3. **Behavioral Risk Scoring (`np.select`):** Combined five red-flag signals—unusual device, unusual IP, unusual location, active screen-sharing apps, and amount outliers—into a composite score to classify every transaction into **Low Risk**, **Medium Risk**, or **High Risk**.
4. **Driver Analysis (`groupby`):** Compared fraud rates across transaction types (`payment` vs. `collection_request`) and receiver handle verification statuses.

## Key Findings
* **Baseline Fraud Split:** Out of 26,393 transactions, **4,545 (17.22%)** were fraudulent and **21,848 (82.78%)** were legitimate.
* **Risk Tier Precision:** Transactions classified into **High Risk** (1,488 cases) and **Medium Risk** (1,396 cases) showed a **100% fraud rate**, isolating 2,884 confirmed fraud cases. Notably, the Medium Risk tier captured high-ticket anomalies averaging **₹22,689.51** (nearly 6x higher than Low Risk transactions).
* **Collect Requests Are High Risk:** **100% of `collection_request` transactions (732 out of 732)** in the dataset were fraudulent, compared to **14.86%** for standard `payment` transactions.
* **Unverified Handles Drive Fraud:** Every single fraudulent transaction (**4,545 cases**) involved an **unverified** UPI handle, whereas **verified** handles had a **0.0% fraud rate**.

## Recommendations
* **Block or Flag Unverified Collect Requests:** Require extra two-factor confirmation or a cooling-off prompt whenever an unverified handle initiates a `collection_request`.
* **Auto-Hold Multi-Signal Transactions:** Automatically pause transactions that trigger 2 or more behavioral flags (such as an active screen-sharing app combined with a Z-score amount spike) before funds are settled.

## Tools Used
* **Python 3**
* **Pandas** (data cleaning, filtering, multi-metric aggregations)
* **NumPy** (vectorized Z-score math, conditional risk tiering with `np.where` and `np.select`)
* **Google Colab**
