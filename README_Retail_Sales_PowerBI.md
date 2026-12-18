# Retail Sales Analytics Dashboard (Power BI)

An end-to-end, multi-page Power BI report analysing sales, profit, inventory, customers and salesperson performance for a fictional retail chain (FreshMart, Pakistan).

> **Note:** The dataset is a small sample/synthetic dataset created for learning and portfolio purposes. It is not real company data.

## Dashboard preview
![Executive Dashboard](screenshots/01_executive_dashboard.png)
![Sales Analysis](screenshots/02_sales_analysis.png)
![Inventory Analysis](screenshots/03_inventory_analysis.png)
![Customer Insights](screenshots/04_customer_insights.png)
![Salesperson Performance](screenshots/05_salesperson_performance.png)

## Business questions answered
- Which categories, brands and products drive the most revenue and profit?
- How do sales trend month by month, and which cities/regions perform best?
- Which products are running low on stock (<= 10 units) and what is the stock value?
- Who are the top customers, and how do age groups and membership tiers differ?
- Which salespersons are hitting their targets?

## Report pages
| Page | What it shows |
|---|---|
| Executive Dashboard | KPIs (revenue, profit, total orders), brand treemap, monthly trend, sales by city/region/category, slicers |
| Sales Analysis | Category trend (ribbon chart), profit vs revenue scatter, top products and customers |
| Inventory Analysis | Stock value, products running out, product tables |
| Customer Insights | Customer trend, membership split, sales by age |
| Salesperson Performance | Revenue, profit, average order value, profit margin %, target achievement gauge |

## Data model
Star schema: **Sales** (fact) connected to **Products, Customers, Stores, Salespersons** (dimensions).
Source file: `data/Retail_Sales_Dataset_Sample.xlsx`

## Key DAX measures
```DAX
Stock Value = SUMX(Products, Products[Quantity] * Products[Cost Price])
Products Running Out = CALCULATE(DISTINCTCOUNT(Products[Product ID]), Products[Quantity] <= 10)
```
(Add your revenue, profit, profit margin %, average order value and target achievement % measures here.)

## Tools
Power BI Desktop, DAX, Power Query, Excel

## Files
- `RetailSale_PowerBI.pbix` - the report (open with Power BI Desktop)
- `data/` - source dataset
- `screenshots/` - dashboard images

## Author
**Minahil** - Data Science student | Python, SQL, Power BI
LinkedIn: <your-link> 
