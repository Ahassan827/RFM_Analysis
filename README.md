# RFM_Analysis


# 📊 RFM Customer Segmentation Analysis — Online Retail II
### (SQL Server End-to-End Pipeline — Data Cleaning → RFM → Power BI)

A complete analysis of customer purchasing behavior using the RFM
(Recency, Frequency, Monetary) methodology, built **entirely inside
SQL Server** — from raw data cleaning all the way to the final table
ready to connect to Power BI. No other tool is used anywhere in the
pipeline.

---

## 1) Business Questions

1. *Who are our actually most valuable customers?* (not just the ones who historically spent the most, but the ones still coming back and buying consistently)
2. *How much of our revenue depends on a small number of customers?* (Concentration Risk)
3. *Which once-important customers have started to drift away?* (so we can intervene before losing them for good)
4. *Which customers are consuming marketing budget without a return that justifies it?*
5. *Do new customers turn into repeat customers, or do they buy once and disappear?*


---

## 2) Data Cleaning — Business Logic

Raw data: *1,067,371 rows*. Six sequential cleaning steps were applied
entirely inside SQL Server (RFM_SQL_Server_Master.sql — PART 1), each
step saved as a separate staging table so row counts can be verified
after every step:

| # | Step (staging table name) | Business Reason |
|---|---|---|
| 1 | Step1_NoDuplicates | Remove fully duplicated rows |
| 2 | Step2_HasCustomer | Remove rows with missing Customer ID (RFM cannot be computed without one) |
| 3 | Step3_RealProducts | Remove non-product stock codes (POST, DOT, ADJUST, GIFT...) — these are shipping fees / manual adjustments, not real sales |
| 4 | Step4_NotCancelled | Remove cancelled invoices (Invoice starts with C) — these are returns, not sales |
| 5 | Step5_ValidQtyPrice | Remove Quantity ≤ 0 and Price < 0 only (Price = 0 is kept — it could be a genuine free item) |
| 6 | Clean_Data (final table) | Remove invoices where *every* line has Price = 0 (a fully-free invoice is not a real sale) |

> 💡 *Key rule learned during cleaning:* handling Price = 0 requires
> careful distinction. The deciding factor: does the invoice contain
> *any* paid line? If yes, the free line is genuine and is kept. If
> the *entire* invoice is free, it isn't a real sale and is excluded
> entirely.

### Final Result (dbo.Clean_Data)
- *776,633 clean rows*
- *5,852 unique customers*
- *36,594 unique invoices*
- Date range: 2009-12-01 to 2011-12-09

---

## 4) Results (Segment Summary) — Straight from dbo.RFM_Final

| Segment | Customers | % of Customers | Total Revenue | % of Revenue | Avg Recency (days) | Avg Monetary |
|---|---|---|---|---|---|---|
| *Champions* | 1,560 | 26.66% | £12,199,360.59 | *71.47%* | 20 | £7,820.10 |
| *Loyal Customers* | 996 | 17.02% | £2,207,473.38 | 12.93% | 71 | £2,216.34 |
| *Cannot Lose Them* | 446 | 7.62% | £1,394,271.09 | 8.17% | 351 | £3,126.17 |
| *At Risk* | 526 | 8.99% | £442,733.03 | 2.59% | 390 | £841.70 |
| *Lost* | 1,370 | 23.41% | £381,504.82 | 2.24% | 462 | £278.47 |
| *Need Attention* | 280 | 4.78% | £237,430.88 | 1.39% | 110 | £847.97 |
| *New / Promising* | 359 | 6.13% | £108,022.10 | 0.63% | 28 | £300.90 |
| *About to Sleep* | 315 | 5.38% | £97,786.83 | 0.57% | 107 | £310.43 |
| *Total* | *5,852* | 100% | *£17,068,582.72* | 100% | — | — |

---

## 5) Key Insights

### 🔹 5.1 A Clear Pareto Principle
The *Champions* segment represents just *26.66%* of customers, yet
it accounts for *71.47%* of total revenue. The remaining 7 segments
combined (73% of customers) generate only 28.5% of revenue.

### 🔹 5.2 The Gap Between Champions and Lost
- Average value of a *Champion customer = £7,820*
- Average value of a *Lost customer = £278*
- One Champion customer is worth roughly *28 Lost customers*

### 🔹 5.3 "Cannot Lose Them" = A Ticking Time Bomb
446 customers with a historical value of £1.39 million (8.17% of total
revenue), but their average last purchase was *351 days ago* — almost
a full year. These were high-value VIP customers who have been
gradually drifting away.

### 🔹 5.4 "At Risk" Is Larger Than Expected
526 customers (8.99%) with an average Recency of 390 days, still
carrying a reasonable average value (£841.70 per customer) — this is a
medium-risk segment that deserves an organized win-back campaign before
fully drifting into Lost.

### 🔹 5.5 "New/Promising" Has a Narrow Time Window
359 customers with an average Recency of just 28 days, but a low
average Monetary value (£300.90). These are new customers still in
their first experience, and need a fast "second purchase" campaign
before they drift into "About to Sleep" (whose average Recency is
already 107 days).

### 🔹 5.6 Lost Is Large in Number but Weak in Impact
23.41% of customers but only 2.24% of revenue — this segment doesn't
justify a large marketing budget; a single cheap campaign, or exclusion
from active marketing altogether, is enough.




---

## 6) Recommendations

| Segment | Priority | Suggested Action |
|---|---|---|
| *Champions* | 🔴 Very High | VIP program, early product access, dedicated account manager — no discounts needed |
| *Cannot Lose Them* | 🔴 Urgent | Direct personal outreach within two weeks, a strong win-back offer |
| *Loyal Customers* | 🟠 Medium-High | Loyalty points program, upsell/cross-sell offers |
| *At Risk* | 🟠 High | Organized win-back campaign before they drift into Lost |
| *New / Promising* | 🟠 Urgent (time-sensitive) | "Second purchase" campaign within the first 45–60 days |
| *About to Sleep / Need Attention* | 🟡 Medium | Reminder email + a small discount |
| *Lost* | 🟢 Low | One cheap "we miss you" campaign, or exclude entirely from active marketing |

### The Most Important Strategic Decision
Shift marketing budget away from "trying to win back Lost customers"
(low return) and toward *protecting Champions* and **rescuing Cannot
Lose Them and At Risk** — these are the segments that actually move the
revenue needle.

---

## 7) Technical (SQL Server Only)


online_retail_II.csv (raw data)
        │
        ▼
┌────────────────────────────────────┐
│   SQL Server                          │
│   PART 1: Cleaning (Step1 → Clean_Data)│   ← RFM_SQL_Server_Master.sql
│   PART 2: RFM (RFM_Raw → RFM_Scores →  │
│            RFM_Final)                   │
│   PART 3: Reporting (Segment Summary,   │
│            Top 1%/10%, Champions...)    │
└──────────────────┬─────────────────┘
                    │
                    ▼
┌────────────────────────────────────┐
│   Power BI                            │
│   Direct connection to dbo.RFM_Final    │
│   Interactive dashboard                              │
└────────────────────────────────────┘

Monetary  = SUM(Quantity × Price)   -- multiplication, not a simple sum

## *Date Table & Modeling:* Built a standalone Date Table linked to the fact dataset to power time-based analytical metrics and dashboard slicers.
