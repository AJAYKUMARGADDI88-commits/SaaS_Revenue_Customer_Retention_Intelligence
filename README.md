# SaaS Revenue & Customer Retention Intelligence

## Project Overview

This project focuses on analysing a B2B SaaS subscription business using Microsoft Power BI. The objective is to understand revenue performance, customer retention, subscription behaviour, churn patterns, and customer support performance through interactive dashboards.

## Business Objectives

- Analyse SaaS revenue and subscription performance.
- Understand customer retention and churn patterns.
- Identify differences in performance across subscription plans.
- Analyse customer support activity and satisfaction.
- Generate insights to support business decision-making.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Modelling
- CSV datasets

## Dataset

The project uses a structured B2B SaaS subscription dataset containing five tables:

| Table | Records |
|---|---:|
| Accounts | 1,200 |
| Users | 25,002 |
| Subscriptions | 1,200 |
| Invoices | 7,892 |
| Support Tickets | 6,946 |

The dataset includes account information, user details, subscription records, invoice transactions, and customer support tickets.

**Note:** The dataset is synthetic and does not contain actual company or customer information.

## Project Workflow

1. Imported the datasets into Power BI.
2. Performed data preparation and cleaning using Power Query.
3. Created relationships between the relevant tables.
4. Developed calculations and measures using DAX.
5. Designed interactive dashboards to analyse business performance.
6. Used the dashboard to explore revenue, retention, churn, and support-related insights.

## Dashboard Pages

### 1. Executive Overview
Provides a high-level view of SaaS business performance and key business metrics.

### 2. Retention and Churn
Focuses on customer retention, subscription behaviour, and churn-related analysis.

### 3. Customer Support
Analyses customer support tickets, ticket priorities, resolution patterns, and satisfaction.

## Key Business Insights

- Smaller subscription plans show higher customer churn compared with larger plans.
- Enterprise and Business plans contribute substantially to total billings.
- Customer support activity and satisfaction differ between retained and churned accounts.
- Unpaid invoices are associated with accounts experiencing payment difficulties.
- Customer support resolution time varies according to ticket priority.

## Project Files

The repository contains the Power BI project (`.pbip`) and its associated report and semantic model files, along with the supporting project dataset archive.

## How to Open the Project

1. Download the project ZIP from this repository.
2. Extract the ZIP file.
3. Open the `.pbip` file using Microsoft Power BI Desktop.
4. If required, reconnect the data sources to the extracted CSV files.
5. Refresh the data to view the report.

## Conclusion

This project demonstrates the use of Power BI for analysing SaaS revenue, subscription performance, customer retention, churn, and support operations. It converts structured business data into interactive dashboards and actionable business insights.
