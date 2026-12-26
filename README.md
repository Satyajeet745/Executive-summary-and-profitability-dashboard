# Excel Sales Dashboard: Executive Summary & Profitability

An interactive Microsoft Excel dashboard that analyses sales and profitability across European markets, using PivotTables, PivotCharts, slicers and a map chart.

## 1. Project Overview
This project turns order-level sales records into a single interactive dashboard. It brings together revenue, cost, profit, sales channel, region, and country information so that sales performance can be reviewed quickly without going through raw rows.

## 2. Project Objectives
- Monitor key sales KPIs (revenue, COGS, gross profit, margin, units, orders)
- Track monthly revenue and gross profit
- Compare revenue by country, region and sales channel
- Filter results by product category, country and quarter
- Present the analysis in one navigable dashboard

## 3. Dataset
The dataset has 2,707 order records for 2026, covering 17 countries, 4 regions, 4 sales channels, 5 product categories and 20 products.

| Column | Description |
|---|---|
| ID | Record identifier |
| Order Date | Date of the order |
| Region, Country | Customer geography |
| Sales Channel | Online Store, Retail Partners, Marketplace or Corporate |
| Customer Type | New, Returning or Business |
| Product Category, Product | What was sold |
| Units Sold, Unit Price, Discount % | Sales details |
| Unit Cost, COGS | Cost details |
| Revenue, Gross Profit, Gross Margin % | Performance measures |
| Year, Quarter, MonthNo, Month | Time fields |

## 4. Data Quality Checks
- No missing values or duplicate rows
- Revenue = Units Sold × Unit Price × (1 − Discount %)
- COGS = Units Sold × Unit Cost
- Gross Profit = Revenue − COGS

## 5. Data Analysis
PivotTables summarise the data by month, country, region and sales channel. These feed the PivotCharts and KPI cards on the dashboard.

## 6. Dashboard Features
- **KPI cards:** Total Revenue, Gross Profit, Gross Profit Margin, Units Sold, Orders and COGS
- **Line chart:** Monthly revenue and gross profit
- **Bar chart:** Top 5 countries by revenue
- **Pie charts:** Revenue share by sales channel and by region
- **Map chart:** Revenue by country
- **Slicers:** Product Category, Country and Quarter
- **Navigation buttons:** All Pivot Tables and Sales Data

## 7. Key KPIs
| KPI | Value | Why it matters |
|---|---|---|
| Total Revenue | $645,223 | Overall sales volume |
| COGS | $348,839 | Direct cost of goods sold |
| Gross Profit | $296,384 | Earnings after direct costs |
| Gross Profit Margin | 45.94% | Profitability of sales |
| Units Sold | 6,698 | Product demand |
| Total Orders | 2,707 | Order volume |

## 8. Key Insights
- June is the strongest month ($69.5K revenue) and February the weakest ($35.6K).
- Q2 has the highest quarterly revenue ($182.4K) and Q1 the lowest ($119.4K).
- Online Store contributes about 40% of revenue, followed by Corporate at 28%.
- Western Europe (31%) and Central Europe (30%) lead the regions.
- United Kingdom ($74.4K) and Germany ($70.0K) are the top countries.
- Camping earns the most revenue ($198.5K) but has the lowest category margin (42.8%).
- Gross margin falls from 49.6% with no discount to 38.7% at a 20% discount.

## 9. Tools & Technologies
| Tool | Purpose |
|---|---|
| Microsoft Excel | Core platform |
| PivotTables | Data summarisation |
| PivotCharts and Map Chart | Visualisation |
| Slicers | Interactive filtering |

## 10. Dashboard Preview
<img width="1297" height="755" alt="Final Dashbourd Snapshot " src="https://github.com/user-attachments/assets/44f32568-5106-4af4-b6bf-96e419c75452" />



## 11. Project Workflow
```
Sales Data → PivotTables → PivotCharts → Dashboard → Insights
```

## 12. Skills Demonstrated
- PivotTable and PivotChart analysis
- KPI card design
- Interactive filtering with slicers
- Dashboard layout and navigation
- Sales and profitability analysis

## 13. Project Structure
```
Excel-Sales-Dashboard/
├── Excel Sales Dashboard.xlsx
├── dashboard.png
└── README.md
```

## 14. How to Use
1. Download `Excel Sales Dashboard.xlsx`.
2. Open it in desktop Microsoft Excel.
3. Go to the **Dashboard** sheet.
4. Use the slicers to filter the data.

## 15. Future Improvements
- Profit analysis by discount level and product
- Sales Channel and Customer Type slicers
- Year-over-year comparison when more data is available

## 16. Conclusion
This project shows how raw sales data can be turned into an interactive Excel dashboard that highlights revenue, profitability and regional performance.
