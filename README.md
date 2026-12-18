📊 Consumer Complaint Operations Investigation

Exploratory Data Analysis of Consumer Complaints | Consumer Financial Protection Bureau (CFPB)

---

🔍 About the Project

Financial consumer complaints can reveal recurring problems with financial products and services. This project explores complaint data published by the Consumer Financial Protection Bureau (CFPB) to understand what consumers report, which issues occur most frequently, and how companies respond.

The investigation focuses on six financial product categories, with particular attention to debt collection complaints and response timeliness.

The goal is to use data analysis to identify meaningful patterns, examine differences across categories, and communicate findings clearly.

📂 Dataset

The data was obtained from the official CFPB Consumer Complaint Database and filtered for the selected products and observation period.

Dataset Information| Details
Total complaint records| 82,992
Number of columns| 15
Product categories| 6
Observation period| October 1 – November 29, 2026
Data source| CFPB

🔗 Source: "CFPB Consumer Complaint Database" (https://www.consumerfinance.gov/data-research/consumer-complaints/)

This is a filtered sample of the CFPB database, not the complete database.

💡 Key Findings

The analysis produced several notable observations:

- Debt collection had the highest complaint volume, with 37,843 complaints.
- Attempts to collect debt not owed was the most frequently reported debt collection issue, accounting for 50.86% of debt collection complaints.
- 98.29% of all complaints received a timely response in the selected sample.
- Debt collection had the lowest timely response rate among the six product categories, at 97.18%.
- The average daily number of debt collection complaints was 768.90 in October and 483 in November, a decrease of approximately 37.18% between the two observed monthly averages.

These findings describe the selected dataset and should not be interpreted as proof of company wrongdoing, consumer satisfaction, or long-term trends.

🔬 Analysis Process

The investigation was carried out through the following stages:

1. Data Understanding – Examining the dataset structure, dimensions, columns, and data types.
2. Data Validation – Checking missing values, duplicate complaint IDs, date coverage, and consistency of grouped totals.
3. Product Analysis – Comparing complaint volumes across the six financial product categories.
4. Debt Collection Analysis – Examining the distribution of reported debt collection issues.
5. Company Analysis – Investigating complaint volumes and company response patterns.
6. Response Analysis – Evaluating timely responses across products and debt collection issues.
7. Time-Based Analysis – Comparing complaint patterns by month and weekday.
8. Interpretation – Summarizing findings while considering the limitations of the data.

📈 Visualizations

The following charts present some of the main results of the investigation:

Visualization| What it shows
Complaints by Product| Complaint volume across six product categories
Debt Collection Issues| Distribution of complaints across debt collection issues
Timely Response Rate by Product| Comparison of response timeliness across products
Average Daily Debt Collection Complaints| October and November daily averages

The chart files are available in the ""images"" (images/) folder.

🗂️ Repository Contents

The project files are organized to make the analysis and its results easy to explore.

Folder| Contents
""notebooks/"" (notebooks/)| Complete analysis notebook, including code and outputs
""reports/"" (reports/)| Detailed investigation report and project presentation
""images/"" (images/)| Charts created to communicate the analytical findings

📑 Main Project Deliverables

- Jupyter Notebook: ""Consumer_Complaint_Analysis_CFPB.ipynb"" (notebooks/Consumer_Complaint_Analysis_CFPB.ipynb)
- Detailed Investigation Report: ""Customer Complaint Operations Investigation.pdf"" (reports/Customer%20Complaint%20Operations%20Investigation.pdf)
- LinkedIn Project Carousel: ""CFPB LinkedIn Carousel"" (reports/CFPB_LinkedIn_Carousel_REDESIGNED.pdf)

🛠️ Tools Used

- Python – Data analysis and programming
- Pandas – Data manipulation, grouping, and aggregation
- NumPy – Numerical operations
- Google Colab – Notebook development and execution
- GitHub – Project storage and documentation

⚖️ Limitations

A few points are important when interpreting the results:

- The analysis covers a filtered sample of 82,992 complaints, not the entire CFPB database.
- Complaint counts alone cannot establish a company's overall performance or wrongdoing.
- A timely response does not necessarily mean that a consumer's issue was resolved or that the consumer was satisfied.
- The observation period is limited to approximately two months, so the results cannot establish long-term trends.
- Complaint records represent reports submitted to the CFPB, not necessarily every underlying consumer incident.

🎯 Final Takeaway

This project provided an opportunity to investigate a real-world dataset and understand how consumer complaint information can be explored to identify recurring issues and response patterns.

Beyond producing numerical summaries, the work involved validating data, comparing categories, interpreting results carefully, and presenting findings through a notebook, visualizations, and a detailed report.

---

Data Source: "Consumer Financial Protection Bureau" (https://www.consumerfinance.gov/data-research/consumer-complaints/)

Project Area: Data Analysis · Exploratory Data Analysis · Consumer Finance
