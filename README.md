FINANCIAL HEALTH DASHBOARD - README
====================================

PROJECT: Financial Health Dashboard (Power BI)
PURPOSE: Interactive dashboard analyzing an organization's financial status
         with real-time insights, designed for SMEs.
CREATED: 2026-12-26

====================================
1. WHAT'S INCLUDED
====================================

data/          - Sample financial data (CSV files)
   Income_Statement.csv    - Monthly revenue, COGS, expenses (Jan 2024 - Mar 2025)
   Balance_Sheet.csv       - Monthly assets, liabilities, equity snapshots
   Cash_Flow.csv           - Monthly operating, investing, financing cash flows
   Calendar.csv            - Date dimension table (2024-01-01 to 2025-03-31)
   Budget_Forecast.csv     - Budget (2024) and Forecast (2025 Q1) amounts

dax/           - DAX measure library
   Financial_Measures.DAX  - All DAX measures for KPIs, ratios, trends, forecasts

docs/          - Report specification & build guide
   REPORT_SPECIFICATION.md - Full page-by-page visual spec, data model, instructions

====================================
2. KEY REQUIREMENTS COVERED
====================================

✓ Visualize income statements  → Page 2 (Income Statement)
✓ Visualize balance sheets     → Page 3 (Balance Sheet)
✓ Visualize cash flows         → Page 4 (Cash Flow)
✓ Profitability trends over time → Revenue/Net Income trend charts, margin %
✓ Forecasting for budgeting    → Page 5 (Budget vs Forecast) + Revenue Forecast measure

====================================
3. HOW TO BUILD THE POWER BI REPORT
====================================

STEP 1: Install Power BI Desktop (free) from https://powerbi.com

STEP 2: Import Data
   Open Power BI Desktop → Get Data → Text/CSV
   Import all 5 files from the data/ folder.

STEP 3: Transform (Power Query)
   - Convert Date columns to Date type
   - Convert amount columns to Decimal Number
   - Close & Apply

STEP 4: Create Relationships (Model view)
   Calendar[Date] → Income_Statement[Date]  (One-to-Many)
   Calendar[Date] → Balance_Sheet[Date]     (One-to-Many)
   Calendar[Date] → Cash_Flow[Date]         (One-to-Many)
   Calendar[Date] → Budget_Forecast[Date]   (One-to-Many)

STEP 5: Mark Calendar as Date Table
   Table Tools → Mark as date table → Date column = Calendar[Date]

STEP 6: Create Measures
   Copy all measures from dax/Financial_Measures.DAX into New Measure in Power BI

STEP 7: Build Report Pages
   Follow docs/REPORT_SPECIFICATION.md for visual layout per page:
   - Page 1: Executive Overview
   - Page 2: Income Statement
   - Page 3: Balance Sheet
   - Page 4: Cash Flow
   - Page 5: Budget vs Forecast
   - Page 6: Drillthrough Detail

STEP 8: Format & Publish
   Apply color theme, add slicers, publish to Power BI Service (optional)

====================================
4. KEY MEASURES (SUMMARY)
====================================

Profitability:
   Total Revenue, Total COGS, Gross Profit, Gross Profit Margin %
   Operating Income (EBIT), Net Income, Net Profit Margin %

Balance Sheet:
   Total Assets, Total Liabilities, Total Equity
   Current Ratio, Quick Ratio, Working Capital, Debt to Equity Ratio

Cash Flow:
   Net Operating Cash Flow, Investing Cash Flow, Financing Cash Flow
   Net Cash Flow, Free Cash Flow

Forecasting:
   Total Budget, Total Forecast, Budget Variance %
   Revenue Forecast Next Month, Revenue YoY %, Revenue MoM %

====================================
5. FILE STRUCTURE
====================================

Financial Health Dashboard/
├── data/
│   ├── Calendar.csv
│   ├── Balance_Sheet.csv
│   ├── Cash_Flow.csv
│   ├── Income_Statement.csv
│   └── Budget_Forecast.csv
├── dax/
│   └── Financial_Measures.DAX
└── docs/
    └── REPORT_SPECIFICATION.md

====================================
6. SUPPORT
====================================

Replace the CSV files with your own financial data (same column structure)
to adapt this dashboard to your organization. The DAX measures and report
specification will work with any data following the same schema.

====================================
END OF README
====================================
