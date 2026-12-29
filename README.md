# Customer LTV Segmentation Engine
### RFM Analysis · BCG Matrix Framework · Python · SQL · Excel · Power BI

> *"19% of customers drive 55.8% of total revenue. 203 customers represent £370,799 in revenue at risk. This project identifies who they are — and what to do about it."*

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Business Problem](#business-problem)
3. [Dataset](#dataset)
4. [Methodology](#methodology)
5. [Key Findings](#key-findings)
6. [BCG Matrix Framing](#bcg-matrix-framing)
7. [Tech Stack & File Structure](#tech-stack--file-structure)
8. [How to Run](#how-to-run)
9. [Modeling Decisions](#modeling-decisions)
10. [Dashboard](#dashboard)
11. [Related Project](#related-project)
12. [Author](#author)

---

## Project Overview

This project builds an **end-to-end Customer Lifetime Value (LTV) Segmentation Engine** on 390,000+ retail transactions using the RFM (Recency, Frequency, Monetary) framework. Customers are segmented into 6 strategic tiers, reframed through a **BCG Matrix lens**, and delivered as a board-ready analytics system across Python, SQL, Excel, and Power BI.

This is **Part 1 of a two-part customer analytics series.**
Part 2 → [Churn Forensics Report](https://github.com/fLeXnotOP/churn-forensics-analysis)

---

## Business Problem

Most businesses treat all customers the same — same marketing, same offers, same budget allocation. This is inefficient. A small group of customers drives the majority of revenue, while a large group of one-time buyers quietly churns without ever returning.

**This project answers three questions:**
- Which customers drive the most revenue — and which are we about to lose?
- How do we allocate retention budget strategically across customer tiers?
- What does a board-ready customer portfolio strategy look like?

---

## Dataset

| Property | Detail |
|---|---|
| Name | UCI Online Retail Dataset |
| Source | [Kaggle](https://www.kaggle.com/datasets/vijayuv/onlineretail) |
| Records | 541,909 transactions (390,000+ after cleaning) |
| Period | December 2010 – December 2011 |
| Geography | UK-dominated (91%), with 37 other countries |
| Unique Customers | 4,338 (after removing guest checkouts) |

---

## Methodology

### Step 1 — Exploratory Data Analysis (`01_eda.ipynb`)
- Structural checks, missing value analysis, duplicate detection
- Outlier investigation across Quantity, UnitPrice, Revenue
- Time-based pattern analysis revealing November 2011 seasonal peak
- Customer-level distribution confirming heavy right-skew and large one-time buyer base
- Geography split — UK dominance confirmed, single-pool analysis justified
- All cleaning decisions documented with business justification

### Step 2 — RFM Segmentation (`02_rfm_segmentation.py`)
- Calculated **Recency** (days since last purchase), **Frequency** (unique orders), **Monetary** (total spend) per customer
- Scored each dimension 1–5 using quantile-based binning (`qcut`) — chosen specifically because revenue distributions are right-skewed, making raw-value thresholds unreliable
- Assigned 6 business segments: Champion, Loyal, Potential Loyalist, New Customer, At Risk, Lost
- Mapped segments to **BCG quadrants** (Stars, Question Marks, Cash Cows, Dogs)
- Validated segment logic via average RFM profile per segment

### Step 3 — SQL Analysis (`queries.sql`)
- Structured `transactions` and `customer_rfm` tables in PostgreSQL
- 7 business queries covering revenue share, segment profiles, monthly trends, BCG rollup, At-Risk ranking, and one-time buyer confirmation
- All queries documented with business question + finding as comments

### Step 4 — Excel Workbook (`customer_ltv_analysis.xlsx`)
- **Sheet 1 — Executive Summary:** KPI table with benchmark thresholds and RAG status flags
- **Sheet 2 — BCG Matrix:** 2×2 strategic quadrant layout with segment mapping and recommended actions
- **Sheet 3 — At-Risk Tracker:** Top 50 At-Risk customers ranked by avg order value with conditional formatting and win-back budget cap formula
- **Sheet 4 — Retention Budget Model:** What-if ROI simulator with sensitivity analysis across recovery rate scenarios

### Step 5 — Power BI Dashboard (`customer_ltv_dashboard.pbix`)
- **Page 1 — Customer LTV Dashboard:** 4 KPI cards, revenue by segment bar chart, customer mix donut, monthly trend line chart, At-Risk customer table
- **Page 2 — BCG Strategic Overview:** Quadrant revenue cards, dual bar charts, full BCG breakdown table, strategic insights panel

---

## Key Findings

| Finding | Detail |
|---|---|
| **Pareto Concentration** | Champions (13.3% of customers) drive **55.8% of total revenue** — stronger than the typical 80/20 rule |
| **Revenue at Risk** | 203 At-Risk customers hold **£370,799** in lifetime value — avg £1,827 each, nearly equal to Loyal (£2,164) |
| **One-Time Buyer Problem** | 34.4% of all customers placed only 1 order — **64.1% of these have already churned** (180+ days inactive) |
| **Stars Dominance** | Champions + Loyal (29.9% of base) generate **73.3% of total revenue** |
| **Win-Back Opportunity** | At a conservative 30% recovery rate, a win-back campaign targeting 50% of At-Risk customers yields **~£54,585 net ROI** on £2,040 spend |
| **Seasonal Spike** | November 2011 revenue peaks at £672,361 for Champions alone — 94% above monthly average |
| **At-Risk Profile** | Average At-Risk customer bought **5.6 times** but hasn't purchased in **131 days** — strong past behavior, sudden disengagement |

---

## BCG Matrix Framing

RFM segments are mapped to the BCG Matrix framework to translate behavioral data into a strategic customer portfolio view:

| BCG Quadrant | RFM Segments | Customers | Revenue | Strategy |
|---|---|---|---|---|
| ⭐ Stars | Champion + Loyal | 1,299 (29.9%) | £6,515,836 (73.3%) | Invest to retain. Reward & upsell. |
| ❓ Question Marks | New Customer + Potential Loyalist | 1,331 (30.7%) | £1,054,999 (11.9%) | Nurture. Convert within 60 days. |
| 🐄 Cash Cows | At Risk | 203 (4.7%) | £370,799 (4.2%) | Win-back campaign — highest ROI target. |
| 🐕 Dogs | Lost | 1,505 (34.7%) | £945,575 (10.6%) | Minimal budget. Focus elsewhere. |

---

## Tech Stack & File Structure

```
customer-ltv-rfm-segmentation/
│
├── 01_eda.ipynb                    # Exploratory Data Analysis
├── 02_rfm_segmentation.py          # RFM scoring + segmentation + BCG mapping
│
├── schema.sql                      # PostgreSQL table definitions
├── queries.sql                     # 7 business queries with Q&A documentation
│
├── customer_ltv_analysis.xlsx      # Excel workbook (4 sheets)
├── customer_ltv_dashboard.pbix     # Power BI dashboard (2 pages)
├── customer_ltv_dashboard.pdf      # Power BI export (no Power BI needed to view)
│
├── cleaned_retail_data.csv         # Cleaned dataset (EDA output)
├── rfm_output.csv                  # RFM scores + segments (model output)
│
└── README.md
```

### Libraries Used

| Tool | Libraries / Version |
|---|---|
| Python | pandas, numpy, matplotlib, seaborn |
| SQL | PostgreSQL 15 |
| Excel | Microsoft Excel (pivot tables, conditional formatting, solver) |
| Power BI | Power BI Desktop (DAX measures, KPI visuals, conditional formatting) |

---

## How to Run

### Python
```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn openpyxl

# Run EDA notebook
jupyter notebook 01_eda.ipynb

# Run RFM segmentation
python 02_rfm_segmentation.py
```

### SQL
```bash
# Create database
createdb customer_analytics

# Run schema
psql -d customer_analytics -f schema.sql

# Import CSVs (in psql)
\copy transactions FROM 'cleaned_retail_data.csv' CSV HEADER
\copy customer_rfm FROM 'rfm_output.csv' CSV HEADER

# Run queries
psql -d customer_analytics -f queries.sql
```

### Excel
Open `customer_ltv_analysis.xlsx` directly — all formulas are pre-built and reference the Raw_Data sheet. To refresh with new data, paste updated query results into the Raw_Data sheet and all 4 sheets update automatically.

### Power BI
Open `customer_ltv_dashboard.pbix` in Power BI Desktop. If prompted to refresh data, point it to your local `cleaned_retail_data.csv` and `rfm_output.csv` files.

---

## Modeling Decisions

| Decision | Justification |
|---|---|
| **One-time buyers kept in model** | They naturally score low on Frequency and land in New Customer or Lost segments — excluding them would understate the win-back opportunity |
| **Single global customer pool** | EDA confirmed UK-dominance (91%) with <1% of customers spanning multiple countries — country-level segmentation adds complexity without meaningful insight |
| **Quantile-based scoring (qcut)** | Revenue and order distributions are heavily right-skewed with bulk/wholesale outliers — qcut ranks customers relative to each other, making it robust to extreme values |
| **180-day churn threshold** | Applied in Churn Forensics (Part 2) — justified by inter-purchase gap distribution showing 95th percentile gap of ~160 days |
| **Monetary = lifetime spend** | RFM Monetary uses total historical spend rather than average order value — captures full customer value for segmentation, AOV used separately for win-back budget decisions |

---

## Dashboard 

**Page 1 — Customer LTV Dashboard**
4 KPI cards · Revenue by Segment · Customer Mix Donut · Monthly Trend · At-Risk Tracker

**Page 2 — BCG Strategic Overview**
Quadrant Revenue Cards · Dual Bar Charts · Full BCG Breakdown Table · Strategic Insights

---

## Related Project

This project is **Part 1** of a two-part customer analytics series built on the same dataset:

| Project | Focus | Link |
|---|---|---|
| **Part 1 — Customer LTV Segmentation** | Who are our best customers? | You are here |
| **Part 2 — Churn Forensics Report** | Why are we losing them? | [churn-forensics-analysis](https://github.com/fLeXnotOP/churn-forensics-analysis) |

Together they answer the two most critical questions in customer analytics — segmentation tells you who to protect, forensics tells you who you've already lost and why.

---

## Author

**Kamran Ahmed**
[LinkedIn](https://www.linkedin.com/in/kamran-ahmed-siddiqui-078a2431a/) · [GitHub](https://github.com/siddiqui-kamran-ahmed)

---

*Dataset: UCI Online Retail Dataset via Kaggle | Analysis period: Dec 2010 – Dec 2011*
