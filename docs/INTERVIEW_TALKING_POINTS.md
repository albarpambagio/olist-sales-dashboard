# Interview Talking Points - Olist Sales Dashboard#

## Table of Contents#
1. [Project Walkthrough](#project-walkthrough)
2. [Technical Decisions](#technical-decisions)
3. [Data Challenges](#data-challenges)
4. [Key Insights](#key-insights)
5. [Business Recommendations](#business-recommendations)
6. [What I'd Do Differently](#what-id-do-differently)
7. [Business Impact](#business-impact)
8. [Technical Deep-Dives](#technical-deep-dives)
9. [Behavioral Questions](#behavioral-questions)

---

## Project Walkthrough#

**Question: "Walk me through this project"**

**Answer Structure:** Business Question → Data Model → KPIs → Insights → Recommendations

**Script:**
> "This project analyzes ~100,000 orders from Olist, a Brazilian e-commerce platform, from 2016-2018. 
> 
> I started with a **business question**: 'How can Olist's Sales & Marketing leadership make data-driven decisions about revenue growth, customer retention, and product performance?'
> 
> I built a **star schema** in PostgreSQL with `fact_orders` at the center, surrounded by dimension tables (`dim_date`, `dim_product`, `dim_customer`). This optimized the data for slice-and-dice analysis in Power BI.
> 
> I defined **KPIs** like Revenue ($13.17M), AOV ($137.41), Repeat Customer Rate (3.00%), and Review Scores (4.08/5.00).
> 
> **Key findings**: Revenue is growing steadily, but only 3% of customers order more than once, and customer satisfaction varies dramatically by product category.
> 
> My **recommendations** focus on customer retention campaigns for the 'At Risk' segment (24.1% of base) and cross-selling high-satisfaction categories like books (4.45 stars)."

---

## Technical Decisions#

### "Why did you use a star schema?"#

**Key Points:**
- **Optimized for analytics**: Star schema separates facts (revenue, freight) from dimensions (time, product, customer)
- **Slice-and-dice capability**: Users can filter by any dimension independently
- **Power BI compatibility**: Maps directly to Power BI's dataset model, improving performance
- **Industry standard**: This is how BI teams actually structure data
- **Scalability**: Easy to add new dimensions (e.g., marketing channel) without rebuild

**Follow-up:** "In production, I'd consider slowly-changing dimensions (SCD) for tracking historical changes, but for this analysis, Type 1 (overwrite) was sufficient."

### "Why PostgreSQL over BigQuery/MySQL?"#

**Answer:**
- **Local control**: Can run offline, full control over database
- **Cost**: Free, no cloud costs
- **PostgreSQL-specific features**: GENERATE_SERIES for date spine, window functions (NTILE) for RFM scoring
- **Power BI connectivity**: Native PostgreSQL connector works seamlessly
- **Real-world relevance**: PostgreSQL is widely used in production environments

### "Why Python for data loading?"#

**Answer:**
- **Error handling**: Python's try/except better for debugging data loading issues
- **Flexibility**: Can add data validation, logging, notifications
- **Reusability**: Script can be parameterized for different environments
- **Automation ready**: Can be scheduled as a cron job or Airflow task

---

## Data Challenges#

### "What was the hardest data challenge?"#

**Challenge 1: Portuguese Category Names**
> "Product categories were in Portuguese. I had to JOIN to a translation table, but some categories were missing translations. I used COALESCE to default to 'unknown' and documented this in my data quality log."

**Challenge 2: Repeat Customer Identification**
> "Initially, I used `customer_id` to count repeat customers, but realized `customer_id` is per-order, not per-person. I had to use `customer_unique_id` from the customers table to properly identify repeat buyers. This fixed the repeat rate from an impossible 0% to a realistic 3%."

**Challenge 3: Sales Mix Analysis**
> "I needed to show both absolute revenue by category AND each category's % of total over time. I created `kpi_sales_mix` view that calculates both in one query using CTEs — this powers the Sales Mix view in Power BI (line chart + area chart as % of total)."

---

## Key Insights#

### "What did you find? (Memorize These Numbers)"#

| Insight | Value | Business Meaning |
|---------|-------|------------------|
| Total Revenue | $13.17M | Baseline for growth calculations |
| Avg Order Value | $137.41 | Typical transaction size |
| Repeat Customer Rate | 3.00% | Massive retention opportunity |
| Avg Review Score | 4.08/5.00 | Generally satisfied customers |
| Top State (Customers) | SP: 41,746 (42%) | Market concentration |
| Highest AOV State | PB: $266.61 | Premium market opportunity |
| Best Review Category | books_general_interest: 4.45 | Customer satisfaction leader |

### "Tell me something surprising you found"#

> "The most surprising finding was the 3% repeat customer rate. With 96,478 total customers but only 2,801 repeat buyers, this suggests Olist is great at acquisition but struggling with retention. If they could increase repeat rate to 10%, that's thousands of additional orders without spending on acquisition."

> "Another surprise: Paraíba (PB) has the highest AOV at $266.61 (2× average), but only 517 orders. This suggests an untapped premium market — maybe Olist should expand marketing there."

---

## Business Recommendations#

### "What recommendations did you make?"#

1. **Customer Retention Program** (High Impact)
   - Target: "At Risk" segment (23,272 customers, 24.1% of base)
   - Action: Personalized email campaigns with exclusive offers
   - Expected Impact: 3% → 8% repeat rate = ~4,700 additional orders = +$645,000 revenue

2. **Leverage High-Satisfaction Categories** (Medium Impact)
   - Target: books_general_interest (4.45 stars), books_technical (4.37 stars)
   - Action: Cross-sell these categories to customers who haven't purchased them
   - Expected Impact: Increase review scores from 4.08 to 4.15+

3. **Expand in High-AOV Markets** (Medium Impact)
   - Target: Paraíba (PB, $266.61 AOV), Acre (AC, $244.69 AOV)
   - Action: Targeted marketing, seller recruitment in these states
   - Expected Impact: If PB grows to 1,000 orders: +$129,000 revenue

### "How would you prioritize these recommendations?"#

> "I'd start with customer retention because:
> 1. It's cheaper to retain than acquire (5× cheaper according to Bain)
> 2. The data shows a clear 'At Risk' segment — we know who to target
> 3. Quick wins: email campaigns can launch in weeks
> 
> Then tackle premium market expansion because the AOV is 2× average — high ROI potential."

---

## What I'd Do Differently#

### "What would you do differently if you could redo this?"#

**1. Add Forecasting**
> "With 2 years of monthly data, I could build a time series forecast (ARIMA or Prophet) to predict next quarter's revenue. This would add 'future-looking' value to the dashboard."

**2. Seller RFM Instead of Just Customer RFM**
> "I segmented customers by RFM, but sellers also need segmentation. A 'reliable high-volume seller' segment would help Olist's ops team prioritize seller relationships."

**3. Add Marketing Channel Data**
> "The dataset lacks acquisition channel info. In reality, I'd want to know: did this customer come from Facebook ads, Google, or organic? This would help calculate CAC and LTV by channel."

**4. Use dbt for Data Transformations**
> "Instead of raw SQL views, I'd use dbt (data build tool) for version-controlled, tested, documented data transformations. It's becoming the industry standard for analytics engineering."

---

## Business Impact#

### "What do these recommendations mean for the business?"#

**Customer Retention (3% → 8%)**
- Current: 2,801 repeat customers
- Target: ~7,500 repeat customers
- Impact: +4,700 orders/year (assuming 2 orders/year per repeat customer)
- Revenue Impact: ~$645,000 additional revenue (at $137 AOV)

**Premium Market Expansion**
- Current: 517 orders in PB at $266 AOV
- If PB grows to 1,000 orders (similar to other states)
- Impact: +$129,000 revenue from one state

**Combined 1-Year Impact:**
> "Conservatively, these initiatives could drive $774,000+ in additional revenue, which is ~6% growth on the $13.17M baseline — significant for a mature e-commerce platform."

---

## Technical Deep-Dives#

### "Explain your RFM segmentation logic"#

> "RFM stands for Recency, Frequency, Monetary value — a customer segmentation technique:
> 
> - **Recency**: Days since last order (lower = better)
> - **Frequency**: Number of orders (higher = better)  
> - **Monetary**: Total revenue from customer (higher = better)
> 
> I used PostgreSQL's NTILE(5) function to assign 1-5 scores for each dimension, then:
> - Champions: R≥4 AND F≥4 (recent, frequent buyers)
> - Loyal: R≥3 AND F≥3 (solid customers)
> - At Risk: R≤2 AND F≥3 (used to buy, haven't recently)
> - Lost: R≤2 AND F≤2 (inactive, low-value)
> 
> This creates actionable segments — you don't market to 'Lost' the same way as 'Champions'."

### "How did you calculate Sales Mix?"#

> "Sales Mix shows the distribution of revenue across product categories over time:
> 
> 1. **Absolute view (line chart)**: Total revenue by category over time — shows magnitude and trends
> 2. **Mix view (area chart as % of total)**: Each category's share of total revenue — shows whether a dip was concentrated in one category or spread evenly
> 
> I created `kpi_sales_mix` view using CTEs to calculate both absolute revenue AND % of total by category by month. This reveals whether revenue dips are category-specific (e.g., a single product line underperforming) rather than macro trends."

---

## Behavioral Questions#

### "Tell me about a time you had to explain technical findings to non-technical stakeholders"#

> "For this project, I structured the README as a stakeholder report, not a technical document. Instead of saying 'I used NTILE window functions for RFM scoring', I say 'I identified 5 customer segments, with Champions (15.9%) being our most valuable and At-Risk (24.1%) needing re-engagement.'
> 
> I also included 'Business Narrative' for each dashboard page — one-sentence summaries of 'so what?' for each visualization. This forces me to translate charts into decisions."

### "How do you ensure data quality?"#

> "I built a data quality checklist using the CLEAN framework:
> 1. **Conceptualize**: Understand grain (1 row = 1 order item), key metrics, dimensions
> 2. **Locate**: Find solvable issues (Portuguese categories, geolocation duplicates)
> 3. **Evaluate**: Document unsolvable issues (missing translations, outliers)
> 4. **Augment**: Add calculated fields (is_late, is_repeat_customer)
> 5. **Note**: Log everything in `logs/phase2_cleaning_eda.log.md`"

### "How do you prioritize which features to build?"#

> "I use the 80/20 rule: 20% of features deliver 80% of value. For this dashboard:
> - **Must-have**: Revenue KPI, Customer RFM, Sales Mix (answers core business questions)
> - **Should-have**: Cohort retention, seller metrics (differentiates from basic dashboards)
> - **Nice-to-have**: Forecasting, marketing channel data (would need additional data)
> 
> I built must-haves first (Phases 1-4), then added differentiators (Phase 5-6)."

---

## Quick Reference Card#

**Memorize These 5 Things:**

1. **Revenue**: $13.17M across 95,832 orders
2. **Problem**: Only 3% repeat customers, At-Risk segment = 24.1%
3. **Solution**: Retention campaigns, cross-sell high-satisfaction categories
4. **Tech Stack**: PostgreSQL → Python ETL → Power BI (Star Schema + Sales Mix)
5. **Differentiator**: RFM segmentation + Cohort analysis + Sales Mix view

**One-Sentence Project Summary:**
> "I built a sales dashboard for Olist using PostgreSQL and Power BI, finding that only 3% of customers return — representing $645k+ annual retention opportunity."

---

*File created for interview preparation. Review before your interview!*
