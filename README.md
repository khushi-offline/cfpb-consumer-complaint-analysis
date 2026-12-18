CFPB Consumer Complaint Analysis

Project Overview

This project analyzes consumer complaints submitted to the Consumer Financial Protection Bureau (CFPB) to identify complaint patterns, understand major consumer issues, and examine company response performance.

The analysis focuses on six financial product categories using Python, NumPy, and Pandas.

Dataset

- Source: "Consumer Financial Protection Bureau – Consumer Complaint Database" (https://www.consumerfinance.gov/data-research/consumer-complaints/)
- Records analyzed: 82,992
- Time period: October 1 – November 29, 2026
- Columns: 15
- Product categories: 6

This is a filtered sample of the CFPB database, not the complete database.

Key Findings

1. Debt collection had the highest complaint volume, with 37,843 complaints.
2. Attempts to collect debt not owed represented 50.86% of debt collection complaints.
3. The overall timely response rate was 98.29%.
4. Debt collection had the lowest timely response rate among the six product categories, at 97.18%.
5. The average daily debt collection complaint count was lower in November than in October in this selected period.

Analysis Performed

- Data loading and inspection
- Data cleaning and validation
- Complaint distribution by product
- Debt collection issue analysis
- Company-level complaint analysis
- Company response and timeliness analysis
- Monthly and weekday complaint patterns

Visualizations

The charts are available in the ""images"" (images/) folder:

- Complaints by Product
- Debt Collection Complaints by Issue
- Timely Response Rate by Product
- Average Daily Debt Collection Complaints by Month

Repository Structure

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

Tools & Technologies

- Python
- NumPy
- Pandas
- Jupyter Notebook / Google Colab
- GitHub

Important Limitations

- The analysis uses a filtered sample of 82,992 complaints.
- The selected period covers only October and November 2026.
- Complaint counts do not establish company quality or wrongdoing.
- A timely response does not necessarily mean the consumer's issue was resolved or that the consumer was satisfied.
- The observed monthly differences should not be interpreted as long-term trends.

Project Outcome

This project demonstrates practical skills in data cleaning, exploratory data analysis, data validation, grouping, aggregation, and communicating findings through visualizations and reporting.

Data Source

"CFPB Consumer Complaint Database" (https://www.consumerfinance.gov/data-research/consumer-complaints/)
