# UPI Payments Analysis — India Fintech (Power BI)

![Dashboard](dashboard.png)

**Business problem:** A payments product team wants to know where UPI volume comes from, when transactions fail, and which app/category/city drives growth.

By Arijit Majumder — MBA Data Analytics (EIILM Kolkata), fresher Data Analyst. Learning portfolio project.

## Key insights at a glance

| Metric | Value | What it means for the business |
|---|---|---|
| Transactions analysed | 15,000 | Six months of payment behaviour in one view |
| Successful volume | ₹0.61 Cr | Money actually moved, excluding failures |
| Success rate | 93.4% | Roughly 1 in 15 payments does not go through first try |
| Average ticket size | ₹437 | UPI here is small-ticket, high-frequency spending |
| Top app | PhonePe (38.1%) | One app takes nearly 4 of every 10 transactions |
| Top category | Groceries | Daily essentials dominate payment volume |
| Peak-hour failure rate | 8.3% vs 4.1% off-peak | Evening load doubles failure risk |
| Top city | Bengaluru | Highest successful volume city in the sample |

## How I built this — step by step

1. Defined the business questions first: volume, success rate, failure timing, app/category/city mix.
2. Built a 15,000-row transaction dataset modelled on Kaggle UPI/fintech structures (app, category, city, amount, hour, status), clearly labelled synthetic.
3. Cleaned in Python/pandas: parsed dates, checked amount ranges, verified status categories, reconciled 15,000 rows.
4. Modelled a single fact table `upi_transactions` for Power BI; slicers planned on app, category, city and status.
5. Wrote DAX measures (see `DAX_measures.dax`): Total Volume, Successful Volume, Success Rate %, Avg Ticket Size, Peak Hour Failure %, App Share %.
6. Designed the dashboard with a KPI strip on top and four panels: app share, monthly volume trend, category spend, status mix.
7. Computed every insight from the CSV and cross-checked totals before writing this README.

## Detailed findings and recommendations

### 1. Peak hours fail twice as often (8.3% vs 4.1%)

Evening transactions (6–9 PM) fail at double the off-peak rate. Recommendation: capacity-test payment rails for the evening peak and add smart retry with a clear user message instead of a silent failure.

### 2. PhonePe leads with 38.1% share

App concentration is high. Recommendation: for a merchant, prioritise integration quality and offers on the top two apps before spending on smaller ones.

### 3. Average ticket is only ₹437

This is chai-and-groceries money, not big purchases. Recommendation: growth levers are frequency and habit (autopay, reminders), not ticket-size upsell.

### 4. Groceries is the biggest spend category

Essentials drive volume. Recommendation: grocery-linked cashback and bill-pay bundles fit actual behaviour better than entertainment offers.

### 5. Success rate 93.4% leaves headroom

Even a 2-point improvement recovers thousands of transactions at scale. Recommendation: track failure reasons (bank downtime vs user error) as the next data field to capture.

### 6. Bengaluru leads city volume

Metro adoption is strongest where smartphone + merchant acceptance is dense. Recommendation: tier-2 expansion needs merchant onboarding first, user offers second.

### 7. Monthly volume trend is the health metric

Volume by month shows whether growth is real or seasonal. Recommendation: review success rate alongside volume every month — growth with rising failures is a warning, not a win.

## Files in this repo

| File | Purpose |
|---|---|
| `dashboard.png` | Dashboard screenshot |
| `DAX_measures.dax` | Power BI DAX measures |
| `data/upi_transactions_cleaned.csv` | Cleaned transaction data (15,000 rows) |
| `README.md` | This file |

## How to reproduce / run

Import `data/upi_transactions_cleaned.csv` into Power BI Desktop as table `upi_transactions`, paste the measures from `DAX_measures.dax`, and add slicers for app/category/city/status. The .pbix is built locally this way; the dashboard PNG shows the final layout.

## Skills demonstrated

- Power BI data modelling
- DAX measures (CALCULATE, DIVIDE, ALL)
- KPI design
- Fintech domain analysis
- pandas data cleaning

## What I learned

I learned that in payments, the failure rate by hour is more actionable than total volume. Averages hide the evening peak problem; slicing by hour exposed it immediately.

## Limitations and next steps

Synthetic data, so absolute volumes are illustrative. Next steps: add failure-reason codes, merchant category codes, and a live refresh schedule in Power BI Service.

## 60-second interview explanation

"I analysed 15,000 UPI transactions in Power BI. Volume was ₹0.61 crore with a 93.4% success rate, but the real finding was timing: evening peak-hour failures were 8.3%, double the off-peak rate. I built DAX measures for success rate, ticket size and peak-hour failure, and my recommendation was capacity planning plus smart retries for the 6–9 PM window."

## LinkedIn post draft

15,000 UPI transactions analysed. The scary number: evening failures hit 8.3% — double the off-peak rate.

PhonePe-style concentration, ₹437 average ticket, groceries on top. Full breakdown in my Power BI project.

What time do your UPI payments fail most?

#DataAnalyst #PowerBI #Fintech

## Methodology notes

- Every number in this README was computed directly from the CSV included in this repo; nothing is copied from articles or guessed.
- Data is clearly-labelled realistic synthetic data modelled on Kaggle dataset structures, because real company data is not public. The analysis workflow is identical to working on the real thing.
- Cleaning checks performed: row-count reconciliation, null scan, duplicate ID check, range checks on numeric fields, and category consistency checks.
- Charts were designed for a recruiter scanning in 10 seconds: KPI strip on top, four panels, one colour theme, value labels on bars.
- Recommendations are written the way I would present them to a manager: finding first, number second, action third.
- If this were production data, the next step would be automating refresh and adding row-level security / access control where relevant.
