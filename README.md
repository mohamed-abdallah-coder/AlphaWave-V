# AlphaWave-V
Consumer and product Analytics on Global Super Store Data.

An end-to-end Data Analysis project using the Global Superstore dataset to explore sales performance, customer purchasing behavior, profitability, product performance, and shipping operations. The project applies Python-based data analysis and visualization, generates management reporting outputs, and prepares structured analytical tables for Power BI dashboard development.

## Project Idea

The objective of this project is to analyze the Global Superstore dataset to understand business performance, customer purchasing behavior, product profitability, and shipping operations.

The project aims to transform raw sales data into meaningful business insights that help businesses make data-driven decisions, identify profitable customer segments, improve sales performance, and optimize operational efficiency.

## Team Members

Name | Role
| ----------- | ----------- |
| Mohamed Abdallah Fikry Abdallah | Collected the raw dataset and performed initial inspection in Excel, cleaned data, handled missing values, removed duplicates, and standardized formats using Python (Pandas), then analyzed and visualized results with NumPy, Matplotlib, and Seaborn; and exported outputs to Excel. |
|Ahmed Ismail Abdalla Ismail | Conducted exploratory data analysis (EDA) using Python (Pandas, NumPy) and Excel Pivot Tables to identify trends, correlations, and key business metrics.|
|Nabil Mostafa Said Ali |Built the data model, wrote DAX measures, and designed interactive Power BI dashboards and visuals to present key insights and KPIs clearly.|
| Ahmed Samir Abdelfattah Abdelrahman | alidated analytical outputs across Excel, Python, and Power BI; synthesized key findings into actionable business recommendations and prepared the final presentation.|

## Work Plan

The project was divided into the following phases

Phase | Tasks
| ----------- | ----------- |
| Phase 1 | Dataset collection and understanding |
| Phase 2 | Data exploration and initial assessment |
| Phase 3 | Data cleaning and preprocessing |
| Phase 4 | Exploratory Data Analysis (EDA) |
| Phase 5 | Business analysis and visualization |
| Phase 6 | KPI identification and business insights |
| Phase 7 | Power BI data model preparation |
| Phase 8 | Final documentation and project delivery |

## Roles & Responsibilities

The project activities include:

Data Collection: Understanding and preparing the source dataset.

Data Cleaning: Handling missing values, duplicates, data types, and inconsistencies.

Data Analysis: Investigating customer behavior, sales trends, product profitability, and shipping performance.

Data Visualization: Creating charts and visual representations to communicate findings.

Power BI Preparation: Preparing fact and dimension tables for business intelligence reporting.

Documentation: Preparing the final analytical report and project documentation.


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

```text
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
```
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

## Key Performance Indicators (KPIs)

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

### 2. Customer Segmentation & Revenue

Frequent customers generated approximately 89% of total revenue.

Frequent customers contributed approximately 91.4% of total profit.

The Frequent segment contained 875 customers.

Frequent customers represented the largest revenue-generating segment.

Business Recommendation: Prioritize customer retention strategies and loyalty programs for frequent customers.

### 3. Geographic Sales Performance

The United States ranked first in total sales, generating approximately $2.30 million.

APAC was the highest-performing market, with approximately $3.59 million in sales.

Geographic profitability should be evaluated alongside sales volume.

Business Recommendation: Focus on high-performing markets while investigating profitability differences across countries.

### 4. Product Profitability

Copiers was the most profitable product sub-category overall.

Copiers generated approximately $104,048.54 in profit during 2014.

Phones and Bookcases were also among the strongest profit-generating sub-categories.

Business Recommendation: Review product availability, pricing, and marketing investment for high-profit product categories.

### 5. Price & Sales Relationship

Pearson correlation: 0.3285.

Spearman correlation: 0.4825.

The analysis identified a positive association between daily weighted realized prices and sales.

This relationship indicates association, not causation.

### 6. Shipping Performance

Average order-to-ship time across all customer-orders was approximately 3.97 days.

Shipping performance by shipping mode:

Shipping Mode |Average Days
| ----------- | ----------- |
| Same Day | 0.04 |
| First Class | 2.19|
|Second Class | 3.22|
| Standard Class | 5.01|

South Sudan recorded the highest country average at 5.5 days, based on only two customer-orders.

Business Recommendation: Monitor shipping performance and investigate operational delays in countries with consistently longer processing times.

## Power BI Data Model Preparation

The project includes prepared analytical tables for Power BI.

Fact Table

fact_sales.csv

Dimension Tables

dim_customer.csv

dim_product.csv

dim_date.csv

Additional Table

order_shipping.csv

Data Model Validation

The project includes:

Primary key uniqueness checks.

Referential integrity validation.

Customer, product, and date dimension validation.

Order-level key validation.

Product attribute conflict reports.

The source Order ID is not globally unique. Therefore, a composite Order Key based on Customer ID and Order ID is used for order-level analysis.

The prepared tables are designed to support a Star Schema model in Power BI.

## Key Deliverables

Jupyter Notebook containing the complete analysis.

Cleaned and prepared analytical dataset.

13 generated data visualization charts.

Executive Management Report in HTML format.

Exported analytical summary tables.

Power BI-ready Fact and Dimension tables.

Data model validation and audit files

## How to Reproduce

1. Install Required Libraries

pip install pandas numpy matplotlib seaborn jupyter

2. Open Jupyter Notebook

jupyter notebook

3. Run the Analysis

Place Final_Project.ipynb and Global_Superstore2.csv in the same project directory.

Open the notebook.

Execute the cells sequentially.

Review the generated charts, analytical tables, and management report.

4. Power BI Preparation

Import the prepared CSV files from the powerbi_handover folder into Power BI Desktop and configure the relationships according to the model validation and relationship guidance in the notebook.


## Business KPIs

Total Sales

Total Profit

Profit Margin

Revenue Contribution by Customer Segment

Customer Purchase Frequency

Sales by Country and Market

Product Profitability

Average Order-to-Ship Time

## Project Objective

The main objective of this project is to transform raw sales data into meaningful business insights, understand customer purchasing behavior, evaluate business profitability, identify sales opportunities, and prepare reliable analytical data for business intelligence reporting.


This project demonstrates practical Data Analyst skills in data exploration, data cleaning, business analysis, data visualization, and Power BI data preparation.


## Instructor

Amr Ayyad


## Project Files

https://drive.google.com/drive/folders/1Qa4lZU4q4uDZEBiH6r5dSUy7hXZne2R0?usp=sharing



