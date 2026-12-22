# FinSight Distribution & Consumer Products Ltd.
## Financial Analytics & Performance Reporting

![Power BI](https://img.shields.io/badge/Power_BI-Data_Analytics-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Financial_Measures-blue)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Problem](#2-business-problem)
3. [Project Objectives](#3-project-objectives)
4. [Tools and Technologies](#4-tools-and-technologies)
5. [Data Model Architecture](#5-data-model-architecture)
6. [Dashboard Structure](#6-dashboard-structure)
7. [Key Financial Findings](#8-key-financial-findings)
8. [Strategic Recommendations](#9-strategic-recommendations)
9. [Project Deliverables](#10-project-deliverables)
10. [Repository Structure](#11-repository-structure)
11. [Project Purpose](#12-project-purpose)

## 1. Project Overview

This project explores the financial performance of FinSight Distribution & Consumer Products Ltd., a Nigerian FMCG distribution company operating across multiple commercial centres.

The analysis focuses on the company's financial performance for 2024–2025, investigating why rising revenue has not translated into corresponding profit growth.

Using Power BI, Power Query, DAX, and financial data modelling, I developed an interactive financial reporting solution to help management understand revenue performance, cost structures, profitability, and operational efficiency.

## 2. Business Problem

Despite experiencing significant revenue growth, the company faced declining profit margins and weak profit-before-tax performance.

Management needed greater visibility into:

- Monthly revenue and expenditure.
- Cost of sales and gross profit performance.
- Operating expenses and profitability.
- Branch-level financial performance.
- Departmental and cost-centre expenditure.
- Year-over-year financial trends.

The objective was to replace fragmented manual reporting with a structured and interactive financial analytics solution.

## 3. Project Objectives

1. Develop an interactive monthly Profit and Loss statement.
2. Compare financial performance across 2024 and 2025.
3. Identify major expense categories affecting profitability.
4. Evaluate branch and department cost efficiency.
5. Provide actionable recommendations to support management decisions.

## 4. Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- PowerPoint (Dashboard Wireframing)
- Data Modelling
- Star Schema Architecture
- Financial Reporting and Analysis

## 5. Data Model Architecture

The project uses a Star Schema consisting of five analytical tables:

| Table | Description |
|---|---|
| FactFinancialTransactions | Central financial transactions table |
| DimAccount | Chart of accounts |
| DimDepartment | Corporate departments |
| DimBranch | Geographical branches |
| DimCostCentre | Functional cost pools |

A dynamic Date Table was also created in Power BI using DAX to support time-based financial analysis.

## 6. Dashboard Structure

### Executive Dashboard

Provides an overview of the company's financial performance through key financial indicators and visualisations.

![Executive Dashboard](Images/Executive%20Dashboard.png)

### Profit & Loss Analysis

Presents the company's financial statement, including:

- Revenue
- Cost of Sales
- Gross Profit
- Operating Expenses
- Operating Profit
- Other Income
- Other Expenses
- Profit Before Tax

![P & L Expense Analysis](Images/P%20%26%20L%20Expense%20Analysis.png)

### Branch and Department Performance

Examines financial performance and expenditure across branches, departments and cost centres to highlight areas requiring management attention.

![Branch and Department Performance Analysis](Images/Branch%20and%20Department%20Performance%20Analysis.png)

## 7. Key Financial Findings

The financial model produced the following headline figures:

| Financial Metric | Reported Value |
|---|---:|
| Revenue | ₦3.56 billion |
| Cost of Sales | ₦3.08 billion |
| Gross Profit | ₦487.06 million |
| Operating Expenses | ₦2.47 billion |
| Operating Profit | -₦1.98 billion |
| Profit Before Tax | -₦2.07 billion |

The results highlight a significant profitability challenge. Although the business generates substantial revenue, its operating expenditure places considerable pressure on profitability.

## 8. Strategic Recommendations

**1. Protect Gross Margins**

Review procurement costs, supplier terms, pricing structures, sales discounts, commissions, and inventory losses to identify opportunities to improve gross profitability.

**2. Improve Operating Cost Efficiency**

Investigate energy, fuel, facility, fleet, and distribution expenses across branches and cost centres. Establish appropriate cost-efficiency measures and monitor expenditure regularly.

**3. Strengthen Financial Performance Monitoring**

Introduce consistent monthly financial reviews, comparing actual results against budgets and previous periods. Investigate significant cost movements and address unfavourable financial trends promptly.

## 9. Project Deliverables

The repository contains:

- Original Excel dataset.
- Power BI financial analytics report.
- Executive dashboard screenshots.
- Profit and Loss analysis screenshots.
- Branch and department performance screenshots.
- Project documentation.

## 10. Repository Structure

```text
FinSight-Financial-Analytics/
│
├── Dataset/
│   └── FinSight-Financial-Analytics-Project.xlsx
│
├── PowerBI/
│   └── FinSight-Financial-Analytics.pbix
│
├── Images/
│   ├── Executive-Dashboard.png
│   ├── Profit-and-Loss.png
│   └── Branch-Performance.png
│
└── README.md
```

## 11. Project Purpose

This case study demonstrates the practical application of business intelligence, financial analytics and data visualisation techniques to investigate business performance, identify profitability challenges and communicate data-driven recommendations.

It also showcases my ability to transform financial data into meaningful insights that support management reporting and informed business decisions.

**Developed by:** Emmanuel Akaolisa

**Professional Focus:** Business Data Analysis | Power BI Development
