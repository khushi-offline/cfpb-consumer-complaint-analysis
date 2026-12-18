CFPB Consumer Complaint Analysis

An Exploratory Data Analysis Project on Consumer Financial Complaints

""Python" (https://img.shields.io/badge/Python-3.x-blue?logo=python)" (https://www.python.org/)
""Pandas" (https://img.shields.io/badge/Library-Pandas-150458?logo=pandas)" (https://pandas.pydata.org/)
""NumPy" (https://img.shields.io/badge/Library-NumPy-013243?logo=numpy)" (https://numpy.org/)
""Platform" (https://img.shields.io/badge/Platform-Google%20Colab-orange?logo=googlecolab)" (https://colab.research.google.com/)

---

1. Project Overview

This project investigates consumer complaints submitted to the Consumer Financial Protection Bureau (CFPB) to understand complaint patterns across financial products, identify major debt collection issues, and examine company response performance.

The analysis uses Python-based data analysis techniques to transform raw complaint records into meaningful findings and visual insights.

2. Dataset at a Glance

Description| Details
Data Source| CFPB Consumer Complaint Database
Records Analyzed| 82,992
Number of Columns| 15
Product Categories| 6
Analysis Period| October 1 – November 29, 2026

Data source: "CFPB Consumer Complaint Database" (https://www.consumerfinance.gov/data-research/consumer-complaints/)

Note: This project uses a filtered sample of the CFPB database, not the complete database.

3. Key Findings

- Highest complaint volume: Debt collection recorded 37,843 complaints, the highest among the six product categories.
- Major debt collection issue: Attempts to collect debt not owed accounted for 50.86% of debt collection complaints.
- Overall response timeliness: 98.29% of complaints received a timely response.
- Lowest product-level timely response rate: Debt collection recorded 97.18%.
- Monthly comparison: The average daily debt collection complaint count was lower in November than in October during the selected period.

4. Analysis Performed

The project covers the following stages:

1. Data Understanding – Examining dataset structure, dimensions, data types, and columns.
2. Data Cleaning & Validation – Checking missing values, duplicate complaint IDs, and data consistency.
3. Exploratory Data Analysis – Investigating complaint distribution across financial products.
4. Issue Analysis – Identifying the most frequently reported debt collection issues.
5. Company Analysis – Examining complaint volumes and company response patterns.
6. Time-Based Analysis – Comparing complaint patterns by month and weekday.
7. Insights & Reporting – Summarizing findings and documenting analytical limitations.

5. Visual Insights

The visualizations created during the analysis are available in the ""images"" (images/) directory.

Visualization| Description
Complaints by Product| Compares complaint volumes across six product categories.
Debt Collection Issues| Highlights the most frequently reported debt collection issues.
Timely Response Rate| Compares response timeliness across product categories.
Monthly Average Complaints| Compares average daily debt collection complaints across the two months.

6. Tools & Technologies

- Programming Language: Python
- Libraries: Pandas, NumPy
- Development Environment: Google Colab / Jupyter Notebook
- Version Control & Portfolio: GitHub

7. Repository Structure

cfpb-consumer-complaint-analysis/
│
├── notebooks/
│   └── Consumer_Complaint_Analysis_CFPB.ipynb
│
├── reports/
│   ├── Customer Complaint Operations Investigation.pdf
│   └── CFPB_LinkedIn_Carousel_REDESIGNED.pdf
│
├── images/
│   ├── complaints_by_product.png
│   ├── debt_collection_issues.png
│   ├── monthly_average_debt_collection_complaints.png
│   └── timely_response_rate_by_product.png
│
├── .gitignore
└── README.md

8. Important Limitations

- The analysis is based on a filtered sample of 82,992 complaints covering October 1 to November 29, 2026.
- Complaint counts alone do not establish company quality or wrongdoing.
- A timely response does not necessarily indicate consumer satisfaction or issue resolution.
- The two-month comparison should not be interpreted as a long-term trend.
- The findings describe reported complaints, not the total number of underlying consumer problems.

9. Project Outcome

This project demonstrates practical data analysis skills, including data inspection, cleaning, validation, aggregation, exploratory analysis, and communicating findings through visualizations and a structured report.

It also highlights how publicly available consumer complaint data can be used to investigate patterns and generate evidence-based observations.

---

Author: Data Science Student

Dataset Source: "Consumer Financial Protection Bureau" (https://www.consumerfinance.gov/data-research/consumer-complaints/)
