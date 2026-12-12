# Smart Sales Analytics & Revenue Intelligence Platform

## 1. Project Overview

Smart Sales Analytics & Revenue Intelligence is an end-to-end Data Engineering project built using Databricks, PySpark, Delta Lake and SQL.

The platform processes historical retail transaction data and converts raw sales records into meaningful business insights through a Bronze-Silver-Gold architecture.

## 2. Problem Statement

Retail businesses need to understand sales performance, revenue trends, product performance and regional sales.

This project provides a centralized analytics solution to clean, transform and analyze retail transaction data.

## 3. Dataset

- Source: UCI Online Retail Dataset
- Records: 541,909 original records
- Period: December 2010 – December 2011
- Format: Excel
- Source: https://archive.ics.uci.edu/dataset/352/online+retail

## 4. Technology Stack

- Databricks
- Python
- PySpark
- SQL
- Delta Lake
- Unity Catalog
- Databricks AI/BI Dashboards
- GitHub

## 5. Data Engineering Architecture

### Bronze Layer
- Ingested raw retail transaction data.
- Stored original records in a Delta table.
- Table: `bronze_sales`

### Silver Layer
- Converted columns into appropriate data types.
- Removed cancelled transactions.
- Removed invalid quantities and prices.
- Removed exact duplicate records.
- Handled missing CustomerID values.
- Calculated transaction revenue.
- Table: `silver_sales`

### Gold Layer

Created five business analytics tables:

1. `gold_sales_kpi`
2. `gold_product_performance`
3. `gold_region_performance`
4. `gold_daily_revenue`
5. `gold_data_quality`

## 6. Dashboard Features

- Total Revenue
- Total Orders
- Total Units Sold
- Average Order Value
- Unique Customers
- Daily Revenue Trend
- Top 10 Products by Revenue
- Country-wise Revenue

## 7. Data Validation

Validated dashboard results against SQL aggregations from the Silver layer.

- KPI validation: Passed
- Product performance validation: Passed
- Country performance validation: Passed

## 8. Limitations

- The project uses historical retail data, not a live sales feed.
- Inventory monitoring and stock alerts are outside the current project scope.
- Dashboard results represent the historical dataset period.

## 9. Future Enhancements

- Incremental sales data ingestion.
- Automated data quality monitoring.
- Advanced sales forecasting.
- GenAI-powered business insights.
- More interactive dashboard filters.

## 10. Project Objective

To demonstrate an end-to-end Data Engineering workflow involving data ingestion, transformation, Delta Lake storage, SQL analytics, validation and business intelligence.