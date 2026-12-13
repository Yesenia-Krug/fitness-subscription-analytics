# fitness-subscription-analytics

Analysis of **9,300 customers** and **64,979 transactions** (including **51,982 subscription transactions** totaling **$2,006,148** from **January 2024 through January 2026**) across Power BI and time-series modeling.

---

## Executive Summary

* **Subscription Cancellation Timing:** Churn concentrates heavily at **Month 3** (where retention drops **28.0 percentage points** from **78.0%** at Month 2 to **50.0%** at Month 3; among the **5,025** customers who churned before January 2026, median active subscription tenure is **3 months**).
* **12-Month Revenue Forecast:** Expected subscription revenue from **February 2026 through January 2027** is **$2,581,564** ($215,130/month average), with a **95% confidence interval** of **$2,191,978 to $2,971,149** under an additive exponential smoothing model (`ETS(A,A,A)`, seasonality = `12`, ignore last = `0`).
* **CAC Break-Even:** The **2024 cohort** ($501,537 Total CAC across 2,816 customers) reaches subscription-only break-even at **Month 7** (**$532,921** cumulative LTV), whereas the **2025 cohort** ($1,162,459 Total CAC across 6,484 customers) reaches **91.5%** recovery (**$1,063,636** cumulative LTV) by Month 12 without yet breaking even on subscriptions alone.

---

## 1. Customer Cohort Analysis: Subscription Cancellation Timing

### Key Findings

* **Sharpest Drop at Month 3:** Subscription retention is **100.0%** at acquisition (Month 0), **85.0%** at Month 1, and **78.0%** at Month 2 before falling to **50.0%** at Month 3 (**-28.0 percentage points**).
* **Churned Customer Tenure:** Out of 9,300 total customers, **5,025 customers (54.0%)** stopped subscribing prior to January 2026. For those churned customers, active subscription duration averages **3.1 months** with a **median of 3 months** (IQR: 1–3 months).
* **Long-Term Retention Tail:** Customers who make it past Month 3 retain much more gradually, reaching **35.7%** at Month 12 and **29.5%** at Month 24.

### Retention & Churn Milestone Table

| Cohort Tenure (`Month Offset`) | Eligible Customers | Active Customers | Retention Rate | Cumulative Churn |
| :--- | ---: | ---: | ---: | ---: |
| **Month 0** | 9,300 | 9,300 | 100.0% | 0.0% |
| **Month 1** | 9,300 | 7,904 | 85.0% | 15.0% |
| **Month 2** | 8,531 | 6,655 | 78.0% | 22.0% |
| **Month 3** | 7,813 | 3,907 | **50.0%** | **50.0%** |
| **Month 6** | 5,935 | 2,585 | 43.6% | 56.4% |
| **Month 12** | 3,174 | 1,134 | 35.7% | 64.3% |
| **Month 24** | 156 | 46 | 29.5% | 70.5% |

---

## 2. Revenue Forecast (`Revenue Forecast` Page)

### 12-Month Projection & Seasonality Evidence

* **12-Month Total:** **$2,581,564** projected from **February 2026 through January 2027** (95% CI: **$2,191,978 – $2,971,149**), up **78.0%** compared to **$1,450,768** in the prior 12 months (February 2025 – January 2026).
* **Seasonality Evidence:** Monthly revenue grows steadily toward a **December peak of $246,241** before easing slightly in **January 2027 to $245,371** (-$870 MoM), mirroring the **January 2026 contraction** where subscription revenue fell **-9.4%** MoM from **$182,725** (December 2025) to **$165,465** (January 2026) after 23 consecutive months of growth. While a strong upward trend dominates the series, seasonal adjustments around year-end/January and mid-year (May–June seasonal offsets) are captured by the 12-month seasonal ETS model.

### Monthly Forecast Table (Feb 2026 – Jan 2027)

| `StartOfMonth` | Projected Subscription Revenue | 95% Lower Bound | 95% Upper Bound |
| :--- | ---: | ---: | ---: |
| **2026-02-01** | $177,870 | $162,706 | $193,034 |
| **2026-03-01** | $185,621 | $165,746 | $205,496 |
| **2026-04-01** | $192,551 | $168,884 | $216,217 |
| **2026-05-01** | $199,387 | $172,456 | $226,317 |
| **2026-06-01** | $206,400 | $176,561 | $236,239 |
| **2026-07-01** | $211,787 | $179,298 | $244,277 |
| **2026-08-01** | $218,226 | $183,286 | $253,166 |
| **2026-09-01** | $225,603 | $188,373 | $262,833 |
| **2026-10-01** | $232,714 | $193,327 | $272,101 |
| **2026-11-01** | $239,794 | $198,361 | $281,227 |
| **2026-12-01** | $246,241 | $202,858 | $289,623 |
| **2027-01-01** | $245,371 | $200,123 | $290,620 |
| **Total (12 Months)** | **$2,581,564** | **$2,191,978** | **$2,971,149** |

### Power BI Setup Summary (`Revenue Forecast`)

* Create `StartOfMonth = DATE(YEAR(dim_date[Date]), MONTH(dim_date[Date]), 1)` in `dim_date`.
* Filter subscription revenue explicitly (`Transaction_Type = "Subscription"`).
* Plot `dim_date[StartOfMonth]` on the X-axis and subscription revenue on the Y-axis, then configure built-in forecasting with **Forecast length = 12 months**, **Seasonality = 12**, **Confidence interval = 95%**, and **Ignore last = 0**.

---

## 3. CAC vs. LTV Payback Analysis (`CAC vs. LTV` Page)

### Cohort Payback Comparison (Subscription Revenue Only)

| Cohort | Customers | Total CAC | Avg CAC / Customer | Subscription Break-Even | Cumulative LTV at Break-Even / Latest | % of CAC Recovered |
| :--- | ---: | ---: | ---: | :--- | ---: | ---: |
| **2024 Cohort** | 2,816 | $501,537 | $178.10 | **Month 7** (or **Feb 2025** calendar) | **$532,921** at Month 7 (**$942,512** at Month 24) | **106.3%** at Month 7 (**187.9%** at Month 24) |
| **2025 Cohort** | 6,484 | $1,162,459 | $179.28 | **Not yet reached** through Jan 2026 | **$1,063,636** at Month 12 | **91.5%** at Month 12 |

### Key Takeaways

* **2024 Cohort:** Crosses Total CAC ($501,537) at **Month 7** ($532,921 cumulative subscription revenue) and reaches **187.9%** recovery ($942,512) by Month 24.
* **2025 Cohort:** Recovers **$1,063,636** (91.5% of its $1,162,459 Total CAC) by Month 12, leaving a **$98,823** subscription payback gap due to a steeper Month 2–3 revenue drop (-43.9% vs. -36.1% in 2024) and shorter tenure for late-2025 signups.
* **Non-Subscription Add-Ons:** Including add-on transactions (Fitness Challenges, Nutrition Plans, PT Sessions, and Annual Upgrades) shortens break-even to **Month 4** for the 2024 cohort and **Month 6** for the 2025 cohort.

### Power BI Setup Summary (`CAC vs. LTV`)

* Define `Cohort Month` per customer (`MIN(transactions[Transaction_Date])`), `Cohort Year = YEAR(customers[Cohort Month])`, and `Months Since Acquisition` in `transactions`.
* Create `Total CAC = SUM(customers[CAC])` and a cumulative subscription LTV measure, plot cumulative LTV over time on a line chart, add `[Total CAC]` via `fx` as a constant line, and filter by `Cohort Year` (`2024` vs. `2025`).
