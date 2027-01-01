# FINANCIAL HEALTH DASHBOARD - POWER BI REPORT SPECIFICATION

**Project:** Financial Health Dashboard  
**Target Audience:** SME owners, CFOs, finance managers, investors  
**Tool:** Microsoft Power BI Desktop  
**Data Period:** Jan 2024 – Mar 2025 (actuals) + Forecast to Mar 2025  
**Currency:** USD  

---

## 1. REPORT PAGES

| Page | Name | Purpose |
|------|------|---------|
| 1 | Executive Overview | High-level KPIs, financial health score, profitability snapshot |
| 2 | Income Statement | Revenue, COGS, expenses, profit trends, margin analysis |
| 3 | Balance Sheet | Assets, liabilities, equity, liquidity & solvency ratios |
| 4 | Cash Flow | Operating, investing, financing cash flows, free cash flow |
| 5 | Budget vs Forecast | Variance analysis, budget vs actual, forecast planning |
| 6 | Drillthrough Detail | Transaction-level detail for selected account/period |

---

## 2. PAGE 1 – EXECUTIVE OVERVIEW

### 2.1 Key Visuals

| Visual | Type | Fields | Purpose |
|--------|------|--------|---------|
| Financial Health Score Card | Card | [Financial Health Score] | Overall business health (0–100) |
| Net Income Card | Card | [Net Income] | Bottom-line profit for selected period |
| Revenue Card | Card | [Total Revenue] | Top-line revenue |
| Gross Margin % Card | Card | [Gross Profit Margin %] | Profitability efficiency |
| Current Ratio Card | Card | [Current Ratio] | Short-term liquidity |
| Net Cash Flow Card | Card | [Net Cash Flow] | Cash movement |
| Profitability Status | KPI | [Net Profit Margin %] | Status: Healthy / Watch / At Risk |
| Liquidity Status | KPI | [Current Ratio] | Status: Strong / Adequate / Weak |

### 2.2 Trend Charts

| Visual | Type | Axis / Values | Purpose |
|--------|------|---------------|---------|
| Revenue Trend | Line chart | X: Calendar[Date], Y: [Total Revenue] | Revenue over time |
| Net Income Trend | Line chart | X: Calendar[Date], Y: [Net Income] | Profit over time |
| Revenue vs Budget | Combo chart | X: Calendar[Date], Column: [Total Revenue], Line: [Total Budget] | Actual vs planned |

### 2.3 Slicers

- Date slicer (Calendar[Date]) – relative date: last 12 months
- Entity slicer
- Department slicer

### 2.4 Actionable Insights (Text Boxes)

- "Revenue grew X% MoM — driven by Software Licenses"
- "Gross margin declined Y% — review COGS in Operations"
- "Current ratio at Z — healthy short-term liquidity"

---

## 3. PAGE 2 – INCOME STATEMENT

### 3.1 Visuals

| Visual | Type | Fields | Purpose |
|--------|------|--------|---------|
| Revenue by Category | Donut chart | Legend: AccountSubCategory, Values: [Total Revenue] | Revenue mix |
| Monthly Revenue | Column chart | X: Calendar[Month], Y: [Total Revenue] | Monthly revenue |
| Monthly COGS | Column chart | X: Calendar[Month], Y: [Total COGS] | Monthly cost of goods |
| Monthly OpEx | Column chart | X: Calendar[Month], Y: [Total Operating Expenses] | Operating expenses |
| Gross Margin % Trend | Line chart | X: Calendar[Date], Y: [Gross Profit Margin %] | Margin trend |
| Net Margin % Trend | Line chart | X: Calendar[Date], Y: [Net Profit Margin %] | Net margin trend |
| Revenue YoY % | Line chart | X: Calendar[Date], Y: [Revenue YoY %] | Growth rate |

### 3.2 Measures Used

[Total Revenue], [Total COGS], [Gross Profit], [Gross Profit Margin %], [Total Operating Expenses], [Operating Income (EBIT)], [Operating Margin %], [Net Income], [Net Profit Margin %], [Revenue YoY %], [Revenue MoM %]

### 3.3 Drillthrough

- Drillthrough on AccountName → Page 6 (Transaction Detail)

---

## 4. PAGE 3 – BALANCE SHEET

### 4.1 Visuals

| Visual | Type | Fields | Purpose |
|--------|------|--------|---------|
| Assets Composition | Treemap | Group: AccountSubCategory, Values: [Total Assets] | Asset breakdown |
| Liabilities Composition | Treemap | Group: AccountSubCategory, Values: [Total Liabilities] | Liability breakdown |
| Current Ratio Trend | Line chart | X: Calendar[Date], Y: [Current Ratio] | Liquidity over time |
| Debt to Equity Trend | Line chart | X: Calendar[Date], Y: [Debt to Equity Ratio] | Leverage over time |
| Working Capital Trend | Line chart | X: Calendar[Date], Y: [Working Capital] | Working capital movement |
| Assets vs Liabilities | Combo chart | X: Calendar[Date], Col: [Total Assets], Line: [Total Liabilities] | Balance sheet structure |

### 4.2 KPI Cards

- [Total Assets], [Total Current Assets], [Total Liabilities], [Total Equity], [Current Ratio], [Debt to Equity Ratio], [Working Capital]

### 4.3 Measures Used

[Total Assets], [Total Current Assets], [Total Non-Current Assets], [Total Liabilities], [Total Current Liabilities], [Total Non-Current Liabilities], [Total Equity], [Current Ratio], [Quick Ratio], [Working Capital], [Debt to Equity Ratio], [Balance Sheet Check]

---

## 5. PAGE 4 – CASH FLOW

### 5.1 Visuals

| Visual | Type | Fields | Purpose |
|--------|------|--------|---------|
| Cash Flow by Category | Stacked column | X: Calendar[Month], Y: Amount, Legend: Category | Cash flow mix |
| Operating Cash Flow | Line chart | X: Calendar[Date], Y: [Net Operating Cash Flow] | Operating cash generation |
| Free Cash Flow | Line chart | X: Calendar[Date], Y: [Free Cash Flow] | Cash available for distribution |
| Cash at End of Period | Area chart | X: Calendar[Date], Y: [Cash at End of Period (Running)] | Cumulative cash position |
| Cash Inflow vs Outflow | Combo chart | Column: Inflow, Line: Outflow | Cash movement |

### 5.2 KPI Cards

- [Net Cash Flow], [Free Cash Flow], [Operating Cash Inflow], [Operating Cash Outflow], [Investing Cash Flow], [Financing Cash Flow]

### 5.3 Measures Used

[Net Operating Cash Flow], [Investing Cash Flow], [Financing Cash Flow], [Net Cash Flow], [Free Cash Flow], [Cash at End of Period (Running)]

---

## 6. PAGE 5 – BUDGET vs FORECAST

### 6.1 Visuals

| Visual | Type | Fields | Purpose |
|--------|------|--------|---------|
| Revenue: Actual vs Budget | Combo chart | X: Calendar[Date], Column: [Total Revenue], Line: [Total Budget] | Variance analysis |
| Expense: Actual vs Budget | Combo chart | X: Calendar[Date], Column: [Total Operating Expenses], Line: Budget OpEx | Cost control |
| Budget Variance % | Gauge chart | [Budget Variance % (Revenue)] | Performance vs plan |
| Monthly Variance | Column chart | X: Calendar[Month], Y: [Budget Variance (Revenue)] | Month-by-month variance |
| Forecast Revenue | Line chart | X: Calendar[Date], Y: [Revenue Forecast Next Month] | Forward-looking view |
| Scenario Comparison | Matrix | Rows: Scenario, Columns: Month, Values: BudgetAmountUSD | Budget vs Forecast table |

### 6.2 Measures Used

[Total Budget], [Total Forecast], [Budget Variance (Revenue)], [Budget Variance % (Revenue)], [Revenue Forecast Next Month]

### 6.3 What-If Parameter (Optional)

Create a "Growth Rate" what-if parameter (0% to 50%, increment 1%) to model forecast scenarios dynamically.

---

## 7. PAGE 6 – DRILLTHROUGH DETAIL

| Visual | Type | Fields |
|--------|------|--------|
| Transaction Detail Table | Table | Date, AccountCategory, AccountSubCategory, AccountName, TransactionType, AmountUSD, Department |
| Account Filter | Slicer | AccountName |

Enable drillthrough filter: Income_Statement[AccountName]

---

## 8. DATA MODEL RELATIONSHIPS

| From Table | From Column | To Table | To Column | Cardinality | Direction |
|------------|-------------|----------|-----------|-------------|-----------|
| Calendar | Date | Income_Statement | Date | One-to-Many | Single |
| Calendar | Date | Balance_Sheet | Date | One-to-Many | Single |
| Calendar | Date | Cash_Flow | Date | One-to-Many | Single |
| Calendar | Date | Budget_Forecast | Date | One-to-Many | Single |
| Calendar | Date | Date (marked as date table) | — | — | — |

**Date Table:** Mark `Calendar` as a date table in Power BI (Table Tools → Mark as date table → Date column).

---

## 9. DATA SOURCES & CONNECTIONS

Import the following CSV files via **Get Data → Text/CSV**:

1. `data\Income_Statement.csv`
2. `data\Balance_Sheet.csv`
3. `data\Cash_Flow.csv`
4. `data\Calendar.csv`
5. `data\Budget_Forecast.csv`

**Storage Mode:** Import (recommended for performance). For real-time, switch to DirectQuery against a SQL database.

---

## 10. BUILD INSTRUCTIONS (STEP-BY-STEP)

1. **Install Power BI Desktop** (free from Microsoft Store or powerbi.com)
2. **Open Power BI Desktop** → Get Data → Text/CSV → import all 5 CSV files from `data\`
3. **Transform Data** (Power Query):
   - Change `Date` columns to Date type
   - Change `AmountUSD` / `BalanceUSD` / `BudgetAmountUSD` to Decimal Number
   - Set `Month`, `Quarter`, `Year` to Text where appropriate
   - Click Close & Apply
4. **Create Date Table Relationships** (Model view):
   - Drag `Calendar[Date]` to each fact table's `Date` column (1:Many)
5. **Mark Calendar as Date Table** → Table Tools → Mark as date table → `Date`
6. **Create DAX Measures**: Copy all measures from `dax\Financial_Measures.DAX` into New Measure
7. **Build Report Pages** following the visual specifications in Sections 2–7
8. **Format**: Use consistent color theme (e.g., Navy #1F3864, Teal #2E8B8B, Green #2ECC71, Red #E74C3C)
9. **Add Drillthrough**: Page 6 → add `AccountName` to drillthrough filters
10. **Publish**: Publish to Power BI Service (optional) for sharing with stakeholders

---

## 11. COLOR PALETTE (RECOMMENDED)

| Role | Hex | Usage |
|------|-----|-------|
| Primary | #1F3864 | Headers, titles |
| Secondary | #2E8B8B | Secondary bars |
| Success (Profit) | #2ECC71 | Positive variances |
| Danger (Loss) | #E74C3C | Negative variances |
| Warning | #F39C12 | Caution/KPI thresholds |
| Neutral | #95A5A6 | Background, gridlines |

---

## 12. FILE STRUCTURE

```
Financial Health Dashboard/
├── data/
│   ├── Calendar.csv
│   ├── Balance_Sheet.csv
│   ├── Cash_Flow.csv
│   ├── Income_Statement.csv
│   └── Budget_Forecast.csv
├── dax/
│   └── Financial_Measures.DAX
├── visuals/          (report page layout mockups - to be added)
└── docs/
    └── REPORT_SPECIFICATION.md  (this file)
```

---

## 13. KEY BUSINESS QUESTIONS ANSWERED

1. Is the business profitable? → Net Income, Net Profit Margin %
2. Is revenue growing? → Revenue Trend, Revenue YoY %
3. Can we pay short-term obligations? → Current Ratio, Working Capital
4. Are we over-leveraged? → Debt to Equity Ratio
5. Is cash flow healthy? → Net Cash Flow, Free Cash Flow
6. Are we meeting budget? → Budget Variance %, Actual vs Budget
7. What's the forecast for next month? → Revenue Forecast Next Month
8. Overall health? → Financial Health Score

---

**END OF SPECIFICATION**
