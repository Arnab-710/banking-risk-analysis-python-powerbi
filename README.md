# 🏦 Banking Customer & Risk Analytics

_Analyzing customer financial behavior, lending exposure, deposit patterns, and banking relationships using Python, Power BI, Power Query, and DAX._

---

## 📌 Table of Contents

- [Overview](#overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Tools & Technologies](#tools--technologies)
- [Project Structure](#project-structure)
- [Data Cleaning & Preparation](#data-cleaning--preparation)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Research Questions & Key Findings](#research-questions--key-findings)
- [Dashboard](#dashboard)
- [How to Run This Project](#how-to-run-this-project)
- [Final Recommendations](#final-recommendations)
- [Author & Contact](#author--contact)

---

## Overview

This project explores banking customer data to understand financial behavior, lending exposure, deposit patterns, customer segmentation, and banking relationships.

Python is used for exploratory data analysis, statistical analysis, and data preparation, while Power BI is used to build interactive dashboards through data modelling, Power Query, and DAX measures.

The analysis covers 3,000 banking records representing 2,940 unique client IDs.

---

## Business Problem

Banking institutions require accurate financial insights to understand customer behavior, monitor lending exposure, and identify opportunities for improved portfolio management.

This project aims to:

- Analyze customer loan and deposit balances.
- Identify financial patterns across different customer segments.
- Understand customer income distribution and banking relationships.
- Examine credit card usage and existing risk-weighting categories.
- Investigate correlations between financial variables.
- Develop interactive dashboards for financial performance monitoring.
- Generate actionable insights to support business decisions.

---

## Dataset

The project uses multiple related CSV datasets containing customer demographics, financial information, and banking relationships.

| Dataset | Description |
|---|---|
| Banking.csv | Main dataset used for Python analysis |
| banking-clients.csv | Customer demographics and financial information |
| banking-realtionships.csv | Banking relationship categories |
| investment-advisiors.csv | Investment advisor information |
| gender.csv | Gender reference data |

### Dataset Overview

- Total Records: 3,000
- Original Columns: 25
- Unique Client IDs: 2,940
- Banking Relationship Categories: 4
- Investment Advisors: 22
- Missing Values: 0
- Identical Duplicate Rows: 0
- Repeated Client IDs: 60 beyond the first occurrence

Repeated client identifiers require further investigation before customer-level financial aggregation.

---

## Tools & Technologies

- **Python:** Pandas, NumPy, Matplotlib, Seaborn
- **Power BI:** Interactive dashboards and reporting
- **Power Query:** Data transformation
- **DAX:** Calculated measures and financial KPIs
- **Data Modelling:** Relational tables and lookup dimensions
- **Google Colab / Jupyter Notebook:** Exploratory data analysis
- **GitHub:** Project documentation and version control

---

## Project Structure

```text
banking-risk-analysis-python-powerbi/
│
├── README.md
├── .gitignore
│
├── Banking.csv
├── banking-clients.csv
├── banking-realtionships.csv
├── investment-advisiors.csv
├── gender.csv
│
├── Banking_EDA.ipynb
├── Banking Dashboard.pbix
│
└── screenshots/
    └── dashboard.webp
```

---

## Data Cleaning & Preparation

- Imported banking data using Pandas.
- Examined dataset dimensions and column information.
- Checked missing values across all columns.
- Generated descriptive statistics for numerical variables.
- Converted joining dates into datetime format.
- Created income bands using customer income.
- Examined categorical and numerical distributions.
- Identified repeated customer identifiers during data validation.
- Organized related tables for Power BI data modelling.

### Income Segmentation

Customers were categorized into three income bands.

| Income Band | Records |
|---|---:|
| Low | 1,027 |
| Mid | 1,517 |
| High | 456 |

The Medium income segment accounts for approximately 50.6% of total records.

---

## Exploratory Data Analysis (EDA)

### Univariate Analysis

Analyzed the distribution of:

- Customer age
- Estimated income
- Bank loans
- Bank deposits
- Credit card balances
- Saving accounts
- Checking accounts
- Business lending
- Risk weighting
- Property ownership

### Bivariate Analysis

Examined relationships between:

- Bank deposits and savings accounts
- Estimated income and checking accounts
- Bank loans and credit card balances
- Business lending and bank loans
- Checking accounts and foreign currency accounts

Regression plots and scatter plots were used to identify financial relationships and customer behavior patterns.

### Correlation Analysis

| Variables | Correlation |
|---|---:|
| Bank Deposits & Saving Accounts | 0.755 |
| Checking Accounts & Saving Accounts | 0.460 |
| Business Lending & Bank Loans | 0.417 |
| Bank Loans & Credit Card Balance | 0.370 |
| Checking Accounts & Foreign Currency Accounts | 0.313 |

Bank deposits and saving account balances show the strongest positive association among these selected variable pairs.

Correlation indicates association rather than causation.

---

## Research Questions & Key Findings

### 1. Customer Overview

- Analyzed 3,000 banking records.
- Identified 2,940 unique client IDs.
- Examined customer demographics, financial behavior, and banking relationships.

### 2. Loan Portfolio Analysis

- Total lending exposure: approximately $4.38 billion.
- Analyzed bank loans, business lending, and credit card balances.
- Compared lending exposure across income bands, nationality, and banking relationships.

### 3. Deposit Portfolio Analysis

- Total deposits and associated account balances: approximately $3.77 billion.
- Saving account balances: approximately $698.73 million.
- Examined deposits across different customer segments.

### 4. Credit Card Analysis

- Total credit cards across records: 4,391.
- Aggregate credit card balance: approximately $9.53 million.
- Identified a positive relationship between credit card balances and bank loans.

### 5. Customer Income Analysis

- The Medium income band contains 1,517 records.
- The Low income band contains 1,027 records.
- The High income band contains 456 records.

### 6. Risk Weighting Analysis

- Identified 482 records with risk-weighting values of 4 or 5.
- These represent approximately 16.1% of total records.
- The interpretation of these categories requires confirmation of the underlying business rules.

### 7. Financial Correlation

- Bank deposits and savings accounts show a correlation of 0.755.
- Business lending and bank loans show a correlation of 0.417.
- These relationships provide insights into customer financial behavior.

All financial totals are calculated at the record level from the supplied sample dataset.

---

## Dashboard

An interactive Power BI dashboard was created to visualize banking customer information and financial performance.

### Dashboard Pages

**1. Home Dashboard**

- Total Clients
- Total Loans
- Total Deposits
- Total Fees
- Total Credit Cards
- Saving Account Balances

**2. Loan Analysis**

- Bank Loan Analysis
- Business Lending
- Credit Card Balances
- Loans by Income Band
- Loans by Nationality
- Loans by Banking Relationship

**3. Deposit Analysis**

- Total Deposits
- Saving Account Balances
- Checking Account Balances
- Foreign Currency Accounts
- Deposits by Customer Segment

**4. Summary**

- Consolidated Financial KPIs
- Customer Engagement
- Banking Portfolio Overview

**5. Drill Through**

- Customer-Level Financial Details
- Investment Advisor Information
- Customer Loyalty Classification
- Detailed Fee Analysis

### Dashboard Preview

![Banking Customer and Risk Analytics Dashboard](screenshots/dashboard.webp)

---

## How to Run This Project

1. Clone the repository:

```bash
git clone https://github.com/Arnab-710/banking-risk-analysis-python-powerbi.git
```

2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the Python notebook:

```text
Banking_EDA.ipynb
```

4. Upload or load the Banking.csv dataset into Google Colab or Jupyter Notebook.

5. Execute the notebook cells sequentially to reproduce the exploratory data analysis.

6. Open the Power BI dashboard:

```text
Banking Dashboard.pbix
```

7. Update the dataset file paths in Power Query or Data Source Settings if required.

8. Refresh the data and explore the interactive dashboards using the available filters and slicers.

---

## Final Recommendations

- Monitor lending exposure across customer and income segments.
- Investigate repeated client identifiers to improve reporting accuracy.
- Analyze customer banking relationships to identify personalized service opportunities.
- Monitor deposit and savings patterns across customer segments.
- Validate existing risk categories alongside business rules and repayment information.
- Reconcile financial balances before using them for consolidated reporting.
- Use interactive dashboards to support ongoing performance monitoring.

---

## Project Limitations

This is a tutorial-guided banking analytics portfolio project using sample data for educational purposes.

The analysis does not establish actual loan default probabilities or constitute a validated credit-risk prediction model.

---

## Author & Contact

**Arnab Kar**

📧 Email: [arnabk734@gmail.com](mailto:arnabk734@gmail.com)

🔗 [LinkedIn](https://www.linkedin.com/in/arnab-kar10/)

💻 [GitHub](https://github.com/Arnab-710)
