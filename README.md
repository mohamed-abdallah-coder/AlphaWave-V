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

