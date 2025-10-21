# E-Commerce Sales Analysis

This project analyzes an e-commerce dataset to uncover key sales insights, customer behavior, and revenue trends using Python (Pandas, Matplotlib, Seaborn) and Power BI.

# Project Overview
- Cleaned and prepared raw e-commerce transaction data.
- Created visualizations to show revenue trends and top countries.
- Built an interactive Power BI dashboard for better data storytelling.


# Dataset
- Source: [E-commerce Transactions Dataset (Kaggle)](https://www.kaggle.com/datasets/carrie1/ecommerce-data)
- Rows: 541,909
- Key columns: `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`


# Tools Used
- Python → Data Cleaning & Visualization
- Pandas, Matplotlib, Seaborn → Data analysis and chart  
- Power BI → Dashboard Creation  
- Excel → Initial Data Inspection

# Data Cleaning
Steps performed:
1. Removed missing values and duplicates.
2. Converted date columns to proper datetime format.
3. Calculated total revenue (`Quantity × UnitPrice`).
4. Filtered out canceled transactions and invalid entries. 


# Python Visualizations

## Monthly Revenue Trend
[Monthly Revenue](visuals/monthly_revenue_trend.png)
 Insight: Revenue peaked in late 2011, showing seasonal growth.

## Top 10 Countries by Revenue
[Top 10 Countries](visuals/topcountries_by_revenue.png)
 Insight: The United Kingdom contributed the most to total sales.

## Quantity vs Revenue
[Quantity vs Revenue](visuals/quantity_vs_revenue.png)
 Insight: Higher quantities correlate with higher total revenue.


## Power BI Dashboard
Includes KPIs, country revenue, product performance, and monthly trends.  
  File: `ecommerce_dashboard.pbix`


##  Key Insights
- UK is the highest revenue-generating country.  
- Strong sales during Q4 2011 (holiday season).  
- Paper craft products sold in high quantities.  
- Positive correlation between quantity and revenue.
  
# Files in This Repository
Ecommerce_Analysis_Project/
│
├── Data/
│ ├── ecommerce_raw.csv
│ └── ecommerce_cleaned.csv
│
├── Visuals/
│ ├── monthly_revenue.png
│ ├── top_countries_by_revenue.png
│ └── quantity_vs_revenue.png
│
├── notebook
| ├── ecommerce_analysis.ipynb
├──Dashoards
|  ├── ecommerce_dashboard.pbix
└── README.md

## Contact
*Blessing Mmesoma*  
Data Analyst in training  
[LinkedIn Profile](https://www.linkedin.com/in/mmesoma-oketa-36a15a334)
