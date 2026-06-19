# Banking Transactions Analytics Dashboard | Power BI

## Overview

This project is an interactive Power BI dashboard developed to analyze banking transaction behavior, customer spending patterns, transaction costs, and regional performance across Ghana.

The solution provides insights into how customers spend their money, the fees and taxes incurred on transactions, preferred transaction channels, customer segments, and transaction trends over time.

Using Power BI, Power Query, and DAX, raw transaction data was transformed into a business intelligence solution that enables stakeholders to monitor customer activity and identify opportunities for improving customer experience and operational efficiency.

---
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/e682041c-8610-4d4a-86bf-668dcfca9445" />

## Business Objective

Banks process thousands of customer transactions daily across various channels and customer segments. Understanding transaction behavior is critical for:

* Monitoring customer spending patterns
* Tracking transaction fees and tax contributions
* Understanding channel usage
* Identifying high-value customer segments
* Evaluating regional transaction performance
* Detecting unusual transaction behavior

This dashboard provides a centralized view of these metrics through interactive reporting and drill-through analysis.

---

## Dataset Overview

### Transaction Table

Contains detailed transaction records including:

| Column             |
| ------------------ |
| transaction_id     |
| transaction_date   |
| account_id         |
| customer_id        |
| transaction_type   |
| channel            |
| merchant_category  |
| amount             |
| fee_amount         |
| tax_amount         |
| currency           |
| transaction_status |
| is_fraud           |
| risk_score         |
| reference_no       |

### Customer Table

Contains customer demographic and segmentation information:

| Column           |
| ---------------- |
| customer_id      |
| first_name       |
| second_name      |
| gender           |
| date_of_birth    |
| city             |
| state            |
| occupation       |
| customer_segment |
| annual_income    |
| join_date        |

### Calendar Dimension

Custom date table used for:

* Year analysis
* Quarter analysis
* Monthly trends
* Time intelligence calculations
* Period-over-period comparisons

---

## Data Model

A star schema model was implemented to optimize report performance and analytical flexibility.

### Fact Table

* Transactions

### Dimension Tables

* Customers
* Calendar

### Relationships

Customer Table (1) → Transactions Table (Many)

Calendar Table (1) → Transactions Table (Many)

---

## Technology Stack

| Tool             | Purpose               |
| ---------------- | --------------------- |
| Power BI Desktop | Dashboard Development |
| Power Query      | Data Transformation   |
| DAX              | Business Calculations |
| Data Modeling    | Star Schema Design    |
| Power BI Service | Report Publishing     |

---

## Key Business Questions Answered

### Customer Spending Analysis

* How much money do customers spend?
* Which customer segments generate the highest transaction values?
* What transaction types are most common?

### Fees & Tax Analysis

* Total fees generated from transactions
* Total tax collected
* Fee contribution by transaction type
* Tax contribution by customer segment

### Channel Performance

* Most utilized transaction channels
* Transaction value by channel
* Fee generation by channel

### Regional Analysis

* Transaction activity by region
* Customer distribution across Ghana
* Regional contribution to transaction volume and value

### Fraud & Risk Monitoring

* Fraudulent transaction counts
* Fraud rate analysis
* Risk score distribution
* High-risk transaction identification

---

## Dashboard Pages

### Executive Summary

Provides a high-level overview of:

* Total Transaction Amount
* Total Fees Collected
* Total Taxes Collected
* Total Customers
* Total Transactions
* Fraud Rate

---

### Customer Insights

Analyzes:

* Customer Segments
* Gender Distribution
* Occupation Analysis
* Income Categories
* Customer Spending Patterns

---

### Transaction Analysis

Provides visibility into:

* Transaction Volume
* Transaction Value Trends
* Transaction Types
* Merchant Categories
* Monthly Transaction Growth

---

### Regional Performance

Tracks:

* Transactions by Region
* Customer Distribution
* Revenue Contribution
* Geographic Spending Patterns

---

### Channel Analytics

Analyzes transaction behavior across:

* Mobile Banking
* Internet Banking
* ATM
* Branch Transactions
* POS Transactions

---

## Key DAX Measures

Examples of measures created:

```DAX
Total Transaction Amount =
SUM(Transactions[amount])

Total Fees =
SUM(Transactions[fee_amount])

Total Taxes =
SUM(Transactions[tax_amount])

Total Transactions =
COUNT(Transactions[transaction_id])

Fraud Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS(Transactions),
        Transactions[is_fraud] = TRUE()
    ),
    COUNTROWS(Transactions)
)
```

---

## Data Preparation

Power Query transformations included:

* Data type validation
* Missing value handling
* Date standardization
* Customer data cleansing
* Derived columns creation
* Calendar table generation

---

## Insights Generated

The dashboard helps stakeholders:

* Understand customer transaction behavior
* Monitor fee and tax revenue generation
* Evaluate transaction channel effectiveness
* Identify high-performing customer segments
* Analyze regional transaction patterns
* Support fraud monitoring initiatives

---

## Dashboard Preview

### Executive Summary

<img width="1308" height="792" alt="image" src="https://github.com/user-attachments/assets/73cf2319-0e71-45a9-9f19-798e5881d9b5" />


### Customer Insights

<img width="1263" height="785" alt="image" src="https://github.com/user-attachments/assets/90f6718a-8210-4ee7-b64c-f0b01a8a4e88" />




### Transaction Analysis

<img width="436" height="275" alt="image" src="https://github.com/user-attachments/assets/33d3d4f9-8ff8-4b39-bdcf-64a76bb02ea4" />


### Regional Performance

<img width="318" height="283" alt="image" src="https://github.com/user-attachments/assets/ffecb433-9ba0-4ef3-8b65-6e361192e599" />

---

## Skills Demonstrated

* Power BI Dashboard Development
* Data Modeling (Star Schema)
* DAX Measure Development
* Power Query Transformations
* Financial Data Analysis
* Customer Analytics
* Transaction Analytics
* Data Visualization
* KPI Design
* Business Intelligence Reporting

---

## Author

**Marvley Data**

Analytics & Business Intelligence Developer

Passionate about transforming raw data into actionable business insights through modern analytics and reporting solutions.
