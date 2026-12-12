# Analytics Report & Insights: Superstore Sales Performance 2009–2012 (Task 5)

Data Analyst Internship – Yuva Intern | Manasi Laxmikant Hulke

A stakeholder-ready analytics report on the Superstore Sales dataset (8,399 order lines, 2009–2012): business objectives, KPI analysis, dashboard, insights, executive summary and prioritised recommendations.

![Dashboard](outputs/00_executive_dashboard.png)

## Key findings
- $14.92M sales, $1.52M profit, **10.2% margin**, and the margin fell to 9.19% in 2012
- **Furniture** makes up 34.7% of sales but earns only a 2.3% margin; Tables (−$99K) and Bookcases (−$34K) lose money
- **50.8%** of order lines are loss-making
- Discounts above 5% cut margin from about 12% to about 7.5–8%
- Delivery Truck shipments earn only a 4.3% margin

## Top recommendations
1. Reprice or reduce Tables and Bookcases
2. Cap standard discounts at 5%
3. Add a delivery surcharge for truck-shipped furniture

## Files
- `superstore_analytics_report.ipynb` – full analysis
- `data/superstore_sales.csv` – dataset (source: curran/data on GitHub)
- `outputs/` – dashboard, charts, KPI and sub-category tables

## Run
```bash
pip install -r requirements.txt
jupyter notebook superstore_analytics_report.ipynb
```
