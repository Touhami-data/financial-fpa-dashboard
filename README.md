# Corporate Financial Performance & Budget Variance Dashboard

**Power BI | FP&A Analytics | Star Schema | 49 DAX Measures | English + Arabic (RTL)**

An end-to-end financial planning & analysis (FP&A) dashboard built in Power BI Desktop — from raw multi-currency Excel exports to an executive-ready decision tool covering P&L performance, budget variance, time intelligence, and working capital.

📘 [Measure library](dax/measures.md) · 🗂️ [Data model](docs/data-model.md) · 🌐 [Arabic (RTL) version](arabic-version/) · ✉️ [Contact](#work-with-me)

![Executive Summary](screenshots/01-executive-summary.png)

### At a glance

| | |
|---|---|
| **Pages** | Executive Summary · Budget vs Actual · Trends & Time Intelligence · Working Capital (+ invoice drillthrough) |
| **Model** | Star schema: 5 fact tables, 6 conformed dimensions, one marked date table, single-direction filters |
| **Measures** | 49 DAX measures in 8 display folders, each documented with its business purpose |
| **Data prep** | 5 source currencies normalized to USD in Power Query, one `DataFolder` parameter to repoint sources |
| **Finance logic** | Like-for-like YoY, plan and actuals capped at the reporting date, aging as of report date, spending-budget sign convention |
| **Languages** | Full English build and a fully localized Arabic (RTL) build of the same model |

---

## The problem this solves

Finance teams spend days each month rebuilding the same reports in Excel: consolidating ledgers, converting currencies by hand, reconciling budget files, and emailing static screenshots to department heads. By the time the pack lands, the numbers are already stale — and nobody can drill into *why* a variance happened.

This dashboard replaces that cycle with a single interactive model that answers, in seconds:

- Where are we against plan — by department, by quarter, by account?
- What is driving the variance, and is it favorable or unfavorable?
- How is performance trending year over year, on a like-for-like basis?
- How much cash is tied up in receivables, and how much of it is overdue?

---

## What's inside

| Page | Purpose | Key techniques |
|---|---|---|
| **Executive Summary** | One-screen health check: revenue, margin, net income, variance to plan | KPI cards with trend indicators, waterfall P&L bridge, 3-month moving average |
| **Budget vs Actual** | The FP&A core: variance analysis down to department × quarter | Conditional-formatted matrix, variance waterfall, plan/actual/forecast comparison |
| **Trends & Time Intelligence** | Dynamic metric exploration across time | **Field parameter** (switch metric on the fly), YTD/QTD/MoM, seasonality overlay |
| **Working Capital** | Liquidity risk: AR/AP aging and collection exposure | Aging buckets, AR vs AP trend, top-debtor ranking, **drillthrough to invoice level** |

![Budget vs Actual](screenshots/02-budget-variance.png)

---

## Data model

Eleven tables in a clean star schema — five fact tables surrounded by six conformed dimensions, with `Dim_Date` as the single time backbone (marked as a date table; all time intelligence flows through it).

![Data Model](screenshots/05-data-model.png)

**Fact tables:** General Ledger (2,000 rows) · Budget/Forecast (48) · Accounts Payable (800) · Accounts Receivable (900) · Expense Claims (1,000)

**Dimensions:** Date · Account · Department · Vendor · Customer · Employee

**Design decisions:**
- Single-direction filtering from dimensions to facts — no ambiguity, no bidirectional performance tax
- Two inactive relationships on `DueDate` (AP/AR), reserved for due-date-based aging analysis
- Auto date/time disabled; one purpose-built calendar replaces 10 hidden auto-generated tables

---

## Engineering highlights

### Multi-currency normalization
The source data mixes USD, EUR, GBP, CAD, and AUD with **no exchange rate table**. Summing it as-is produces meaningless totals — a mistake any finance reviewer would catch immediately. An FX rate table was built in Power Query and merged into every fact table, producing a single trusted `AmountUSD` column that all measures are built on.

### Fair year-over-year comparison
The dataset ends mid-2025. A naive YoY comparison pits six months of 2025 against a full 2024 year and reports a catastrophic **−51.2%** — technically computed, completely wrong.

The fix anchors the comparison window to the last date with actual data:

```dax
Revenue PYTD =
VAR MaxData = [Last Data Date]
VAR DatesCapped = FILTER(VALUES(Dim_Date[Date]), Dim_Date[Date] <= MaxData)
RETURN CALCULATE([Revenue YTD], DATEADD(DatesCapped, -1, YEAR))
```

Like-for-like result: **−10.4%**. Same data, honest answer. This is the difference between rendering charts and doing financial analysis.

The same anchor drives every comparison on the Executive Summary: gross margin is compared half-year to half-year (82.4% → 77.1%, −5.3 pts), and the 3-month moving average stops where the actuals stop instead of running flat into months with no data.

### Plan and actuals on the same period
The budget file carries "actual" figures for Q3 and Q4 2025 — quarters that end after the ledger closes on 30 June 2025. Summed as-is, they dilute the H1 2025 overspend from **+5.7%** to **+1.9%** and turn Sales from 6.5% over plan into 0.7% under. Budget, forecast and actual measures are capped at the reporting date, so every variance compares the same months.

### Variance sign convention
Departmental budgets are spending budgets, so spending above plan is **unfavorable**. Variance colors, card labels and waterfall sentiment all follow that rule: over plan = red, at or under plan = green.

### Aging anchored to the reporting date
AR/AP aging buckets are calculated against the last transaction date in the data — not `TODAY()`. Using the real current date would flag every historical invoice as overdue and destroy the analysis. This mirrors standard "as of report date" accounting practice.

### Dynamic metric switching
A field parameter lets the user swap the analyzed metric (Revenue → Gross Profit → OPEX → Net Income) across the entire trends page — chart, title, and seasonality overlay all follow a single click. One page does the work of four.

![Trends](screenshots/03-trends-timeintelligence.png)

---

## Measure library (49)

Organized into display folders for maintainability:

| Folder | Contents |
|---|---|
| **P&L** | Revenue, COGS, Gross Profit, Gross Margin %, OPEX, Net Income, Net Margin %, waterfall bridge value |
| **Time Intelligence** | PY, YoY %, YTD, QTD, PYTD, YoY YTD %, MoM %, 3-month moving average |
| **Budget vs Actual** | Budget, Forecast, Actual (capped at reporting date), Variance ($ and %), Forecast Variance, variance colors |
| **Working Capital** | AR/AP Outstanding, AR/AP Overdue, Net Working Capital |
| **Aging** | Current, 1–30, 31–60, 60+ buckets for both AR and AP |
| **Expenses** | Total claims (net of rejections), approval rate |
| **Card Indicators** | Arrow indicators (▲/▼) with contextual suffixes for KPI cards |
| **Helpers** | Anchor dates, conditional color measures, numeric twins for formatting rules |

![Working Capital](screenshots/04-working-capital.png)

---

## What the data says

Reading the dashboard as an analyst would:

- **Revenue is shrinking** — H1 2025 revenue is down 10.4% on H1 2024 ($381K vs $425K), and gross margin fell 5.3 points (82.4% → 77.1%)
- **Spending is moving the other way** — departments ran 1.1% over budget in 2024; in H1 2025 the overspend widened to 5.7%. Five of six departments are over plan, led by Marketing (+12.4%) and Sales (+6.5%). Only Finance is under (−0.6%)
- **The squeeze shows in the bottom line** — falling revenue plus rising overspend cut H1 net income by 32.4% year over year. Marketing and Sales are spending more while revenue falls, so the first question for leadership is what that extra spend is buying
- **Liquidity is the real risk** — $2.0M of $2.29M in receivables (87%) is more than 60 days overdue. Net working capital looks healthy at +$937K, but only if those receivables are collected

---

## Tech stack

**Power BI Desktop** · **DAX** · **Power Query (M)** · Data modeling · Custom JSON theme

The whole pipeline, from Excel exports to the report, runs inside Power BI Desktop with no external dependencies, so a client team can maintain it with the tools they already have.

---

## Open it yourself

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows).
2. Download [`pbix/Financial_FPA_Dashboard.pbix`](pbix/Financial_FPA_Dashboard.pbix), or the Arabic build [`arabic-version/FPA_Dashboard_AR.pbix`](arabic-version/FPA_Dashboard_AR.pbix).
3. Open it. The data is already loaded in the file, so every page, slicer and drillthrough works without a refresh.

The source Excel files are not included. To refresh against your own exports, point the `DataFolder` parameter in Power Query to their folder.

---

## Repository structure

```
financial-fpa-dashboard/
├── README.md
├── LICENSE
├── pbix/
│   └── Financial_FPA_Dashboard.pbix
├── screenshots/
│   ├── 01-executive-summary.png
│   ├── 02-budget-variance.png
│   ├── 03-trends-timeintelligence.png
│   ├── 04-working-capital.png
│   └── 05-data-model.png
├── dax/
│   └── measures.md          # Full measure definitions with business context
├── theme/
│   └── FPA_Executive_Navy_Theme.json
├── arabic-version/            # Fully Arabic (RTL) build of the same model
│   ├── FPA_Dashboard_AR.pbix
│   └── screenshots/
└── docs/
    └── data-model.md        # Schema, relationships, design rationale
```

---

## Data source

Synthetic finance & accounting sample data (5 Excel files, ~4,750 rows) covering January 2023 – June 2025. The data is fictional; the modeling, calculations, and analytical approach are production-grade.

---

## Work with me

Built by **Radouene Touhami**, a Power BI analyst specializing in financial reporting and FP&A, working in English and Arabic.

I take on remote contract work for BI agencies and finance teams, including white-label delivery under your brand:

- Management packs and P&L, budget vs actual and forecast reporting in Power BI
- Data models and DAX measures that finance reviewers can trust
- Arabic (RTL) and bilingual reports for clients in the Gulf and North Africa

Professional certificates: Microsoft Power BI Data Analyst (Coursera) · IBM BI Analyst · Google Data Analytics

📧 touhamiradouene@gmail.com
