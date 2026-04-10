# Sales Performance Dashboard

## Overview
An end-to-end sales analytics project analyzing 5,000+ retail transactions 
across 4 regions and 3 product categories using MySQL, Python, and Power BI.

## Tools & Technologies
- **MySQL Workbench** — data storage, querying, and aggregation
- **Python** (pandas, matplotlib) — data cleaning, analysis, and visualization
- **Power BI** — interactive dashboard with KPI cards and dynamic slicers

## Project Workflow
1. Loaded raw CSV data into MySQL database using Python (SQLAlchemy)
2. Wrote SQL queries to extract regional revenue, monthly trends, and product profit
3. Cleaned and transformed data using pandas — handled missing values, 
   created new columns (profit margin, year, month)
4. Generated 4-panel visualization using matplotlib
5. Built interactive Power BI dashboard connected

## Key Insights
- West region generates the highest total revenue
- Technology category has the best profit margin across all regions
- Sales peak significantly in Q4 every year
- Top 10 products contribute disproportionately to overall profit
