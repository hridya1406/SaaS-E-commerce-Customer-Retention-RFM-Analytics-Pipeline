# 🎯 Interview Preparation Guide: SaaS & E-commerce Customer Retention & RFM Analytics Pipeline

This guide is designed to help you confidently present and explain this project in data engineering, data analytics, and data science interviews—ranging from fundamental concepts to deep technical architecture.

---

## 1. ⚡ The 30-Second Elevator Pitch (Memorize This!)

> *"I built an end-to-end customer analytics pipeline processing 1M+ retail transactions from the UCI repository. The pipeline cleans transactional data with Python, ingests 780k+ records into a containerized PostgreSQL database in under 13 seconds using bulk COPY, and executes advanced SQL CTEs to generate Monthly Cohort Retention matrices and RFM Customer Segmentations. The output directly revealed that 22.8% of top-tier customers drive 68.8% (£11.95M) of total revenue, while identifying £1.62M in at-risk customer revenue for targeted re-engagement campaigns."*

---

## 2. 🏗️ The Project Architecture Explained Step-by-Step

When asked *"Walk me through your project architecture"*, follow this 5-step narrative:

```
[ Raw Data (~1.06M rows) ] 
       │
       ▼ (Python ETL - Pandas)
[ Cleaned & Deduplicated CSV (779,425 rows) ]
       │
       ▼ (PostgreSQL COPY command - 12.8s)
[ PostgreSQL Database (`online_retail_events` table) ]
       │
       ▼ (SQL CTEs & Window Functions)
[ Analytical Queries: Monthly Cohort Matrix & RFM Quintile Scoring ]
       │
       ▼ (Python Exporter & Verification)
[ Power BI CSV Views + 18-Point Automated Integrity Suite ]
```

---

## 3. 🧠 Core Concepts & Terminology (Basic to Advanced)

### Q1: What is a Cohort, and what is Cohort Retention Analysis?
- **Basic Definition:** A **Cohort** is a group of users who share a common characteristic over a time period—specifically, the month of their *first purchase*.
- **Cohort Retention:** Tracks what percentage of customers from each starting cohort return to make purchases in subsequent months (`Month 0`, `Month 1`, `Month 2`...).
- **Why it matters:** It tells us if customer retention is getting better or worse over time, helping measure customer lifetime value (LTV) and churn.

### Q2: What is RFM Segmentation?
- **Recency (R):** How recently did the customer purchase? (Lower days = better).
- **Frequency (F):** How often do they purchase? (Higher total unique invoices = better).
- **Monetary Value (M):** How much money have they spent? (Higher total spend = better).
- **Quintile Scoring (`NTILE(5)`):** Scores each customer from 1 (worst) to 5 (best) across R, F, and M relative to all other customers.

### Q3: What is a CTE (Common Table Expression), and why use it over subqueries?
- A **CTE** (`WITH cte_name AS (...)`) creates temporary named result sets within a SQL query.
- **Why use it:**
  1. **Readability & Maintainability:** Breaks down complex analytical logic (like multi-step cohort calculations) into clean, sequential modular blocks.
  2. **Reusability:** A single CTE can be referenced multiple times within the query.

### Q4: What are Window Functions (e.g., `NTILE`, `DATE_TRUNC`, `EXTRACT`)?
- Unlike standard aggregate functions (`SUM`, `COUNT`) which collapse multiple rows into a single row, **Window Functions** compute aggregate or ranking values across a set of rows while preserving individual row details.
- Example: `NTILE(5) OVER (ORDER BY monetary ASC)` divides all customers into 5 equal buckets (quintiles) based on spend.

---

## 4. 🛠️ Key Technical Details & How to Explain Them

| Interview Question | How to Answer |
| :--- | :--- |
| **"How did you clean the raw dataset?"** | *"I built a Python script using Pandas. I dropped missing `Customer ID` rows (~243k rows), filtered out cancellation invoices starting with 'C' (~18.7k rows), eliminated non-positive prices/quantities, standardized timestamps into ISO string format (`YYYY-MM-DD HH:MM:SS`), computed total purchase amounts, and dropped exact duplicate rows. This reduced the raw dataset from ~1.07M to 779,425 high-quality transaction events."* |
| **"How did you handle database performance?"** | *"Standard `pandas.to_sql` insert loops can take several minutes for ~800k rows. Instead, I used PostgreSQL's native `COPY` command via `psycopg2`, which bulk streams CSV data directly into the database. This cut ingestion time to just **12.8 seconds**. I also added indexes on `customer_id`, `invoice_date`, and `invoice_no` to speed up CTE aggregations."* |
| **"How did you write the Cohort Retention SQL query?"** | *"I wrote a 4-stage CTE in PostgreSQL:*<br>1. `customer_first_purchase`: Finds the min `invoice_date` per customer truncated to month (`cohort_month`).<br>2. `customer_monthly_activity`: Finds all active purchase months per customer and calculates `month_number = (active_year - cohort_year)*12 + (active_month - cohort_month)`.<br>3. `cohort_size`: Counts total unique customers in Month 0 per cohort.<br>4. `cohort_retention`: Calculates active customers and `retention_percentage = (active / total) * 100` for each cohort month index."* |
| **"How did you write the RFM SQL query?"** | *"1. Calculated Recency (`max_date - last_purchase`), Frequency (`COUNT(DISTINCT invoice_no)`), and Monetary (`SUM(total_amount)`).<br>2. Used `NTILE(5) OVER (...)` window functions to score R, F, M from 1 to 5.<br>3. Used `CASE WHEN` conditional statements to categorize users into business segments (`Champions`, `Loyal Customers`, `At Risk`, `Lost`)."* |
| **"How did you ensure data quality?"** | *"I wrote an automated 18-point Python verification script (`verify_pipeline.py`) checking file existence, database vs CSV row count equality (779,425), null constraint enforcement, Month 0 retention equaling 100%, and RFM score bounds [1,5]."* |

---

## 5. 📊 Core Business Numbers to Memorize

If asked *"What insights did your pipeline generate?"*, state these numbers confidently:

1. **Total Dataset:** 1,067,371 raw records → **779,425 clean records**, **5,878 distinct customers**, **£17,374,804.25 total revenue**.
2. **The 80/20 Rule in Action:**
   - **Champions (Score 4-5):** Make up **22.8% of customers (1,343)** but drive **68.8% (£11.95M)** of total revenue!
   - Top 2 segments (**Champions + Loyal Customers**) generate **83.1%** of overall business revenue.
3. **Revenue at Risk:**
   - **833 high-value customers** fall into the **At Risk** segment (average recency of 308 days since last purchase), representing **£1.62M in potential lost revenue**. Re-engaging even 10% of them recovers £160k+.

---

## 💡 Quick Tips for Interview Success
1. **Be Structured:** Use the **STAR method** (Situation, Task, Action, Result) when asked to discuss a project.
2. **Be Ready to Whiteboard:** Practice drawing the 5-step flow on a whiteboard or screen share.
3. **Highlight Optimization:** Mentioning how you optimized database ingestion from minutes down to 12.8s demonstrates strong engineering awareness.
