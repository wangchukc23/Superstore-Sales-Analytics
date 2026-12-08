# Superstore Sales Performance Analytics

### End-to-End Business Intelligence | Python | SQL | Power BI

An end-to-end business analytics project transforming retail transaction data into actionable business insights through data preparation, SQL analysis, data modeling, interactive Power BI dashboards, and executive reporting.

This project analyzes sales performance, product profitability, customer purchasing behavior, and regional performance using the Sample Superstore dataset. The objective is to identify business performance patterns, uncover profitability opportunities, and provide data-driven recommendations to support management decision-making.

---

## 1. Project Overview

Retail organizations need more than sales figures to understand business performance. They need to identify profitable products, evaluate customer purchasing behavior, monitor regional performance, and recognize areas requiring management attention.

This project addresses these business needs through an integrated analytics workflow using Python, SQL, and Microsoft Power BI.

The final deliverable includes:

- Data cleaning and quality assessment using Python.
- Database analysis and business queries using SQL.
- Data modeling and KPI development using DAX.
- Three interactive Power BI dashboard pages.
- Business performance analysis and executive reporting.

## 2. Power BI Dashboard Preview

The project includes three interconnected dashboard pages designed to provide management with different levels of business performance analysis.

### 2.1 Executive Overview

Provides a high-level overview of overall business performance, including revenue, profitability, order activity, and sales trends.

![Executive Overview](04_PowerBI_Dashboard/Executive_Overview.jpg)

### 2.2 Product Analysis

Evaluates product and category performance, profitability, discount patterns, and product-level opportunities to identify areas requiring management attention.

![Product Analysis](04_PowerBI_Dashboard/Product_Analysis.jpg)

### 2.3 Customer & Regional Analysis

Examines customer value, customer segments, geographical sales distribution, and regional performance to support customer and regional business strategies.

![Customer and Regional Analysis](04_PowerBI_Dashboard/Customer_Regional_Analysis.jpg)

---

## 3. Key Business Performance Indicators

The analysis covers 9,994 transaction records from January 2014 through December 2017.

| Business Metric | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Overall Profit Margin | 12.47% |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Transaction Records | 9,994 |

## 4. Key Business Insights

The analysis identified several important patterns across product categories, geographical regions, customer segments, and discount levels.

### 4.1 Product Category Performance

Technology generated the highest sales and profit among the three product categories.

| Category | Sales | Profit | Profit Margin |
|---|---:|---:|---:|
| Technology | $836,154.03 | $145,454.95 | 17.40% |
| Office Supplies | $719,047.03 | $122,490.80 | 17.04% |
| Furniture | $741,999.80 | $18,451.27 | 2.49% |

**Business implication:** Furniture presents an opportunity for further profitability investigation. Its substantially lower profit margin warrants a closer examination of product costs, pricing strategies, and discounting practices.

### 4.2 Regional Performance

| Region | Sales | Profit |
|---|---:|---:|
| West | $725,457.82 | $108,418.45 |
| East | $678,781.24 | $91,522.78 |
| Central | $501,239.89 | $39,706.36 |
| South | $391,721.90 | $46,749.43 |

**Business implication:** The West region leads in both sales and profit. The Central region records the lowest total profit, suggesting an opportunity to investigate regional product mix, pricing, and operating performance.

### 4.3 Customer Segment Performance

| Segment | Sales | Profit Margin |
|---|---:|---:|
| Consumer | $1,161,401.34 | 11.55% |
| Corporate | $706,146.37 | 13.03% |
| Home Office | $429,653.15 | 14.03% |

**Business implication:** Consumer customers contribute the largest share of sales, while Home Office generates the highest profit margin. These differences can inform customer segmentation, targeted marketing, and customer retention strategies.

### 4.4 Discount and Profitability

The analysis identified a negative association between discount levels and profitability. Discount ranges above 20% recorded negative aggregate profit in the dataset.

**Business implication:** Management should investigate high-discount transactions and assess whether existing discount policies support sustainable profitability.

*Note: These findings are descriptive observations from historical transaction data. Observed relationships do not establish causation.*

---

## 5. Business Questions Addressed

This project was developed to answer the following business questions:

1. How is overall sales and profit performance evolving?
2. Which product categories and sub-categories contribute most to profitability?
3. Which products generate the highest sales and which generate losses?
4. How does profitability differ across customer segments?
5. Which geographical regions contribute most to business performance?
6. How are discount levels associated with profit?
7. What areas should management investigate to improve profitability?

## 6. Technical Skills Demonstrated

| Area | Tools and Techniques |
|---|---|
| Data Preparation | Python, Pandas, Power Query |
| Data Quality Assessment | Missing-value analysis, duplicate detection, data type validation |
| Database Analysis | SQL, SQLite |
| Business Intelligence | Microsoft Power BI |
| Data Modeling | Relationships, Calendar Table, DAX |
| KPI Development | DAX measures and calculated metrics |
| Data Visualization | Interactive charts, tables, maps, KPI cards |
| Business Communication | Executive reporting and management recommendations |
| Documentation | Jupyter Notebook, Markdown, GitHub |

### Key DAX Measures

The Power BI data model includes the following measures:

- Total Sales
- Total Profit
- Total Orders
- Total Customers
- Total Quantity
- Profit Margin
- Average Order Value

## 7. Project Workflow

The project follows a structured end-to-end business analytics process.

**Stage 1: Data Acquisition**

Obtained the Sample Superstore transaction dataset and examined its structure, business attributes, and analytical suitability.

**Stage 2: Data Cleaning and Preparation**

Used Python and Pandas to inspect missing values, duplicate records, data types, and data consistency. Prepared the dataset for subsequent analysis.

**Stage 3: SQL Analysis**

Used SQL queries to investigate sales trends, product performance, profitability, customer segments, and regional results.

**Stage 4: Data Modeling and Power BI Development**

Developed the analytical data model, established relationships, created DAX measures, and designed interactive dashboards for executive and operational analysis.

**Stage 5: Business Analysis and Reporting**

Interpreted analytical findings, identified business performance opportunities, and translated results into management implications and recommendations.

## 8. Repository Structure

```text
Sales_Performance_Analytics/
│
├── 01_Dataset/
│   ├── Sample - Superstore.csv
│   └── cleaned_superstore.csv
│
├── 02_Data_Cleaning/
│   ├── data_cleaning.ipynb
│   └── data_quality_report.md
│
├── 03_SQL_Analysis/
│   ├── Sales_Analysis.sql
│   ├── Sales_Analytics.db
│   └── SQL_Findings.md
│
├── 04_PowerBI_Dashboard/
│   ├── Superstore_Analytics.pbix
│   ├── Executive_Overview.png
│   ├── Product_Analysis.png
│   └── Customer_Regional_Analysis.png
│
├── 05_Business_Report/
│   ├── Board_Report.pdf
│   └── Board_Report.docx
│
└── README.md
```

## 9. How to Explore the Project

To explore the complete analytical workflow:

1. Review the dashboard screenshots above for an overview of the analytical outputs.
2. Explore the data cleaning notebook and data quality report.
3. Examine the SQL queries and analytical findings.
4. Open `Superstore_Analytics.pbix` using Microsoft Power BI Desktop to interact with the dashboards.
5. Review the business report for detailed findings and management recommendations.

### Dataset

The project uses the Sample Superstore dataset containing retail transaction records, customer information, product details, geographical attributes, sales, discounts, and profit.

### Analytical Limitations

- The analysis is based on historical transactional data from 2014–2017.
- The dataset does not include all external market, operational, or customer-level factors.
- Findings describe observed patterns and should not be interpreted as causal relationships.
- Recommendations are analytical suggestions that require further validation before implementation.

---

## 10. Project Author

**Cheki Wangchuk**

Business Analytics | Business Intelligence | Data Analysis

BSc Mathematics | MS Business Analytics

This project demonstrates the application of quantitative analysis, data preparation, SQL, Python, and business intelligence to business performance questions. It highlights the use of analytical methods to transform raw business data into meaningful insights that support evidence-based management decisions.

---

*Developed as an independent business analytics portfolio project.*
