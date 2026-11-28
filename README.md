# AlphaWave-V
Consumer and product Analytics on Global Super Store Data.

An end-to-end Data Analysis project using the Global Superstore dataset to explore sales performance, customer purchasing behavior, profitability, product performance, and shipping operations. The project applies Python-based data analysis and visualization, generates management reporting outputs, and prepares structured analytical tables for Power BI dashboard development.

## About Dataset
Dataset: Global Superstore Dataset.

Records: 51,290 sales transactions.

Customers: 1,590 unique customers.

Countries: 147 countries.

Time Period: 2011–2014.

Format: CSV.

The dataset contains sales transactions, customer information, product details, geographical information, discounts, profits, and shipping details.

Context
Shopping online is currently the need of the hour. Because of this COVID, it's not easy to walk in a store randomly and buy anything you want. I this I am trying to understand a few things like

Customers Analysis
Profile the customers based on their frequency of purchase - calculate frequency of purchase for each customer
Do the high frequent customers are contributing more revenue
Are they also profitable - what is the profit margin across the buckets
Which customer segment is most profitable in each year.
How the customers are distributed across the countries- -
Product Analysis
Which country has top sales?
Which are the top 5 profit-making product types on a yearly basis
How is the product price varying with sales - Is there any increase in sales with the decrease in price at a day level
What is the average delivery time across the counties - bar plot

## Tech Stack
Programming Language: Python

Data Analysis: Pandas, NumPy

Data Visualization: Matplotlib, Seaborn

Environment: Jupyter Notebook

Business Intelligence: Power BI (Data Preparation & Handover)

## Repository Structure

Global-Superstore-Data-Analysis/
│
├── Final_Project.ipynb
│
├── Global_Superstore2.csv
│
├── Key files for creating a dashboard/
│   ├── dim_customer.csv
│   ├── dim_date.csv
│   ├── dim_product.csv
│   ├── fact_sales.csv
│   └── order_shipping.csv
│
├── powerbi_handover/
│   ├── customer_stats.csv
│   ├── dim_customer.csv
│   ├── dim_date.csv
│   ├── dim_product.csv
│   ├── fact_sales.csv
│   ├── model_validation.csv
│   ├── order_shipping.csv
│   ├── product_attribute_conflicts.csv
│   └── product_id_name_conflicts.csv
│
└── project_outputs/
    ├── figures/
    │   └── chart_01.png ... chart_13.png
    │
    ├── reports/
    │   └── Global_Superstore_Executive_Report.html
    │
    └── tables/
        └── Analytical Summary CSV Files

## Project Workflow

### 1. Data Loading & Exploration

Imported the dataset using Pandas.

Explored dataset dimensions, columns, and data types.

Examined descriptive statistics and unique values.

Identified missing values and duplicate records.

### 2. Data Cleaning & Preparation

Converted Order Date and Ship Date into datetime format.

Calculated shipping duration in days.

Checked invalid shipping dates and negative shipping durations.

Removed the Postal Code column.

Prepared the dataset for further analysis.

### 3. Data Analysis & Visualization

The project addresses nine main business questions:

1- Customer Purchase Frequency: Analyze customer purchasing behavior and classify customers into frequency segments.

2- Revenue Contribution: Determine how much revenue each customer frequency segment generates.

3- Customer Profitability: Compare total profit and profit margins across customer segments.

4- Yearly Customer Performance: Identify the most profitable customer segments for each year.

5- Customer Distribution: Analyze customer distribution across countries and markets.

6- Country Sales Performance: Identify the countries generating the highest sales.

7- Product Profitability: Identify the top five most profitable product sub-categories annually.

8- Price & Sales Relationship: Examine the relationship between realized product prices and daily sales.

9- Shipping Performance: Analyze average order-to-ship time across countries.

## Key Findings & Business Insights

### 1. Overall Business Performance

KPI | Result
| ----------- | ----------- |
| Total Sales | $12,642,501.91 |
| Total Profit | $1,467,457.29|
| Overall Profit Margin | 11.61%|
| Unique Customers | 1,590|
| Unique Customer-Orders | 25,753 |
| Countries | 147 |
| Average Order-to-Ship Time |3.97 Days |


