# AuraRetail Customer Churn & Revenue Intelligence — Project 1 Report

**Date:** December 11, 2026  
**Project ID:** `gdp-event-ywrenz`  
**Region / BigQuery Location:** `us-central1` / `US`  
**Dataset:** `gdp-event-ywrenz.auraretail_ds`  
**GCS Staging Bucket:** `gs://gdp-event-ywrenz-auraretail-staging`  
**Principal:** `user:karthikchowdaryk555@gmail.com`

---

## 1. Executive Summary

This report summarizes the end-to-end execution of **Project 1: AuraRetail Customer Churn & Revenue Intelligence** across BigQuery Studio, Colab Enterprise, and the Gemini Data Science Agent.

Key outcomes from the live environment and Colab Enterprise runs:
- Provisioned required Google Cloud APIs, least-privilege IAM roles, Cloud Storage staging, and BigQuery tables/views for 5,000 customers, 29,300 orders, 2,493 support tickets, and 43,614 web events.
- Audited enterprise data quality traps (missing `age_band`, NULL `csat_score`, 78 negative order glitches, `> $3,000` outliers, and 19.3% churn imbalance) and joined local marketing campaign metadata (`data/sample_marketing_campaigns.csv`).
- Trained a zero-copy **BigQuery DataFrames 2.0 (`bigframes`)** `XGBClassifier` pipeline (`allow_large_results = False`) and two native **BigQuery ML** models (`churn_boosted_tree_v1` with `ROC-AUC = 0.8832` and `revenue_arima_plus_v1`).
- Identified high-spend (`>= $1,000`) churn candidates via `ML.EXPLAIN_PREDICT`, generated 30-day regional revenue forecasts (`$448,372.32` combined projected 30-day total across all 4 regions), segmented 5,000 customers into 4 behavioral cohorts, and verified the schema semantic gap motivating Project 2.

---

## 2. Environment & Dataset Inventory (Verified in BigQuery)

### 2.1 Enabled Infrastructure
- **APIs Enabled (`infra/01_enable_apis_and_iam.sh`):** `bigquery.googleapis.com`, `cloudaicompanion.googleapis.com`, `dataform.googleapis.com`, `compute.googleapis.com`, `aiplatform.googleapis.com`, `dataproc.googleapis.com`, `dataplex.googleapis.com`, `storage.googleapis.com`.
- **IAM Roles Bound (`user:karthikchowdaryk555@gmail.com`):** `roles/bigquery.studioUser`, `roles/bigquery.user`, `roles/bigquery.dataEditor`, `roles/aiplatform.colabEnterpriseUser`, `roles/cloudaicompanion.user`, `roles/dataproc.editor`, `roles/iam.serviceAccountUser`.
- **Storage Bucket:** `gs://gdp-event-ywrenz-auraretail-staging` (`US-CENTRAL1`, uniform bucket-level access).

### 2.2 BigQuery Tables & Views (`gdp-event-ywrenz.auraretail_ds`)
| Asset | Type | Verified Row Count | Notes |
|---|---|---:|---|
| `customers` | `TABLE` | 5,000 | 19.3% churned (80.7% retained); cryptic `cust_tier_cd`, `chnl_src_id` |
| `orders` | `TABLE` | 29,300 | Contains `rev_adj_flg`, negative data-entry glitches, and `> $3,000` outliers |
| `support_tickets` | `TABLE` | 2,493 | Includes escalation flag, resolution hours, and `csat_score` (with NULLs) |
| `web_events` | `TABLE` | 43,614 | 90-day session funnel (`add_to_cart`, `checkout_start`, duration) |
| `v_customer_churn_features` | `VIEW` | 5,000 | Customer-360 feature view excluding negative glitches & `rev_adj_flg = 'Y'` |
| `v_daily_region_revenue` | `VIEW` | 1,415 | Daily regional net revenue series for `ARIMA_PLUS` |

### 2.3 BigQuery ML Models (`gdp-event-ywrenz.auraretail_ds`)
| Model ID | Model Type | Creation Time (UTC) |
|---|---|---|
| `churn_boosted_tree_v1` | `BOOSTED_TREE_CLASSIFIER` | `2026-12-11 20:01:19` |
| `revenue_arima_plus_v1` | `ARIMA_PLUS` | `2026-12-11 20:21:12` |

---

## 3. Stage-by-Stage Execution Summary

### Stage 3 — BigQuery Data Canvas (Visual Discovery)
- Joined `customers` and `orders` on `customer_id` in BigQuery Studio Data Canvas.
- Aggregated order counts, clean net revenue (`net_amount_usd > 0 AND rev_adj_flg = 'N'`), and churn rate by `region` and `cust_tier_cd`, and visualized regional revenue vs. churn rate.

### Stage 4 — Python / Pandas EDA & Marketing CSV Merge *(Colab Enterprise Session)*
- Audited missing values, `78` negative net order amounts, and extreme outliers (`> $3,000`).
- Quantified target class imbalance: **80.7% retained** vs. **19.3% churned**.
- Left-merged `data/sample_marketing_campaigns.csv` (`last_campaign_id = campaign_id`) and generated three Seaborn charts (churn rate by `cust_tier_cd`, cleaned order value distribution, and churn rate by marketing campaign channel).

### Stage 5 — BigQuery DataFrames 2.0 (`bigframes`) Zero-Copy ML *(Colab Enterprise Session)*
- Loaded `gdp-event-ywrenz:auraretail_ds.v_customer_churn_features` with `allow_large_results = False`.
- Engineered `tickets_per_order` and `cart_to_checkout_ratio` server-side in BigQuery.
- Built and evaluated a `bigframes.ml` `Pipeline` (`ColumnTransformer` with `StandardScaler` + `OneHotEncoder`, and `XGBClassifier` with `auto_class_weights=True`) on an 80/20 split.

---

## 4. BigQuery ML Evaluation, Explainability & Revenue Forecast (Verified in BigQuery)

### 4.1 `churn_boosted_tree_v1` Evaluation (`ML.EVALUATE`)
| Precision | Recall | Accuracy | F1 Score | Log Loss | ROC-AUC |
|---:|---:|---:|---:|---:|---:|
| 0.5992 | 0.7512 | 0.8490 | 0.6667 | 0.3926 | 0.8832 |

### 4.2 Top 10 Global Feature Attributions (`ML.GLOBAL_EXPLAIN`)
| Rank | Feature | Attribution |
|---:|---|---:|
| 1 | `recency_days` | 0.5316 |
| 2 | `escalated_tickets` | 0.1334 |
| 3 | `net_lifetime_spend_usd` | 0.1008 |
| 4 | `return_rate` | 0.0896 |
| 5 | `web_events_90d` | 0.0818 |
| 6 | `avg_resolution_hours` | 0.0370 |
| 7 | `avg_csat_score` | 0.0348 |
| 8 | `avg_session_sec_90d` | 0.0272 |
| 9 | `tenure_days` | 0.0199 |
| 10 | `avg_order_value_usd` | 0.0195 |

### 4.3 High-Spend Retention Queue (`ML.EXPLAIN_PREDICT`, `net_lifetime_spend_usd >= 1000`) *(Colab Enterprise Session)*
- Escalated support tickets (`escalated_tickets`, contributing up to `+0.9022` probability attribution), `recency_days`, and low `avg_csat_score` were the dominant local drivers among top-risk high-spend customers.
- Top 5 highest-risk high-spend customers identified:
  1. `CUST-001283` — **93.42%** churn probability (`escalated_tickets`: `+0.8162`, `recency_days`: `+0.2703`)
  2. `CUST-002672` — **93.27%** churn probability
  3. `CUST-000478` — **93.27%** churn probability
  4. `CUST-000244` — **92.31%** churn probability
  5. `CUST-000069` — **92.10%** churn probability

### 4.4 30-Day Regional Revenue Forecast (`revenue_arima_plus_v1` via `ML.FORECAST`)
Aggregated across the 30-day forecast horizon (`confidence_level = 0.95`):

| Region | Forecast Days | Projected 30-Day Revenue (USD) | Lower 95% Total (USD) | Upper 95% Total (USD) |
|---|---:|---:|---:|---:|
| `North America` | 30 | $202,567.63 | $114,958.26 | $290,177.01 |
| `Europe` | 30 | $125,381.48 | $36,833.02 | $213,929.95 |
| `APAC` | 30 | $84,781.05 | $13,962.41 | $155,599.69 |
| `LATAM` | 30 | $35,642.16 | -$7,215.72 | $78,500.05 |

---

## 5. Behavioral Customer Segmentation *(Colab Enterprise Session)*

When `DataprocSparkSession` encountered end-user permission limits in the Colab Enterprise runtime, the Data Science Agent executed the equivalent **StandardScaler → PCA (k=3) → K-Means (k=4, seed=42)** pipeline in `scikit-learn` / `pandas` across all 5,000 customers:

| Segment | Customer Count | Avg Lifetime Spend (USD) | Avg Recency (Days) | Avg Return Rate | Churn Rate (%) | Persona |
|---:|---:|---:|---:|---:|---:|---|
| 0 | 3,001 | $562.61 | 109.7 | 4.51% | 16.73% | **Core / Low-Risk Buyers** |
| 1 | 473 | $588.56 | 136.1 | 7.40% | 55.39% | **Slipping Moderate Spenders** |
| 2 | 1,121 | $2,921.52 | 21.1 | 8.34% | 2.14% | **VIP / Active Power-Buyers** |
| 3 | 405 | $194.90 | 138.1 | 67.79% | 43.70% | **High-Return / Low-Value** |

---

## 6. Stage 8 — Semantic Gap Audit (Verified in BigQuery)

Querying `gdp-event-ywrenz.auraretail_ds.INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` confirmed missing metadata on business-critical columns:

| Table / View | Column Name | Data Type | Column Description |
|---|---|---|---|
| `customers` | `chnl_src_id` | `INT64` | `MISSING SEMANTIC DESCRIPTION` |
| `customers` | `cust_tier_cd` | `INT64` | `MISSING SEMANTIC DESCRIPTION` |
| `orders` | `net_amount_usd` | `FLOAT64` | `MISSING SEMANTIC DESCRIPTION` |
| `orders` | `rev_adj_flg` | `STRING` | `MISSING SEMANTIC DESCRIPTION` |
| `v_customer_churn_features` | `chnl_src_id` | `STRING` | `MISSING SEMANTIC DESCRIPTION` |
| `v_customer_churn_features` | `cust_tier_cd` | `STRING` | `MISSING SEMANTIC DESCRIPTION` |

**Why this matters (Bridge to Project 2):** Without curated catalog descriptions and Context Sets, an agent cannot reliably know whether `cust_tier_cd = 1` or `3` represents Enterprise VIP, whether `rev_adj_flg` must be filtered out for net revenue, or what exceptions exist in unstructured documents such as `refund_policy.pdf`.

---

## 7. Recommended Business Actions & Next Steps

1. **Escalation-Driven Retention Outreach:** Prioritize immediate support resolution and outreach for the top 15 high-spend at-risk customers (`CUST-001283`, `CUST-002672`, `CUST-000478`, `CUST-000244`, `CUST-000069`, etc.) and run win-back campaigns for **Segment 1 (Slipping Moderate Spenders, 55.39% churn)** while protecting **Segment 2 (VIPs, $2,921.52 avg LTV)**.
2. **Regional Revenue Planning:** Use the 30-day `ARIMA_PLUS` forecast intervals (`$202.57k` NA, `$125.38k` Europe, `$84.78k` APAC, `$35.64k` LATAM) for short-term revenue targets and marketing budget allocation.
3. **Continue to Project 2 or Clean Up:** Keep `gdp-event-ywrenz.auraretail_ds` if proceeding directly to **Project 2 (`project-02-knowledge-catalog-semantics`)**, or run `./infra/99_cleanup.sh` and shut down any active Colab Enterprise runtimes when finished.
