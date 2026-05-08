# Olist Brazilian E-Commerce: Sales Dashboard

## Background & Overview

This project analyzes ~100,000 orders from Olist, a Brazilian e-commerce platform, across 2016–2018. The analysis focuses on **sales performance, customer behavior, and revenue trends** to help Olist's Sales & Marketing leadership make data-driven decisions.

### Dataset

| Attribute | Detail |
|-----------|--------|
| Source | [Olist Brazilian E-Commerce (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) |
| License | CC BY-NC-SA 4.0 |
| Tables | 9 interconnected tables |
| Orders | 99,441 total (96,478 delivered) |
| Customers | 93,358 unique |
| Date Range | September 2016 – October 2018 |
| Repeat Customer Rate | 3.00% (2,801 repeat buyers) |

### Technical Stack

**PostgreSQL → Python ETL → Power BI Desktop**

- **PostgreSQL** (port 5433): Star schema data warehouse with fact/dimension tables
- **Python**: ETL scripts for data loading, cleaning, and KPI generation
- **Power BI**: Multi-page dashboard with drill-through and DAX measures

### Stakeholder Audience

This dashboard supports two key stakeholder groups:

| Audience | Needs | Dashboard Implication |
|----------|-------|----------------------|
| Sales & Marketing Leadership | Revenue trends, customer retention, growth opportunities | KPI callouts, trend lines, minimal detail |
| Category Managers | Product performance, customer satisfaction, pricing | Category breakdowns, review scores, AOV by segment |

### Business Questions Answered

1. How is revenue trending, and which categories drive it?
2. How loyal are our customers, and which segments are most valuable?
3. Which product categories have the highest satisfaction scores?
4. What is the sales mix by category over time?
5. Where are the biggest market opportunities by geography?

---

## Data Structure Overview

### Star Schema Data Model

The data is modeled in a star schema, optimized for sales analysis:

```
                 ┌─────────────────┐
                 │  dim_date       │
                 │  date_key PK    │
                 │  year, quarter  │
                 │  month, week    │
                 └────────┬────────┘
                          │
┌──────────────┐    ┌────────▼────────┐    ┌──────────────┐
│ dim_customer │    │  fact_orders    │    │ dim_product  │
│ customer_id  ◄────┤  order_id PK   ├────► product_id   │
│ state, region│    │  customer_id FK │    │ category_en  │
└──────────────┘    │  product_id FK  │    │ weight_g     │
                     │  date_key FK    │    └──────────────┘
                     │  revenue        │
                     │  review_score   │
                     │  is_repeat_cust │
                     └─────────────────┘
```

### Tables for Sales Analysis

| Table | Role | Key Columns |
|-------|------|-------------|
| `fact_orders` | Central fact table | order_id, revenue, review_score, is_repeat_customer |
| `dim_date` | Time dimension | date_key, year, quarter, year_month, month |
| `dim_product` | Product dimension | product_id, category_en, weight_g, dimensions |
| `dim_customer` | Customer dimension | customer_id, customer_unique_id, customer_state |

### Data Pipeline

```
CSV Files → load_data_v2.py → Raw Tables
                       ↓
            phase2_cleaning_eda.py → Cleaned Data + Issues Log
                       ↓
            phase3_starschema.py → Star Schema Views
                       ↓
            phase4_kpis.py → KPI Views (revenue, customer metrics, sales mix)
                       ↓
            phase6_advanced.py → RFM Segmentation + Cohort Analysis
                       ↓
            Power BI → Sales Dashboard (3 pages)
```

### Data Quality & Cleaning

| Issue | Impact | Resolution |
|-------|--------|-------------|
| Portuguese category names | Confusing for stakeholders | JOINed to `category_translation` table |
| Initial repeat customer rate = 0% | Incorrect calculation | Fixed using `customer_unique_id` |
| ~3,000 geolocation duplicates | Inaccurate mapping | Created `geo_deduped` view |

---

## Executive Summary

### Key Metrics

| Metric | Value | Business Meaning |
|--------|-------|------------------|
| **Total Revenue** | $13,168,332.11 | Baseline for growth calculations |
| **Total Orders** | 95,832 (delivered) | Volume indicator |
| **Average Order Value (AOV)** | $137.41 | Typical transaction size |
| **Average Review Score** | 4.08 / 5.00 | Customer satisfaction indicator |
| **Repeat Customer Rate** | 3.00% | Massive retention opportunity |
| **Top State (Customers)** | SP: 41,746 (42%) | Market concentration |

### Monthly Revenue Trend (Last 6 Months)

| Month | Orders | Revenue | AOV |
|-------|---------|----------|------|
| 2018-08 | 6,351 | $838,650.76 | $132.05 |
| 2018-07 | 6,159 | $869,842.48 | $141.23 |
| 2018-06 | 6,099 | $856,909.79 | $140.50 |
| 2018-05 | 6,749 | $978,065.68 | $144.92 |
| 2018-04 | 6,798 | $975,779.41 | $143.54 |
| 2018-03 | 7,003 | $956,923.96 | $136.64 |

**Trend:** Revenue stable around $950k/month, seasonal Q4 spikes visible.

---

## North Star Metrics

| North Star | Value | Stakeholder Team | Levers They Can Pull |
|------------|-------|------------------|----------------------|
| **Total Revenue** ($13.17M) | Primary KPI | Sales & Marketing | Pricing strategy, promotions, budget allocation |
| **Order Volume** (95,832) | Demand indicator | Marketing | Campaign strategy, customer acquisition |
| **AOV** ($137.41) | Price health | Product | Pricing, product bundling |

### Key Dimensions for Slicing

| Dimension | Why It Matters | Team Responsible |
|-----------|----------------|----------|
| **Product Category** | Revenue driver, satisfaction | Product Team |
| **Customer State** | Market opportunity, geographic trends | Marketing + Sales |
| **Time** (Month/Quarter) | Trend analysis, seasonality | All teams |

### Decomposing Revenue: Revenue = Order Volume × AOV

When revenue dips, ask:
- **Did customers buy *less often*?** → Order volume declined (Marketing issue)
- **Did customers pay *less per purchase*?** → AOV declined (Pricing/Product issue)

**Finding:** 3% repeat customer rate is the primary driver of stagnant order volume — a Marketing team lever.

---

## Insights Deep Dive

### Sales Mix: Revenue Distribution Over Time

**Absolute View (Line Chart):** Total revenue by category over time — shows magnitude and trends.

**Mix View (Area Chart as % of Total):** Each category's share of total revenue — shows whether a dip was concentrated in one category or spread evenly.

**Finding:** Combining both views reveals that revenue dips are often category-specific rather than macro trends.

**Top Categories by Revenue (Recent Month):**
| Category | Revenue | % of Total |
|----------|----------|--------------|
| health_beauty | $119,391.01 | 14.24% |
| watches_gifts | $69,767.06 | 8.32% |
| bed_bath_table | $60,891.09 | 7.26% |
| housewares | $58,763.36 | 7.01% |
| sports_leisure | $50,897.11 | 6.07% |

---

### Product & Category Performance

#### Top Categories by Review Score (min 100 orders)

| Category | Avg Review | Orders |
|----------|-----------|---------|
| books_general_interest | 4.45 | 549 |
| books_technical | 4.37 | 266 |
| food_drink | 4.32 | 279 |
| luggage_accessories | 4.32 | 1,088 |
| fashion_shoes | 4.23 | 261 |

**Finding:** Books and food categories have highest satisfaction (4.3+ stars). Cross-selling to existing customers could boost overall review scores.

---

### Customer Segmentation (RFM Analysis)

Customers segmented by Recency (days since last order), Frequency (number of orders), and Monetary (total revenue).

| Segment | Customers | % of Total | Recommended Action |
|---------|-----------|-------------|---------------------|
| At Risk | 23,272 | 24.1% | Re-engagement campaign (email, discounts) |
| Loyal Customers | 19,276 | 20.0% | Loyalty rewards program |
| Recent Customers | 15,528 | 16.1% | Welcome series, onboarding |
| Champions | 15,338 | 15.9% | VIP program, referrals |
| Lost | 15,320 | 15.9% | Win-back (low priority) |
| Promising | 7,744 | 8.0% | Nurture to loyal |

**Finding:** 24.1% of customers are "At Risk" — targeted campaigns could prevent churn. Only 3% repeat rate suggests massive retention opportunity.

---

### Cohort Retention Analysis

Retention rates by month index (months since first purchase):

| Cohort Month | M0 | M1 | M2 | M3 | M4 | M5 | M6 |
|--------------|----|----|----|----|----|----|-----|
| 2017-01 | 100% | 0.3% | 0.3% | 0.1% | 0.4% | 0.1% | 0.4% |

**Average Retention:** M1: 0.5% | M6: 0.3%

**Finding:** Month-1 retention ~0.5% is extremely low, confirming the 3% repeat rate. Olist has a massive retention problem.

---

### Geographic Performance

#### Top 10 States by Customer Count

| State | Customers | % of Total |
|-------|-----------|-------------|
| SP (São Paulo) | 41,746 | 42% |
| RJ (Rio de Janeiro) | 12,852 | 13% |
| MG (Minas Gerais) | 11,635 | 12% |

#### Highest AOV by State (Premium Market Opportunity)

| State | AOV | Orders |
|-------|-----|---------|
| PB (Paraíba) | $266.61 | 517 |
| AC (Acre) | $244.69 | 80 |
| AP (Amapá) | $240.92 | 67 |

**Finding:** Premium markets (PB, AC, AP) show 2× AOV — untapped opportunity for targeted marketing.

---

## Recommendations

### Market Context & Background
*Insights that explain the "why" but can't be directly acted on:*

- Seasonal patterns: Q4 consistently shows revenue spikes
- Market concentration: SP/RJ/MG = 66% of customers (stable but vulnerable)
- Payment preference: 73.6% credit card, 19.0% boleto

### Areas for Further Investigation
*Observations that point to something worth exploring but need more data:*

- **Paraíba (PB)** has 2× AOV ($266.61) with only 517 orders — needs market research
- **Books categories** have 4.3+ star ratings but represent small revenue share — cross-sell potential unclear

### Actionable Recommendations

#### 1. Customer Retention Program (High Impact)

**Target:** "At Risk" segment (23,272 customers, 24.1% of base)

**Actions:**
- Personalized email campaigns with exclusive offers
- Loyalty points program for repeat purchases
- VIP tier for "Champions" (15.9%) with early access

**Expected Impact:**
- 3% → 8% repeat rate = ~4,700 additional orders/year
- Revenue Impact: ~$645,000 additional revenue (at $137 AOV)

---

#### 2. Leverage High-Satisfaction Categories (Medium Impact)

**Target:** `books_general_interest` (4.45 stars), `books_technical` (4.37 stars)

**Actions:**
- Cross-sell these categories to customers who haven't purchased them
- Promote high-review products in marketing campaigns

**Expected Impact:**
- Increase overall review scores from 4.08 to 4.15+
- Reduce return rates (satisfied customers return less)

---

#### 3. Expand in High-AOV Markets (Medium Impact)

**Target:** Paraíba (PB, $266.61 AOV), Acre (AC, $244.69 AOV)

**Actions:**
- Targeted marketing campaigns in these states
- Recruit local sellers to expand product selection

**Expected Impact:**
- If PB grows from 517 to 1,000 orders: +$129,000 revenue from one state

---

### Combined 1-Year Business Impact

| Initiative | Estimated Revenue Impact |
|------------|--------------------------|
| Customer Retention (3% → 8%) | ~$645,000 |
| Premium Market Expansion (PB, AC, AP) | ~$129,000+ |
| **Total Conservative Estimate** | **~$774,000+ (~6% growth)** |

---

## Technical Implementation

### SQL Scripts (`/sql/` folder)

| Script | Description |
|--------|-------------|
| `01_create_tables.sql` | Schema creation for all 9 tables |
| `load_data_v2.py` | Python ETL: creates tables and loads CSV data |
| `phase2_cleaning_eda.py` | Data quality fixes + EDA queries |
| `phase3_starschema.py` | Creates star schema views (fact + dimensions) |
| `phase4_kpis.py` | Creates KPI views (revenue, customer metrics, sales mix) |
| `phase6_advanced.py` | RFM segmentation + cohort retention analysis |

### Dashboard Pages

1. **Executive Overview** — Revenue, Orders, AOV, Review Score (KPI cards + trend lines)
2. **Customer Analysis** — RFM segments, cohort retention, repeat rate
3. **Product & Category** — Revenue by category, review scores, Sales Mix (absolute + % of total)

### Quick Start

#### Prerequisites
- PostgreSQL (running on port 5433)
- Python 3.x with `psycopg2-binary`
- Power BI Desktop (free)

#### Setup
```bash
# 1. Download dataset
kaggle datasets download -d olistbr/brazilian-ecommerce -p ./data --unzip

# 2. Set up database and star schema
python sql/load_data_v2.py
python sql/phase3_starschema.py
python sql/phase4_kpis.py
python sql/phase6_advanced.py

# 3. Connect Power BI
# Server: localhost:5433, Database: olist
# Import: fact_orders, dim_date, dim_product, dim_customer
```

---

## Interview Reference

### One-Sentence Project Summary
> "I built a sales dashboard for Olist using PostgreSQL and Power BI, finding that only 3% of customers return — representing $645k+ annual retention opportunity."

### 5 Numbers to Memorize
1. **Revenue**: $13.17M across 95,832 orders
2. **Problem**: Only 3% repeat customers, At-Risk segment = 24.1%
3. **Solution**: Retention campaigns, cross-sell high-satisfaction categories
4. **Tech Stack**: PostgreSQL → Python ETL → Power BI (Star Schema)
5. **Differentiator**: RFM segmentation + Cohort analysis + Sales Mix view

---

## Project Files

```
olist-sales-dashboard/
├── data/                          # CSV files (9 tables)
├── sql/                           # SQL + Python ETL scripts
├── logs/                          # Analysis and data quality logs
├── docs/                          # Dashboard guide + DASH framework
├── INTERVIEW_TALKING_POINTS.md
├── POLISH_CHECKLIST.md
└── README.md                      # This file
```

---

## Data Source

**Olist Brazilian E-Commerce Dataset**  
[Download from Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)  
Licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## Author

**Albar Pambagio**  
GitHub: [@albarpambagio](https://github.com/albarpambagio)  
Project: [olist-sales-dashboard](https://github.com/albarpambagio/olist-sales-dashboard)
