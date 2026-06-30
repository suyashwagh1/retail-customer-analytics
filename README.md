# Retail Customer Analytics — RFM Segmentation, Cohort Retention & Behavioral Clustering

**Dataset:** UCI Online Retail (UK-based gift retailer, Dec 2010 – Dec 2011)
**Stack:** Python · pandas · scikit-learn · matplotlib · Tableau
**Author:** Suyash Wagh | M.S. Data Science, University at Buffalo 2026

---

## Project Overview

End-to-end customer analytics project on a real e-commerce transaction dataset (541,909 raw records). Covers data quality auditing, outlier investigation, cohort retention analysis, RFM segmentation, Pareto analysis, and K-Means behavioral clustering — with a documented outlier-correction methodology that materially changed the clustering conclusion.

**Headline finding:** Champions (22% of customers) generate 65% of total revenue ($5.79M of $8.89M). An independent K-Means clustering analysis, after correcting for 25 extreme wholesale-style outliers, confirms this finding — identifying a "Power Users" cluster (8.2% of customers) with 16x average purchase frequency and 8.4x average spend versus the rest of the base.

---

## Data Cleaning Summary

| Step | Rows Removed | Rows Remaining |
|---|---|---|
| Raw dataset | — | 541,909 |
| Drop missing CustomerID (guest checkouts) | 135,080 | 406,829 |
| Remove cancellations/adjustments (InvoiceNo "C"/"A") | 8,905 | 397,924 |
| Remove negative/zero quantity & price | 40 | 397,884 |
| Remove exact duplicates | 5,192 | 392,692 |
| Remove 2 extreme wholesale outlier invoices | 2 | 392,690 |

---

## Key Results

| Metric | Value |
|---|---|
| Total Revenue | $8,887,208.89 |
| Total Orders | 18,532 |
| Unique Customers | 4,337 |
| Average Order Value | $479.56 |
| Avg Orders per Customer | 4.27 |
| Champions Revenue Share | 65% ($5.79M) |
| Pareto Threshold | 26.7% of customers → 80% of revenue |
| Dec-2010 Cohort M+1 Retention | 36.6% |
| Avg M+1 Retention (all cohorts) | ~20% |
| Optimal Clusters (outliers removed) | K=2, silhouette 0.629 |

---

## Methodology Highlights

**Outlier Investigation (key differentiator):** Initial K-Means on the full dataset produced a deceptively perfect silhouette score of 0.90 at K=2. Investigation revealed this was driven by just 25 extreme wholesale-style customers (one averaging 69 orders and $82,520 in spend) distorting the cluster geometry. After removing these outliers and re-running, K=2 remained optimal but with a more realistic silhouette score of 0.629, revealing genuine behavioral structure:

- **Power Users (354 customers, 8.2%):** 19-day recency, 16 orders avg, $7,969 avg spend
- **Occasional Buyers (3,958 customers, 91.8%):** 100-day recency, 2.8 orders avg, $949 avg spend

This independently validates the RFM "Champions" finding using an unsupervised method.

**RFM Segmentation:** Customers scored 1-5 on Recency, Frequency, and Monetary value using quintile-based scoring, then mapped to 8 business segments (Champions, Loyal, At Risk, Cant Lose Them, Churned, etc.) using rule-based logic.

**Cohort Retention:** Monthly acquisition cohorts tracked over a 13-month retention window. The founding December 2010 cohort showed exceptional 35-50% sustained retention — well above typical e-commerce benchmarks of 15-20%.

---

## Repository Structure

```
retail-customer-analytics/
├── README.md
├── notebook/
│   └── Retail_Customer_Analytics.ipynb
├── data/
│   ├── orders_clean.csv
│   ├── rfm_segments.csv
│   ├── retention_matrix.csv
│   └── monthly_revenue.csv
└── tableau/
    ├── dashboard.twbx
    └── dashboard_screenshot.png
```

---

## Resume Bullets

- Cleaned and validated 541K e-commerce transaction records down to 392K verified purchases, investigating and removing 25 extreme outlier transactions that were distorting downstream analysis
- Built monthly cohort retention matrices identifying a founding customer cohort with 35-50% sustained retention, 2x above industry benchmark
- Performed RFM segmentation across 4,337 customers, identifying a Champions segment (22% of customers) generating 65% of total revenue
- Applied K-Means clustering with rigorous outlier correction methodology, demonstrating how unchecked outliers can produce misleadingly high silhouette scores (0.90 → 0.629 after correction)
- Quantified Pareto revenue concentration (26.7% of customers = 80% of revenue) to inform retention investment prioritization
- Built an interactive Tableau dashboard visualizing cohort retention, RFM segments, and revenue distribution for stakeholder consumption

---

## Project Narrative

**Situation:** Given a real 541K-row e-commerce transaction dataset with no prior customer segmentation framework.

**Task:** Build a complete customer analytics pipeline to identify high-value customers and quantify retention performance.

**Action:** Cleaned the dataset (removing guest checkouts, cancellations, and data entry errors), built cohort retention matrices, performed RFM segmentation, and ran K-Means clustering. When initial clustering returned a suspiciously perfect silhouette score, investigated further and discovered 25 outlier transactions were responsible — removed them and re-ran the analysis to get a defensible result.

**Result:** Delivered a validated finding that 22% of customers (Champions) drive 65% of revenue, confirmed independently through both rule-based RFM scoring and unsupervised clustering — with a documented methodology showing why outlier handling matters before drawing conclusions from clustering algorithms.

---

## Tableau Dashboard

**Live Dashboard:** https://public.tableau.com/app/profile/suyash.wagh6600/viz/RetailCustomerAnalytics/Dashboard1
Visualizes: monthly revenue trend, RFM segment distribution, cohort retention heatmap, and Pareto curve.
