# Data Model

A star schema with five fact tables, six conformed dimensions, and one field-parameter table. `Dim_Date` is the only time backbone: it is marked as the model's date table, and every time-intelligence measure runs through it.

![Data Model](../screenshots/05-data-model.png)

---

## Pipeline

```
5 Excel exports  →  Power Query (types, FX conversion, cleanup)  →  5 fact tables
                                                                     ↓
                                     DAX calculated tables  →  6 dimensions + Metric Selector
```

1. **Load.** Each source workbook is read from one `DataFolder` parameter, so the whole model can be repointed to a new folder in one place.
2. **Type.** Every column gets an explicit type (dates as `date`, IDs as `text`, money as `number`). Nothing is left on auto-detect.
3. **Normalize currency.** The sources mix USD, EUR, GBP, CAD and AUD. Each fact table is merged with an `FX_Rates` lookup, and a single `AmountUSD` column (rounded to cents) is added. All measures use `AmountUSD`, never the raw `Amount`.
4. **Trim.** Free-text columns (`Description`, `Notes`) and the source's pre-computed `VarianceUSD` are dropped. Variance is recalculated in DAX so it always matches the current filters.
5. **Derive keys.** `Fact_Budget` gets a `QuarterStartDate` column (`FiscalYear` + `Quarter` → first day of the quarter), so quarterly plans can join the daily calendar.

---

## Fact tables

| Table | Rows | Grain | Date key | Other keys |
|---|---:|---|---|---|
| `Fact_GL` | 2,000 | One ledger transaction | `TxnDate` | `AccountNumber`, `Dept` |
| `Fact_Budget` | 48 | Department × quarter (2024–2025) | `QuarterStartDate` | `Dept` |
| `Fact_AP` | 800 | One supplier invoice | `InvoiceDate` (active), `DueDate` (inactive) | `Vendor` |
| `Fact_AR` | 900 | One customer invoice | `InvoiceDate` (active), `DueDate` (inactive) | `Customer` |
| `Fact_Expenses` | 1,000 | One employee expense claim | `SubmitDate` | `EmployeeID` |

Ledger coverage: **1 Jan 2023 – 30 Jun 2025**. That end date is exposed as `[Last Data Date]` and used as the reporting date across the model.

## Dimension tables

All dimensions are DAX calculated tables built from the facts. This guarantees that every key in a fact table exists in its dimension, so no row ever falls into a "(Blank)" bucket.

| Table | Rows | Built from | Notes |
|---|---:|---|---|
| `Dim_Date` | 1,096 | `CALENDAR(2023-01-01, 2025-12-31)` | Marked as date table. Year, quarter, month, `YearMonth`, `MonthStart`, day name. Auto date/time is disabled. |
| `Dim_Account` | 5 | Distinct accounts in `Fact_GL` | Maps accounts to P&L categories: 4000/4010 → Revenue, 5000 → COGS, 5010/6000 → OPEX. Includes sort columns for statement order. |
| `Dim_Department` | 6 | `UNION` of departments in `Fact_GL` and `Fact_Budget` | Shared by actuals and plan, so one department slicer filters both. |
| `Dim_Vendor` | 5 | Distinct vendors in `Fact_AP` | |
| `Dim_Customer` | 5 | Distinct customers in `Fact_AR` | |
| `Dim_Employee` | 120 | Distinct employees in `Fact_Expenses` | |
| `Metric Selector` | 4 | Field parameter | Switches the Trends page between Revenue, Gross Profit, OPEX and Net Income. |

---

## Relationships

13 relationships: 11 active, 2 inactive. All are one-to-many, with single-direction filtering from dimension to fact.

| From (many) | To (one) | Active |
|---|---|:---:|
| `Fact_GL[TxnDate]` | `Dim_Date[Date]` | ✓ |
| `Fact_GL[AccountNumber]` | `Dim_Account[AccountNumber]` | ✓ |
| `Fact_GL[Dept]` | `Dim_Department[Dept]` | ✓ |
| `Fact_Budget[QuarterStartDate]` | `Dim_Date[Date]` | ✓ |
| `Fact_Budget[Dept]` | `Dim_Department[Dept]` | ✓ |
| `Fact_AP[InvoiceDate]` | `Dim_Date[Date]` | ✓ |
| `Fact_AP[DueDate]` | `Dim_Date[Date]` | — |
| `Fact_AP[Vendor]` | `Dim_Vendor[Vendor]` | ✓ |
| `Fact_AR[InvoiceDate]` | `Dim_Date[Date]` | ✓ |
| `Fact_AR[DueDate]` | `Dim_Date[Date]` | — |
| `Fact_AR[Customer]` | `Dim_Customer[Customer]` | ✓ |
| `Fact_Expenses[SubmitDate]` | `Dim_Date[Date]` | ✓ |
| `Fact_Expenses[EmployeeID]` | `Dim_Employee[EmployeeID]` | ✓ |

---

## Design decisions

**Single-direction filters only.** No bidirectional relationships. Filter paths stay unambiguous, and there is no performance cost from cross-filtering.

**Inactive `DueDate` relationships.** AP and AR can each relate to the calendar through only one active date. Invoice date is the default. The due-date paths are kept inactive so a measure can switch to them with `USERELATIONSHIP` when due-date analysis is needed.

**Quarterly plan on a daily calendar.** `Fact_Budget` is stored per quarter but joins `Dim_Date` on the quarter's first day. Year and quarter slicers filter plan and actuals together, with no separate budget calendar.

**One reporting date.** `[Last Data Date]` anchors YTD comparisons, aging buckets, the moving average and the budget measures. The budget file also contains "actuals" for Q3–Q4 2025, after the ledger closes; budget measures are capped at the reporting date, so plan and actuals always cover the same period.

**Spending-budget convention.** Departmental budgets are spending budgets. A positive variance (actual above plan) is overspend and is colored red; at or under plan is green.

**Calculated dimensions.** Building dimensions from the facts keeps the model self-contained: no extra source files, and no orphaned keys.
