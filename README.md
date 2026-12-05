# Analysis-of-the-Financial-Stability-of-Companies-in-the-S-P-500
Analyzed 18 S&P 500 companies across the Retail, Technology, Energy and Consumer Goods sectors, using five years of financial statements. Cleaned and processed the data, calculated financial ratios, and compared companies' financial condition and trends over time using SQL and Python. Built an interactive Power BI dashboard to visualize the insights.

## Business Questions

1. **Profitability:** Which companies are the most profitable in each sector (net margin, EBIT margin, ROA, ROE)?
2. **Liquidity:** Which companies can best cover their short-term obligations (current, quick and cash ratios)?
3. **Leverage:** How much debt do companies carry, and whose debt grew faster than their equity or assets?
4. **ROE drivers:** Is a high ROE explained by operating margin, asset efficiency or financial leverage (5-factor DuPont analysis)?
5. **Efficiency:** How effectively do companies use their assets, inventory and receivables (asset turnover, inventory turnover, DSO, DIO)?
6. **Market valuation:** Which companies are the cheapest or most expensive relative to their sector (P/E, P/B, EV/EBITDA, dividend yield)?
7. **Trends and benchmarks:** How have these ratios changed over time, and how does each company compare with its sector median?

## Project Structure

```text
Analysis-of-the-Financial-Stability-of-Companies-in-the-S-P-500/
├── dataset/
│   ├── processed/                  # Cleaned datasets ready for analysis
│   │   ├── balance_cleaned.csv
│   │   ├── cashflow_cleaned.csv
│   │   ├── companies_cleaned.csv
│   │   ├── income_cleaned.csv
│   │   └── prices_cleaned.csv
│   └── raw/                        # Original raw data files
│       ├── balance.csv
│       ├── cashflow.csv
│       ├── companies.csv
│       ├── income.csv
│       └── prices.csv
├── images/                         # Dashboard screenshots and visual assets
│   ├── dashboard-1.png
│   ├── dashboard-2.png
│   ├── dashboard-3.png
│   ├── dashboard-4.png
│   └── dashboard-5.png
├── notebooks/                      # Jupyter notebooks for data pipeline and analysis
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda.ipynb
│   └── 04_statistical_tests.ipynb
├── sql/                            # SQL scripts for database setup and financial ratios
│   ├── 00_init_db.sql
│   └── 01_ratios.sql
├── .gitignore
├── LICENSE
├── README.md
└── dashboard.pbix                  # Power BI interactive dashboard
```

## Tech Stack

| Tool | Purpose |
|------|---------|
| **SimFin** | Source of financial statements, share prices and company data |
| **Python** (pandas, SQLAlchemy, pyodbc, matplotlib) | Data collection, cleaning, validation and exploratory analysis |
| **SQL Server** (T-SQL) | Database, tables and views for ratio calculation |
| **Power BI** (DAX) | Interactive dashboard with sector and company benchmarks |
| **Git & GitHub** | Version control and project documentation |

## Dashboard

![Liquidity dashboard](images/dashboard-1.png)

![Profitabillity dashboard](images/dashboard-2.png)

![Leverage dashboard](images/dashboard-3.png)

![Efficiency dashboard](images/dashboard-4.png)

![Market Value dashboard](images/dashboard-5.png)

## Data Source

### Where the data comes from
Financial data was collected with the [`simfin`](https://www.simfin.com) Python package, which provides standardized financial statements and share prices for US-listed companies.

| Dataset | Description | File |
|---------|-------------|------|
| Income statement | Revenue, operating income, interest expense, net income | `income.csv` |
| Balance sheet | Assets, liabilities, equity, debt, inventories | `balance.csv` |
| Cash flow statement | Operating cash flow, CapEx | `cashflow.csv` |
| Share prices | Daily close and adjusted close | `prices.csv` |

## Methodology

1. **Data collection:** Annual financial statements, daily share prices and company information were downloaded from SimFin.
2. **Data cleaning:** Kept only relevant columns; checked missing values, duplicates, year gaps, invalid values and the balance sheet identity; renamed columns to `snake_case`.
3. **Database:** Loaded the cleaned data into SQL Server tables and calculated ratios in views.
4. **Exploratory analysis:** Compared ratios across companies and sectors with trend and cross-sectional analysis; identified the top companies in each ratio category.
5. **Statistical tests:** (one line on what you tested, e.g. differences between sectors or the link between ratios)
6. **Benchmarking:** Compared each company with its sector median, the all-companies median, or its previous year.
7. **Visualization:** Built a Power BI dashboard with sector, company, period and benchmark filters.

## Financial Ratios Used
The ratios are used in three main approaches:
- **Trend analysis:** comparing a company's ratios across years to see how its financial position changes over time.
- **Cross-sectional analysis:** comparing companies with each other in the same year.
- **DuPont analysis (5-factor):** breaking ROE into five components to see what drives it.

| Category | Ratio | Formula |
|----------|-------|---------|
| Liquidity | Current Ratio | Current Assets / Current Liabilities |
| Liquidity | Quick Ratio | (Current Assets − Inventory) / Current Liabilities |
| Liquidity | Cash Ratio | Cash & Cash Equivalents / Current Liabilities |
| Profitability | Net Profit Margin | Net Income / Revenue |
| Profitability | EBIT Margin | EBIT / Revenue |
| Profitability | Return on Assets (ROA) | Net Income / Total Assets |
| Profitability | Return on Equity (ROE) | Net Income / Total Equity |
| Leverage | Debt-to-Equity | Total Interest-Bearing Debt / Total Equity |
| Leverage | Debt-to-Assets | Total Interest-Bearing Debt / Total Assets |
| Leverage | Equity Multiplier | Total Assets / Total Equity |
| Efficiency | Asset Turnover | Revenue / Total Assets |
| Efficiency | Inventory Turnover | COGS / Inventory |
| Efficiency | Days Sales Outstanding | Accounts Receivable / (Revenue / 365) |
| Efficiency | Days Inventory Outstanding | Inventory / (COGS / 365) |
| Market Value | Price-to-Earnings | Share Price / Earnings Per Share |
| Market Value | Price-to-Book | Share Price / Book Value Per Share |
| Market Value | EV / EBITDA | Enterprise Value / EBITDA |
| Market Value | Dividend Yield | Annual Dividends Per Share / Share Price |
| ROE decomposition | The 5-factor DuPont Formula | Tax Burden × Interest Burden × EBIT Margin × Asset Turnover × Equity Multiplier |

  

### Companies analyzed

| Category | Company Names |
|---|---|
| Retail | Walmart Inc., Target Corporation, The Kroger Co., The Home Depot, Inc., Lowe's Companies, Inc., Dollar General Corporation, Dollar Tree, Inc., Best Buy Co., Inc., Amazon.com, Inc. |
| Energy | Exxon Mobil Corporation, Chevron Corporation, ConocoPhillips, SLB Limited, Phillips 66 |
| Consumer Goods | The Coca-Cola Company, PepsiCo, Inc., Colgate-Palmolive Company, Mondelez International, Inc. |

