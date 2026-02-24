# Behavioral Segmentation of Bank Cardholders

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3.0-orange.svg)
![HDBSCAN](https://img.shields.io/badge/HDBSCAN-Clustering-blueviolet.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.0.3-150458.svg?logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg?logo=jupyter)
![Parquet](https://img.shields.io/badge/Data-11.5M_Transactions-brightgreen.svg)
![Segments](https://img.shields.io/badge/Segments-8_Clusters-red.svg)
![Silhouette](https://img.shields.io/badge/Silhouette_Score-0.4128-yellow.svg)


---

## What This Is

Banks sit on mountains of transaction data but rarely use it beyond fraud detection. This project flips that — taking raw card transaction logs and turning them into actionable customer intelligence through behavioral clustering.

The pipeline ingests **11.5 million transactions** spanning two years, engineers 26 behavioral features per cardholder, and runs both KMeans and HDBSCAN clustering to identify **8 distinct spending personas** — from hyperactive POS loyalists to dormant at-risk accounts. Each segment comes with a profile and a concrete business strategy.

Built in 24 hours at a hackathon. Sponsors: Mastercard, Digital & Space Ministry (Kazakhstan), Astana Hub.

---

## Results at a Glance

| Model | Clusters | Silhouette Score | Noise Detected |
|---|---|---|---|
| KMeans (k=8) | 8 | **0.4128** | None |
| HDBSCAN | 8 + noise | — (density-based) | 102 users (5.1%) |

**PCA variance retained**: 74.65% in 5 dimensions (from 26 raw features)

The two models largely agree on macro-level structure but HDBSCAN adds useful granularity — it splits KMeans' broad "active user" clusters into distinct hyperactive vs. balanced sub-groups, and naturally flags anomalous accounts as noise without forcing them into a cluster.

---

## The 8 Segments

| # | Persona | Users | Avg Spend (KZT) | Defining Trait |
|---|---|---|---|---|
| 0 | Dormant Light Users | 164 (8.2%) | ₸6.6M | Inactive, long gaps |
| 1 | Cash-Heavy Withdrawers | 139 (7.0%) | ₸97.8M | 76% ATM dependency |
| 2 | Single-Use Silent | 93 (4.7%) | ₸35.2M | One category, one wallet |
| 3 | Focused High-Value | 107 (5.4%) | ₸101M | Category-loyal, high ticket |
| 4 | Hyperactive POS Loyalists | 200 (10.0%) | ₸151M | **48 txns/day**, 85% POS |
| 5 | Heavy Generalist Spenders | 135 (6.8%) | ₸227M | High volume, diverse MCC |
| 6 | Mid-Range Balanced | 809 (40.5%) | ₸124M | General purpose, stable |
| 7 | Digital-First Omnichannel | 251 (12.6%) | ₸112M | 60% ECOM, max wallet diversity |
| -1 | Noise / Mixed | 102 (5.1%) | ₸145M | Erratic patterns, at-risk |

**22% of the user base (segments 3, 4, 5) accounts for a combined ₸479M average spend — the premium tier worth protecting.**

---

## Dataset

**Source**: `DECENTRATHON_3.0.parquet` (659.9 MB, provided by Decentrathon organizers) — [Download via Google Drive](https://drive.google.com/file/d/1tRSuE3yLgZtTkMc-jsfH_RxOm_o_Z3PU/view?usp=share_link)

| Dimension | Value |
|---|---|
| Total transactions | 11,536,850 |
| Unique cardholders | 2,000 |
| Date range | Jan 2023 – Dec 2024 |
| Median transaction | ₸6,071 KZT |
| Average transaction | ₸20,167 KZT |
| Transaction types | POS, ECOM, ATM, BILL_PAYMENT, P2P, SALARY |
| Merchant categories | 13 MCC categories, 500 merchants |
| Cities | 6 (Almaty, Astana, Shymkent, others) |

**Data quality**: zero duplicate transaction IDs, zero missing values in critical fields post-cleaning. The ~21% missing rate in merchant fields is expected — ATM withdrawals and P2P transfers don't have merchant metadata.

---

## Feature Engineering

26 features engineered per cardholder, across 6 behavioral dimensions:

**Volume & Intensity** — `txn_count`, `total_amount`, `avg_txn_amount`, `active_days`, `txn_per_day`, `days_active_ratio`

**Channel Mix** — `pct_pos`, `pct_ecom`, `pct_atm`, `pct_billpay`, `pct_p2p`, `pct_salary`

**Technology Adoption** — `pct_qr`, `pct_contactless`, `pct_chip`, `pct_wallet`, `wallet_type_diversity`

**Merchant Diversity** — `unique_mcc_count`, `top_mcc_ratio`, `mcc_entropy`

**Geography & Currency** — `foreign_txn_ratio`, `num_foreign_currencies`, `merchant_city_diversity`

**Temporal Patterns** — `months_active_ratio`, `last_txn_days_ago`, `avg_txn_day_gap`

The entropy-based diversity metrics (`mcc_entropy`, `wallet_type_diversity`) turned out to be particularly discriminative — they cleanly separate focused single-category users from broad lifestyle spenders without needing explicit category labels.

---

## Pipeline

```
Raw parquet (11.5M rows)
        │
        ▼
01_data_cleaning.ipynb
   └─ Handle missing values, type conversions, drop unusable fields
        │
        ▼
02_feature_engineering.ipynb
   └─ Aggregate to card_id level → 2,000 × 26 feature matrix
        │
        ▼
03_modeling_kmeans.ipynb
   └─ StandardScaler → PCA (5D, 74.65% variance) → KMeans k=8
   └─ Silhouette sweep k=3..10, best at k=8 (score: 0.4128)
        │
        ▼
04_modeling_hdbscan.ipynb
   └─ HDBSCAN(min_cluster_size=50, min_samples=10) on PCA embeddings
   └─ 8 clusters + 102 noise points
        │
        ▼
05_visualization_and_insights.ipynb
   └─ Sankey diagrams, heatmaps, cross-model comparison
```

---

## Project Structure

```
mastercard_hackathon/
├── data/
│   ├── raw/
│   │   └── DECENTRATHON_3.0.parquet          # Source data (not in repo, 659.9 MB)
│   └── processed/
│       ├── cleaned_transactions.parquet       # Post-cleaning, 11.5M rows
│       ├── cardholder_features.parquet        # 2,000 × 27 feature matrix
│       ├── X_scaled.npy                       # StandardScaler output
│       ├── X_pca_5d.npy                       # PCA embeddings (5D)
│       ├── segments_kmeans.parquet            # KMeans assignments
│       └── segments_hdbscan.parquet           # HDBSCAN assignments
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_modeling_and_segmentation_kmeans.ipynb
│   ├── 04_modeling_and_segmentation_hdbscan.ipynb
│   └── 05_visualization_and_insights.ipynb
├── presentation/
│   └── presentation-4.pdf
├── data_dictionary.md
├── requirements.txt
└── README.md
```

---

## Quickstart

```bash
git clone https://github.com/aktilekishanov/mastercard-hackathon-behavioral-segmentation.git
cd mastercard-hackathon-behavioral-segmentation

python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

Download `DECENTRATHON_3.0.parquet` from [Google Drive](https://drive.google.com/file/d/1tRSuE3yLgZtTkMc-jsfH_RxOm_o_Z3PU/view?usp=share_link) and place it in `data/raw/`, then run notebooks in order (01 → 05). Each notebook saves its outputs to `data/processed/` so you can resume from any step.

**Runtime estimate**: Notebooks 01–02 take ~10–15 min on a standard laptop (data volume). Notebooks 03–05 are fast once features are precomputed.

---

## Tech Stack

| Category | Libraries |
|---|---|
| Data | `pandas`, `numpy`, `pyarrow` |
| ML | `scikit-learn`, `hdbscan`, `scipy` |
| Visualization | `matplotlib`, `seaborn`, `plotly` |
| Environment | `jupyter`, Python 3.8+ |

No GPU required. Everything runs on CPU.

---

## Key Design Decisions

**Why PCA before clustering?** 26 features → curse of dimensionality. Running KMeans directly on 26 dims gives worse silhouette scores and less interpretable clusters. 5D PCA retains 74.65% of variance while making distance metrics meaningful again.

**Why both KMeans and HDBSCAN?** KMeans is fast and gives a strong baseline with interpretable centroids. HDBSCAN validates the structure without assuming spherical clusters and surfaces outliers — the 5.1% noise category would have been force-assigned to a cluster with KMeans, masking the at-risk signal.

**Why k=8?** Silhouette sweep from k=3 to k=10; score peaked at k=8 (0.4128). Also happens to produce semantically meaningful, business-interpretable segments rather than arbitrary splits.

---

## Limitations

- Single issuer bank — patterns reflect one institution's product mix
- No demographic data (age, income) — segmentation is purely behavioral
- Static snapshot — doesn't capture segment migration over time
- No real-time scoring pipeline yet (model artifacts aren't deployed)

Obvious next steps: temporal segmentation to track user migration between segments month-over-month, a churn prediction layer on top of the cluster features, and a lightweight Flask/FastAPI endpoint for scoring new cardholders at onboarding.

---

## About

Built by **Aktilek Ishanov** for **Decentrathon 3.0** — May 23–24, 2025, Astana, Kazakhstan.

Track: AI in Card Transactions | Sponsors: Mastercard, Digital & Space Ministry, Astana Hub, Decentra

[View Certificate](https://drive.google.com/file/d/17JurMGTj1i0ZG8NbH1_y0_xu0sUtbj63/view?usp=share_link)

aktilek.ishanov@gmail.com