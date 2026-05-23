# 📊 Retail Sales Dashboard — Power BI

Interactive 3-page business intelligence dashboard analyzing **10,700+ retail transactions** across 5 product categories, 5 regions, and 3 sales channels over a 3-year period (2022–2024).

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-4CAF50?style=flat)

---

## 📸 Dashboard Preview

### Page 1 — Executive Summary
![Executive Summary](screenshots/01_executive_summary.png)

### Page 2 — Sales Performance
![Sales Performance](screenshots/02_sales_performance.png)

### Page 3 — Profitability Analysis
![Profitability Analysis](screenshots/03_profitability_analysis.png)

---

## Business Questions Answered

| # | Question | Page |
|---|----------|------|
| 1 | What is the total revenue, profit and average order value? | Executive Summary |
| 2 | Which product category drives the most revenue? | Executive Summary |
| 3 | Which are the top 5 products by revenue? | Executive Summary |
| 4 | How does revenue compare month-by-month across years? | Executive Summary |
| 5 | Which region generates the most sales? | Sales Performance |
| 6 | What is the revenue split by sales channel? | Sales Performance |
| 7 | What seasonal patterns exist in the data? | Sales Performance |
| 8 | How much did revenue grow year-over-year? | Sales Performance |
| 9 | Which category has the highest profit margin? | Profitability Analysis |
| 10 | Is there a trade-off between volume and margin by category? | Profitability Analysis |

---

## Key Findings

- **Electronics** generates **68% of total revenue** ($4.1M of $6.1M) but carries the lowest margin (~24%), making it a high-volume, low-margin category
- **Beauty** achieves the highest margin (~56%) but represents only 6% of revenue — a high-margin, niche category
- **Revenue grew consistently**: +7% from 2022→2023 and +7% from 2023→2024, showing healthy and stable business growth
- **Seasonality is strong**: July–October consistently outperforms the rest of the year across all three years
- **Online channel** leads with 45% of revenue but carries a slightly lower margin than physical stores due to promotional discounts
- **Overall margin (30%)** sits below the 40% target, driven down by the heavy weight of Electronics in the revenue mix

---

## Technical Implementation

### Data Model
- **Fact table:** `retail_sales_dataset` (10,709 rows)
- **Dimension table:** `Calendar` (generated via DAX)
- **Relationship:** Calendar[Date] → retail_sales_dataset[date] (1:Many)

### DAX Measures

```dax
Total Revenue    = SUM(retail_sales_dataset[revenue_net])
Total Profit     = SUM(retail_sales_dataset[gross_profit])
Total Orders     = DISTINCTCOUNT(retail_sales_dataset[order_id])
Total Units      = SUM(retail_sales_dataset[quantity])
Avg Order Value  = DIVIDE([Total Revenue], [Total Orders])
Avg Margin %     = DIVIDE([Total Profit], [Total Revenue])
Revenue LY       = CALCULATE([Total Revenue], DATEADD(Calendar[Date], -1, YEAR))
Revenue YoY %    = DIVIDE([Total Revenue] - [Revenue LY], [Revenue LY])
```

### Visualizations Used
- KPI Cards, Line Chart, Donut Chart, Horizontal Bar Chart
- Matrix with conditional formatting (heatmap)
- Clustered Bar Chart (actual vs prior year)
- Scatter Chart (revenue vs margin by category)
- Table with data bars and color scale
- Gauge with target line

---

## Repository Structure

```
retail-sales-dashboard/
├── data/
│   └── retail_sales_dataset.csv     # 10,709 transactions, 18 columns
├── screenshots/
│   ├── 01_executive_summary.png
│   ├── 02_sales_performance.png
│   └── 03_profitability_analysis.png
├── retail_sales_dashboard.pbix       # Power BI report file
└── README.md
```

---

## How to Open

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/retail-sales-dashboard.git
   ```
3. Open `retail_sales_dashboard.pbix` in Power BI Desktop
4. If prompted to refresh data, point the source to `data/retail_sales_dataset.csv`

---

## Dataset

Synthetic dataset built with realistic retail patterns:
- **Seasonality:** Q4 (Nov–Dec) generates ~38% of annual revenue
- **YoY growth:** consistent increase across 2022–2024
- **Category margins:** range from 24% (Electronics) to 56% (Beauty)
- **Channels:** Online (45%), Physical Store (35%), Mobile App (20%)

---

## 👤 Author

**Alejandro Gutierrez Viscay**  
Systems Engineering Student — UCEVA, Colombia  
 alejoguti337@gmail.com  
 [LinkedIn](https://www.linkedin.com/in/alejandrogutierrez-viscay-b47994336)

---

*Part of my data analysis portfolio. Open to feedback and suggestions.*
