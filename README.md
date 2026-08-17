# Customer Retention & Churn Analysis

## Business Problem

A telecommunications company is experiencing customer attrition and wants to understand why customers are leaving, which customer groups are most at risk, and how churn is affecting recurring revenue.

This project analyzes customer demographics, service usage, contracts, billing behavior, tenure, and customer lifetime value (CLTV) to identify churn patterns and provide actionable retention recommendations.

---

## Objectives

* Measure overall customer churn and its financial impact.
* Identify customer segments with elevated churn rates.
* Analyze relationships between churn, tenure, contracts, services, and payment methods.
* Identify the most frequently reported reasons for customer attrition.
* Translate analytical findings into actionable retention strategies.

---

## Dataset

The analysis uses a telecommunications customer churn dataset containing **7,043 customer records** and **33 original attributes**, including:

* Customer demographics
* Geographic information
* Services and subscriptions
* Contract and billing information
* Monthly and total charges
* Customer lifetime value (CLTV)
* Churn status and churn reasons

Additional analytical features were created during data preparation, including:

* Tenure Group
* Charge Band
* CLTV Segment
* Revenue Lost
* Customer Status

---

## Tools & Technologies

| Tool       | Purpose                                                      |
| ---------- | ------------------------------------------------------------ |
| Python     | Data cleaning, feature engineering, and exploratory analysis |
| Pandas     | Data manipulation and transformation                         |
| NumPy      | Feature engineering                                          |
| Matplotlib | Data visualization                                           |
| SQLite     | Relational data storage and SQL analysis                     |
| SQL        | Business analysis and KPI generation                         |
| Power BI   | Interactive dashboard and data storytelling                  |
| GitHub     | Version control and project documentation                    |

---

## Analytical Approach

### 1. Data Preparation

* Inspected the dataset structure, data types, missing values, and duplicates.
* Converted `Total Charges` from text to numeric format.
* Created analytical features to support segmentation and visualization.
* Exported the cleaned dataset for downstream analysis.

### 2. SQL Analysis

Developed SQL queries to investigate:

* Overall churn rate
* Churn by contract type
* Churn by customer demographics
* Churn by payment method
* Churn by internet service
* Revenue loss
* Customer tenure
* Customer lifetime value
* Churn reasons
* Geographic patterns

### 3. Exploratory Data Analysis

Used Python to compare churn across customer segments and identify relationships between customer characteristics and attrition.

### 4. Power BI Dashboard

Built an interactive four-page dashboard covering:

* Executive Overview
* Customer Retention
* Revenue Analysis
* Churn Reasons & Geography

---

## Key Findings

### Overall Churn

**1,869 of 7,043 customers churned, resulting in an overall churn rate of 26.54%.**

### Contract Type

Month-to-month customers had a **42.71% churn rate**, compared with:

* One-year contracts: 11.27%
* Two-year contracts: 2.83%

### Customer Tenure

Customers within their first 12 months had the highest churn rate at **47.68%**. Churn declined as tenure increased, reaching **9.51%** among customers with 49+ months of tenure.

### Payment Method

Electronic-check customers had the highest churn rate at **45.29%**, while customers using automatic bank transfers and credit cards had churn rates of **16.71%** and **15.24%**, respectively.

### Technical Support

Customers without technical support had a **41.64% churn rate**, compared with **15.17%** among customers with technical support.

### Internet Service

Fiber-optic customers experienced a **41.89% churn rate**, compared with 18.96% for DSL customers.

### Revenue Impact

Churned customers represented approximately **$139,131 in monthly revenue loss**. Month-to-month customers accounted for approximately **$120,847** of this amount.

### Churn Reasons

The most frequently reported reasons included:

* Attitude of support person
* Competitor offering higher download speeds
* Competitor offering more data
* Competitor offering better deals
* Attitude of service provider

---

## Recommendations

Based on the analysis:

1. **Prioritize month-to-month customers** for targeted retention campaigns and incentives to move toward longer-term contracts.
2. **Strengthen first-year onboarding and engagement**, where churn is highest.
3. **Promote technical support services** among high-risk customers.
4. **Encourage automatic payment methods** as part of retention and billing strategies.
5. **Investigate the elevated churn among fiber-optic customers** to determine whether pricing, service quality, or competitive offerings are contributing factors.
6. **Address customer support and service experience issues**, which appear frequently among reported churn reasons.

> These recommendations describe associations identified in the data; they do not establish causal relationships.

---

## Dashboard

### Executive Overview

![Executive Overview](dashboard/screenshots/executive_overview.png)

### Customer Retention

![Customer Retention](dashboard/screenshots/customer_retention.png)

### Revenue Analysis

![Revenue Analysis](dashboard/screenshots/revenue_analysis.png)

### Churn Reasons & Geography

![Churn Reasons & Geography](dashboard/screenshots/churn_reasons.png)

---

## Project Structure

```text
Customer-Churn-Analysis/
│
├── dashboard/
│   └── screenshots/
│       ├── executive_overview.png
│       ├── customer_retention.png
│       ├── revenue_analysis.png
│       └── churn_reasons.png
│
├── notebooks/
│   ├── 01_data_loading.ipynb
│   ├── 02_data_cleaning_and_feature_engineering.ipynb
│   └── 03_exploratory_data_analysis.ipynb
│
├── sql/
│   └── churn_analysis.sql
│
├── insights.md
├── questions.md
├── README.md
└── .gitignore
```

---

## Skills Demonstrated

**Data Analysis:** Data Cleaning, Data Validation, Feature Engineering, Exploratory Data Analysis, Customer Segmentation

**SQL:** Aggregations, CASE Statements, GROUP BY, CTEs, Window Functions, KPI Analysis

**Visualization:** Power BI, Matplotlib, Interactive Dashboards, Data Storytelling

**Business Analysis:** Churn Analysis, Retention Analysis, Revenue Impact, Customer Lifetime Value, Data-Driven Recommendations

---

## Dataset

This project uses the IBM Telco Customer Churn sample dataset containing
7,043 customer records.

Source: 

[Kaggle — Telco Customer Churn: IBM Dataset](https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset)

[IBM — Telco Customer Churn Sample](https://www.ibm.com/docs/en/cognos-analytics/12.1.x?topic=samples-telco-customer-churn)

The dataset is not included in this repository. Users should obtain the
dataset directly from the original source and comply with its applicable
terms of use.