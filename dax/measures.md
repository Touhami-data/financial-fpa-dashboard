# DAX Measure Library

49 measures in 8 display folders. Each entry shows the home table, the business purpose, and the full definition.

**Conventions used throughout**

- All money is in USD (`AmountUSD`), converted from five source currencies in Power Query.
- `[Last Data Date]` (30 June 2025) is the single analysis anchor. Comparisons, aging and moving averages are measured against it, never against `TODAY()`.
- Departmental budgets are spending budgets: actual above plan is unfavorable and shown in red.

## Contents

- [P&L](#pl)
- [Time Intelligence](#time-intelligence)
- [Budget vs Actual](#budget-vs-actual)
- [Working Capital](#working-capital)
- [Aging](#aging)
- [Expenses](#expenses)
- [Card Indicators](#card-indicators)
- [Helpers](#helpers)

---

## P&L

Core income-statement measures. Every amount is built on `AmountUSD`, the FX-normalized column created in Power Query.

### Total Revenue

*Table:* `Fact_GL` — Total revenue in USD (accounts 4000/4010)

```dax
Total Revenue =
CALCULATE(SUM(Fact_GL[AmountUSD]), Dim_Account[Category] = "Revenue")
```

### Total COGS

*Table:* `Fact_GL` — Cost of goods sold in USD

```dax
Total COGS =
CALCULATE(SUM(Fact_GL[AmountUSD]), Dim_Account[Category] = "COGS")
```

### Gross Profit

*Table:* `Fact_GL`

```dax
Gross Profit =
[Total Revenue] - [Total COGS]
```

### Gross Margin %

*Table:* `Fact_GL`

```dax
Gross Margin % =
DIVIDE([Gross Profit], [Total Revenue])
```

### Total OPEX

*Table:* `Fact_GL`

```dax
Total OPEX =
CALCULATE(SUM(Fact_GL[AmountUSD]), Dim_Account[Category] = "OPEX")
```

### Net Income

*Table:* `Fact_GL`

```dax
Net Income =
[Gross Profit] - [Total OPEX]
```

### Net Margin %

*Table:* `Fact_GL`

```dax
Net Margin % =
DIVIDE([Net Income], [Total Revenue])
```

### P&L Waterfall Value

*Table:* `Fact_GL` — Signed P&L values for waterfall: Revenue positive, costs negative

```dax
P&L Waterfall Value =
SWITCH(SELECTEDVALUE(Dim_Account[Category]), "Revenue", [Total Revenue], "COGS", -[Total COGS], "OPEX", -[Total OPEX])
```

---

## Time Intelligence

Period comparisons. Every YTD and prior-year comparison is capped at `[Last Data Date]`, so a half-year of 2025 is compared with the same half-year of 2024, never with a full year.

### Revenue PY

*Table:* `Fact_GL`

```dax
Revenue PY =
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Dim_Date[Date]))
```

### Revenue YoY %

*Table:* `Fact_GL`

```dax
Revenue YoY % =
DIVIDE([Total Revenue] - [Revenue PY], [Revenue PY])
```

### Revenue YTD

*Table:* `Fact_GL`

```dax
Revenue YTD =
TOTALYTD([Total Revenue], Dim_Date[Date])
```

### Revenue QTD

*Table:* `Fact_GL` — Quarter-to-date revenue, anchored at last data date, preserving external filters via KEEPFILTERS

```dax
Revenue QTD =
VAR MaxData = [Last Data Date]
RETURN
    CALCULATE(TOTALQTD([Total Revenue], Dim_Date[Date]), KEEPFILTERS(Dim_Date[Date] <= MaxData))
```

### Revenue MoM %

*Table:* `Fact_GL` — Month-over-month change, anchored at last data month

```dax
Revenue MoM % =
VAR MaxData = [Last Data Date]
VAR Anchor = MIN(MAX(Dim_Date[Date]), MaxData)
VAR CurStart = DATE(YEAR(Anchor), MONTH(Anchor), 1)
VAR Cur = CALCULATE([Total Revenue], REMOVEFILTERS(Dim_Date), Dim_Date[MonthStart] = CurStart)
VAR PrevStart = EDATE(CurStart, -1)
VAR Prev = CALCULATE([Total Revenue], REMOVEFILTERS(Dim_Date), Dim_Date[MonthStart] = PrevStart)
RETURN
    DIVIDE(Cur - Prev, Prev)
```

### Revenue 3M Avg

*Table:* `Fact_GL` — 3-month moving average, anchored at the last data date. Returns BLANK for months after the data ends, so the line stops where the actuals stop.

```dax
Revenue 3M Avg =
VAR MaxData = [Last Data Date]
VAR Anchor = MIN ( MAX ( Dim_Date[Date] ), MaxData )
VAR Period = DATESINPERIOD ( Dim_Date[Date], Anchor, -3, MONTH )
RETURN
    IF (
        MIN ( Dim_Date[Date] ) > MaxData,
        BLANK (),
        AVERAGEX (
            CALCULATETABLE ( VALUES ( Dim_Date[MonthStart] ), Period, Dim_Date[Date] <= MaxData ),
            [Total Revenue]
        )
    )
```

### Net Income YTD

*Table:* `Fact_GL`

```dax
Net Income YTD =
TOTALYTD([Net Income], Dim_Date[Date])
```

### Revenue PYTD

*Table:* `Fact_GL` — Prior year revenue for same YTD period, capped at last data date for fair comparison

```dax
Revenue PYTD =
VAR MaxData = [Last Data Date]
VAR DatesCapped = FILTER(VALUES(Dim_Date[Date]), Dim_Date[Date] <= MaxData)
RETURN
    CALCULATE([Revenue YTD], DATEADD(DatesCapped, -1, YEAR))
```

### Revenue YoY YTD %

*Table:* `Fact_GL` — Like-for-like YTD growth

```dax
Revenue YoY YTD % =
DIVIDE([Revenue YTD] - [Revenue PYTD], [Revenue PYTD])
```

---

## Budget vs Actual

Plan, forecast and actual by department and quarter. All three are capped at the last data date so they cover the same period.

### Total Budget

*Table:* `Fact_Budget` — Budget for quarters that have started on or before the last data date, so plan and actuals always cover the same period.

```dax
Total Budget =
VAR MaxData = [Last Data Date]
RETURN
    CALCULATE (
        SUM ( Fact_Budget[BudgetUSD] ),
        KEEPFILTERS ( Fact_Budget[QuarterStartDate] <= MaxData )
    )
```

### Total Forecast

*Table:* `Fact_Budget` — Forecast for the same capped period as actuals.

```dax
Total Forecast =
VAR MaxData = [Last Data Date]
RETURN
    CALCULATE (
        SUM ( Fact_Budget[ForecastUSD] ),
        KEEPFILTERS ( Fact_Budget[QuarterStartDate] <= MaxData )
    )
```

### Total Actual

*Table:* `Fact_Budget` — Departmental actual spend. The budget file also carries 'actuals' for Q3–Q4 2025, after the ledger closes on 30 June 2025; those rows are excluded.

```dax
Total Actual =
VAR MaxData = [Last Data Date]
RETURN
    CALCULATE (
        SUM ( Fact_Budget[ActualUSD] ),
        KEEPFILTERS ( Fact_Budget[QuarterStartDate] <= MaxData )
    )
```

### Budget Variance

*Table:* `Fact_Budget` — Actual minus Budget. Departmental budgets are spending budgets, so a positive value means overspend (unfavorable).

```dax
Budget Variance =
[Total Actual] - [Total Budget]
```

### Budget Variance %

*Table:* `Fact_Budget`

```dax
Budget Variance % =
DIVIDE([Budget Variance], [Total Budget])
```

### Forecast Variance

*Table:* `Fact_Budget`

```dax
Forecast Variance =
[Total Actual] - [Total Forecast]
```

### Forecast Variance %

*Table:* `Fact_Budget`

```dax
Forecast Variance % =
DIVIDE([Forecast Variance], [Total Forecast])
```

### Forecast Variance Color

*Table:* `Fact_Budget` — Same color logic as Variance Color, for the actual-vs-forecast card.

```dax
Forecast Variance Color =
VAR V = [Forecast Variance]
RETURN
    IF ( ISBLANK ( V ), BLANK (), IF ( V <= 0, "#2E9E6B", "#D64550" ) )
```

---

## Working Capital

Open receivables and payables, measured as of the reporting date (not `TODAY()`).

### AP Outstanding

*Table:* `Fact_AP`

```dax
AP Outstanding =
CALCULATE(SUM(Fact_AP[AmountUSD]), Fact_AP[Status] <> "Paid")
```

### AR Outstanding

*Table:* `Fact_AR`

```dax
AR Outstanding =
CALCULATE(SUM(Fact_AR[AmountUSD]), Fact_AR[Status] <> "Received")
```

### AP Overdue

*Table:* `Fact_AP`

```dax
AP Overdue =
VAR Anchor = [Last Data Date]
RETURN
    CALCULATE(SUM(Fact_AP[AmountUSD]), Fact_AP[Status] <> "Paid", Fact_AP[DueDate] < Anchor)
```

### AR Overdue

*Table:* `Fact_AR`

```dax
AR Overdue =
VAR Anchor = [Last Data Date]
RETURN
    CALCULATE(SUM(Fact_AR[AmountUSD]), Fact_AR[Status] <> "Received", Fact_AR[DueDate] < Anchor)
```

### Net Working Capital

*Table:* `Fact_AR`

```dax
Net Working Capital =
[AR Outstanding] - [AP Outstanding]
```

---

## Aging

Aging buckets relative to `[Last Data Date]`, following standard as-of-report-date practice.

### AR Aging Current

*Table:* `Fact_AR` — AR not yet due as of last data date

```dax
AR Aging Current =
VAR A = [Last Data Date]
RETURN
    CALCULATE(SUM(Fact_AR[AmountUSD]), Fact_AR[Status] <> "Received", Fact_AR[DueDate] >= A)
```

### AR Aging 1-30

*Table:* `Fact_AR` — AR overdue 1-30 days

```dax
AR Aging 1-30 =
VAR A = [Last Data Date]
RETURN
    CALCULATE(SUM(Fact_AR[AmountUSD]), Fact_AR[Status] <> "Received", Fact_AR[DueDate] < A, Fact_AR[DueDate] >= A - 30)
```

### AR Aging 31-60

*Table:* `Fact_AR` — AR overdue 31-60 days

```dax
AR Aging 31-60 =
VAR A = [Last Data Date]
RETURN
    CALCULATE(SUM(Fact_AR[AmountUSD]), Fact_AR[Status] <> "Received", Fact_AR[DueDate] < A - 30, Fact_AR[DueDate] >= A - 60)
```

### AR Aging 60+

*Table:* `Fact_AR` — AR overdue more than 60 days

```dax
AR Aging 60+ =
VAR A = [Last Data Date]
RETURN
    CALCULATE(SUM(Fact_AR[AmountUSD]), Fact_AR[Status] <> "Received", Fact_AR[DueDate] < A - 60)
```

### AP Aging Current

*Table:* `Fact_AP` — AP not yet due as of last data date

```dax
AP Aging Current =
VAR A = [Last Data Date]
RETURN
    CALCULATE(SUM(Fact_AP[AmountUSD]), Fact_AP[Status] <> "Paid", Fact_AP[DueDate] >= A)
```

### AP Aging 1-30

*Table:* `Fact_AP` — AP overdue 1-30 days

```dax
AP Aging 1-30 =
VAR A = [Last Data Date]
RETURN
    CALCULATE(SUM(Fact_AP[AmountUSD]), Fact_AP[Status] <> "Paid", Fact_AP[DueDate] < A, Fact_AP[DueDate] >= A - 30)
```

### AP Aging 31-60

*Table:* `Fact_AP` — AP overdue 31-60 days

```dax
AP Aging 31-60 =
VAR A = [Last Data Date]
RETURN
    CALCULATE(SUM(Fact_AP[AmountUSD]), Fact_AP[Status] <> "Paid", Fact_AP[DueDate] < A - 30, Fact_AP[DueDate] >= A - 60)
```

### AP Aging 60+

*Table:* `Fact_AP` — AP overdue more than 60 days

```dax
AP Aging 60+ =
VAR A = [Last Data Date]
RETURN
    CALCULATE(SUM(Fact_AP[AmountUSD]), Fact_AP[Status] <> "Paid", Fact_AP[DueDate] < A - 60)
```

---

## Expenses

Employee expense claims.

### Total Expense Claims

*Table:* `Fact_Expenses` — Excludes rejected claims

```dax
Total Expense Claims =
CALCULATE(SUM(Fact_Expenses[AmountUSD]), Fact_Expenses[Status] <> "Rejected")
```

### Claims Approval Rate

*Table:* `Fact_Expenses`

```dax
Claims Approval Rate =
DIVIDE(CALCULATE(COUNTROWS(Fact_Expenses), Fact_Expenses[Status] IN {"Approved", "Paid"}), COUNTROWS(Fact_Expenses))
```

---

## Card Indicators

Text labels for KPI cards (arrow + change), used as card reference labels.

### Revenue YoY Indicator

*Table:* `Fact_GL` — Arrow indicator with YoY YTD % for Revenue card reference label

```dax
Revenue YoY Indicator =
VAR Pct = [Revenue YoY YTD %]
RETURN
    IF(ISBLANK(Pct), BLANK(), IF(Pct >= 0, "▲ ", "▼ ") & FORMAT(ABS(Pct), "0.0%") & " vs PY")
```

### Net Income YoY Indicator

*Table:* `Fact_GL` — Arrow indicator with Net Income YoY YTD for card reference label

```dax
Net Income YoY Indicator =
VAR Pct = [Net Income YoY YTD %]
RETURN
    IF(ISBLANK(Pct), BLANK(), IF(Pct >= 0, "▲ ", "▼ ") & FORMAT(ABS(Pct), "0.0%") & " vs PY")
```

### Budget Variance Indicator

*Table:* `Fact_Budget` — Card label: amount over or under plan.

```dax
Budget Variance Indicator =
VAR Amt = [Budget Variance]
RETURN
    IF (
        ISBLANK ( Amt ), BLANK (),
        IF ( Amt > 0,
            "▲ " & FORMAT ( Amt, "$#,0" ) & " over plan",
            "▼ " & FORMAT ( ABS ( Amt ), "$#,0" ) & " under plan" )
    )
```

### Gross Margin Indicator

*Table:* `Fact_GL` — Arrow indicator with Gross Margin change in points vs PY for card reference label

```dax
Gross Margin Indicator =
VAR Delta = [Gross Margin Delta pts]
RETURN
    IF(ISBLANK(Delta), BLANK(), IF(Delta >= 0, "▲ ", "▼ ") & FORMAT(ABS(Delta) * 100, "0.0") & " pts vs PY")
```

### Forecast Variance Indicator

*Table:* `Fact_Budget` — Card label: actual spend over or under forecast.

```dax
Forecast Variance Indicator =
VAR Pct = [Forecast Variance %]
RETURN
    IF (
        ISBLANK ( Pct ), BLANK (),
        IF ( Pct > 0,
            "▲ " & FORMAT ( Pct, "0.0%" ) & " over forecast",
            "▼ " & FORMAT ( ABS ( Pct ), "0.0%" ) & " under forecast" )
    )
```

---

## Helpers

Anchor dates, color measures for conditional formatting, and numeric twins used by formatting rules.

### Last Data Date

*Table:* `Fact_GL` — Analysis anchor date (dataset ends 2025-06-30)

```dax
Last Data Date =
CALCULATE(MAX(Fact_GL[TxnDate]), REMOVEFILTERS())
```

### Variance Color

*Table:* `Fact_Budget` — Hex color for conditional formatting. Spending at or under plan = green (favorable), over plan = red (unfavorable).

```dax
Variance Color =
VAR V = [Budget Variance]
RETURN
    IF ( ISBLANK ( V ), BLANK (), IF ( V <= 0, "#2E9E6B", "#D64550" ) )
```

### Net Income YoY YTD %

*Table:* `Fact_GL` — Numeric helper for conditional color rules on Net Income indicator, capped at last data date

```dax
Net Income YoY YTD % =
VAR MaxData = [Last Data Date]
VAR DatesCapped = FILTER(VALUES(Dim_Date[Date]), Dim_Date[Date] <= MaxData)
VAR NIYTD = [Net Income YTD]
VAR NIPYTD = CALCULATE([Net Income YTD], DATEADD(DatesCapped, -1, YEAR))
RETURN
    DIVIDE(NIYTD - NIPYTD, ABS(NIPYTD))
```

### Gross Margin Delta pts

*Table:* `Fact_GL` — Numeric helper: Gross Margin % change vs prior year same YTD period, in percentage points

```dax
Gross Margin Delta pts =
VAR MaxData = [Last Data Date]
VAR DatesCapped = FILTER(VALUES(Dim_Date[Date]), Dim_Date[Date] <= MaxData)
VAR GMNow = [Gross Margin %]
VAR GMPY = CALCULATE([Gross Margin %], DATEADD(DatesCapped, -1, YEAR))
RETURN
    IF(ISBLANK(GMPY), BLANK(), GMNow - GMPY)
```
