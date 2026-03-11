# E-Commerce Sales Performance Dashboard

## Project Overview
This project analyzes an e-commerce retail dataset to identify key sales trends, top-performing products, and valuable customers. The dashboard was built using Power BI to provide interactive business insights.

## Tools Used
- Excel (Data Cleaning)
- Python – Jupyter Notebook (Data Analysis & Feature Engineering)
- Power BI (Data Visualization)

## Dataset
The dataset contains over 500,000 transactional records from an online retail store.

Dataset Source:
UCI Machine Learning Repository – Online Retail Dataset  
https://archive.ics.uci.edu/ml/datasets/Online+Retail

## Data Preparation
The dataset was cleaned and prepared using the following steps:

1. Removed duplicate records
2. Removed negative quantity values (returns)
3. Handled missing customer IDs
4. Created calculated fields:
   - **Revenue = Quantity × Unit Price**
   - **Year-Month column** for time-based analysis

Python (Jupyter Notebook) was used for exploratory data analysis and to generate insights before building the dashboard.

## Dashboard Features

### Key KPIs
- Total Revenue
- Total Orders
- Total Customers
- Average Order Value

### Visual Insights
- Revenue Trend by Month
- Sales by Country
- Top Products by Revenue
- Top Customers by Revenue

### Interactive Filters
- Year
- Month
- Country
- Customer
- Product
- Quantity

These filters allow users to dynamically explore sales performance.

## Key Insights
- The United Kingdom generates the highest share of revenue.
- A small number of products contribute a large portion of total sales.
- A few high-value customers drive a significant share of revenue.
- Sales trends show seasonal variations across months.

