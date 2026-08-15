# Customer Segmentation Analysis

## Project Overview
This project applies **Unsupervised Learning (K-Means Clustering)** to segment credit card customers into distinct behavioral groups, based on their spending, payment, and credit usage patterns. This is Project 3 of the DecodeLabs Data Science Internship.

## Objective
Discover hidden mathematical groupings in unlabeled customer data using distance-based algorithms, then translate those clusters into actionable business personas.

## Dataset
- **Source:** Credit Card Dataset for Clustering (Kaggle)
- **Size:** ~8,950 customers, 18 behavioral features
- **Features include:** Balance, Purchases, Cash Advance, Credit Limit, Payments, Tenure, etc.

## Pipeline
1. **Data Cleaning** — Handled missing values (median imputation), dropped non-numeric ID column
2. **Scaling** — StandardScaler applied to normalize feature ranges
3. **Dimensionality Reduction** — PCA reduced 17 features to 12 components (96% variance retained)
4. **Clustering** — K-Means applied; optimal K=3 determined via Elbow Method and Silhouette Score
5. **Persona Translation** — Clusters interpreted into business-actionable customer segments

## Key Results

| Cluster | Size | Persona | Key Trait |
|---|---|---|---|
| 0 | 1,598 (18%) | Cash Advance Reliant | High cash advance, low purchases |
| 1 | 6,101 (68%) | Low-Engagement Majority | Low balance, low activity |
| 2 | 1,251 (14%) | High-Value Loyalists | High purchases, 95% purchase frequency |

## Tech Stack
- Python, pandas, numpy
- matplotlib, seaborn
- scikit-learn (StandardScaler, PCA, KMeans, silhouette_score)

## How to Run
```bash
pip install -r requirement.txt
jupyter notebook main_notebook/Customer_segmentation.ipynb

Author
Azhar Mehmood — Data Science Intern, Decodelabs