# Sales and Profit Analysis | Excel Dashboard 📊

A portfolio project focused on **sales performance, profitability, customer behavior, and business insights** using Microsoft Excel. This repository contains two sales-analysis workbooks: an interactive sales and profit dashboard and a separate analysis exercise covering basic, intermediate, and advanced business questions.

## Project Overview

The goal of this project is to turn transaction-level sales data into useful business insights. Using Excel, the workbooks explore revenue, costs, profits, product categories, customers, geographic trends, and sales performance over time.

## Datasets and Workbooks

| File | Description |
| --- | --- |
| `Sales and Profit Dashboard Data.xlsx` | Contains transaction data, supporting analysis sheets, pivot tables, and a dashboard worksheet. The main `DATA` sheet has **8,314 sales records** with fields such as order date, customer, state, category, sub-category, product, sales, quantity, profit, month, and year. |
| `Sales-Export_2019-2020(1).xlsx` | Contains **1,000 transaction records** for 2019–2020 and worksheets titled `Basic Data analysis`, `Intermediate level`, and `Advanced level`. Includes country, order value (EUR), cost, date, category, customer, sales manager, sales rep, device, order ID, profit, and profit margin. |

> **Note:** These workbooks contain distinct datasets and should not be assumed to share the same reporting period, currency, or definitions. The dashboard workbook includes an Excel `DASHBOARD` sheet; some visuals may rely on Excel-specific chart, pivot, or slicer features.

## Tools and Skills

- **Microsoft Excel** — spreadsheet analysis and dashboards
- **Pivot tables** — summarizing metrics by period, category, and geography
- **Charts and visualizations** — interpreting sales and profit patterns
- **Business analysis** — revenue, profit, costs, margins, and customer contributions

## Key Analyses

### 1. Sales and Profit Dashboard

- Total sales and total profit
- Profit trends by year and product category
- Sales by product sub-category
- Customer activity across years
- State-level and customer-level transaction data

### 2. Sales Export Analysis (2019–2020)

**Basic analysis**
- Total revenue, cost, and profit
- Annual and category-level sales comparisons
- Average sales per order

**Intermediate analysis**
- Profit and profit margin by country
- Top revenue- and profit-generating categories
- Average profit per order

**Advanced analysis**
- Highest- and lowest-margin categories
- Revenue concentration among top customers and orders
- Country–category profitability
- Profitability by device type and sales manager

## Example KPIs

| Metric | Calculation |
| --- | --- |
| Total Revenue | Sum of sales or order values |
| Total Profit | Sum of profit |
| Total Cost | Sum of costs (where available) |
| Profit Margin (%) | `Total Profit / Total Revenue × 100` |
| Average Order Value | `Total Revenue / Number of Orders` |

> **Important:** For aggregated profit margin, divide total profit by total revenue rather than simply summing individual margin percentages.

## Repository Structure

```text
sales-and-profit-analysis/
├── README.md
├── Sales and Profit Dashboard Data.xlsx
└── Sales-Export_2019-2020(1).xlsx
```

## How to Explore the Project

1. Download or clone this repository.
2. Open either `.xlsx` file in **Microsoft Excel**.
3. In `Sales and Profit Dashboard Data.xlsx`, open the `DASHBOARD` worksheet to explore the visual report and `PIVOT TABLE` to review summaries.
4. In `Sales-Export_2019-2020(1).xlsx`, explore the `Basic Data analysis`, `Intermediate level`, and `Advanced level` worksheets for the analytical exercises and results.
5. If needed, refresh Excel pivot tables or data connections after opening the file.

## Business Value

This project demonstrates how spreadsheet analysis can support decisions about:

- Sales growth and seasonal performance
- Product categories contributing most to revenue and profit
- Profitable and unprofitable customer segments
- Geographic performance differences
- Customer concentration and sales-team effectiveness

## Possible Future Improvements

- Add a consolidated KPI summary with consistent data definitions.
- Document the source and cleaning steps for each dataset.
- Add dashboard screenshots to the repository.
- Rebuild selected visuals in Power BI or Python.

## Author

Created as a **data analysis and Excel dashboard portfolio project**.

---

⭐ If you find this project useful, consider starring the repository.
