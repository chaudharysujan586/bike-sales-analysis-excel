# Bike Sales Analysis – Excel Dashboard

## Project Overview

This project focuses on analyzing bike buyer data using Microsoft Excel. The goal is to understand customer purchasing behavior, identify important customer segments, and present useful insights through an interactive dashboard.

## Project Objectives

- Clean and prepare raw customer data.
- Identify customer purchasing patterns.
- Analyze purchasing behavior based on income, gender, age, and commute distance.
- Build PivotTables to summarize customer data.
- Create an interactive Excel dashboard to communicate findings.

## Dataset

The dataset contains customer information and bike purchase details.

**Key columns include:**
- Customer ID
- Marital Status
- Gender
- Income
- Children
- Education
- Occupation
- Home Owner
- Cars
- Commute Distance
- Region
- Age
- Purchased Bike

## Data Cleaning and Preparation

The original dataset was prepared before analysis.

Key activities included:

- Checked the dataset for duplicate records.
- Removed duplicate entries.
- Standardized categorical values.
- Created age groups using Excel formulas.
- Prepared a separate working sheet for analysis.

### Age Group Classification

Used Excel's `IF` formula to categorize customers into:

- Adolescent
- Middle Age
- Old Age

## Data Analysis

Used Excel PivotTables to analyze customer purchasing behavior across different categories.

The analysis focused on:

- Average income by bike purchase status.
- Bike purchases by gender.
- Customer commute distance.
- Purchasing patterns across different age groups.
- Regional purchasing behavior.

## Key Findings

The analysis helped identify patterns in customer purchasing behavior.

| Metric | Result |
|---|---:|
| Original customer records | 1,026 |
| Duplicate records removed | 26 |
| Final records after cleaning | 1,000 |
| Customers who purchased a bike | 481 |
| Overall purchase rate | 48.1% |

*Note: These figures should be checked against the final cleaned workbook before being treated as verified results.*

## Tools and Skills Used

- **Microsoft Excel**
- Data Cleaning
- Data Preparation
- Excel Formulas (`IF`)
- PivotTables
- Data Analysis
- Data Visualization
- Dashboard Development

## Project Structure

```text
bike-sales-analysis-excel/
│
├── Bike_Sales_Analysis.xlsx
├── README.md
└── images/
```

## Business Value

This project demonstrates how customer data can be transformed into meaningful information to support business decisions.

The analysis can help a business understand its customer segments, identify purchasing patterns, and make more informed marketing decisions.

## What I Learned

- Working with raw customer datasets.
- Cleaning and preparing data in Excel.
- Using formulas to create meaningful categories.
- Analyzing data with PivotTables.
- Presenting insights through an interactive dashboard.

## Author

**Sujan Chaudhary**

GitHub: [@chaudharysujan586](https://github.com/chaudharysujan586)

## Dashboard Preview

![Bike Sales Dashboard](images/dashboard.png)

## PivotTable Analysis

![PivotTable Analysis](images/pivot-table.png)
