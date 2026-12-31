# SaaS Revenue & Customer Retention Intelligence

**An End-to-End Business Intelligence Project using Microsoft Power BI**

## 1. Project Overview

The SaaS Revenue & Customer Retention Intelligence project focuses on analysing the business performance of a B2B SaaS subscription company. The project uses Microsoft Power BI to transform structured business data into interactive dashboards that provide insights into revenue generation, subscription performance, customer churn, retention, and customer support operations.

The objective is to help business stakeholders understand key performance indicators, identify potential business risks, and make data-driven decisions.

## 2. Business Objectives

- Monitor overall revenue and subscription performance.
- Analyse active, churned, trialing, and past-due subscriptions.
- Identify customer churn patterns across subscription plans, industries, and countries.
- Evaluate customer support performance and satisfaction.
- Understand invoice payment status and revenue contribution.
- Provide actionable insights through interactive dashboards.

## 3. Dataset Description

The project uses a synthetic B2B SaaS dataset consisting of five interconnected datasets:

| Dataset | Description |
|---|---|
| Accounts | Company, industry, country and account information |
| Subscriptions | Subscription plans, status and recurring revenue |
| Invoices | Invoice amounts and payment status |
| Users | User-level information associated with accounts |
| Support Tickets | Ticket categories, priorities, resolution time and satisfaction |

## 4. Tools & Technologies

- **Microsoft Power BI:** Dashboard development and business intelligence.
- **Power Query:** Data cleaning and transformation.
- **DAX:** Calculated measures and business KPIs.
- **Data Modelling:** Relationships between business datasets.
- **CSV:** Source data format.

## 5. Project Workflow

1. Imported the five datasets into Power BI.
2. Performed data preparation and transformation using Power Query.
3. Established relationships between the datasets.
4. Developed calculated measures and KPIs using DAX.
5. Created interactive visualisations and dashboard pages.
6. Analysed business performance across revenue, retention, churn and customer support.

## 6. Dashboard Development

The project contains three interactive dashboard pages.

### Dashboard 1: Executive Overview

Provides a consolidated view of overall SaaS business performance.

**Key KPIs:**
- Total Registered Accounts: 1,200
- Active Subscription Accounts: 864
- Active MRR: 1M
- Valid Invoice Amount: 11M

**Visualisations include:**
- Monthly valid invoiced amount.
- Subscription status distribution.
- Invoice amount by subscription plan.
- Registered accounts by plan.
- Average valid invoice per billed account.
- Paid, open and uncollectible invoice amounts.
- Top 10 accounts by invoice amount.
- Customer distribution by industry or country.

### Dashboard 2: Customer Retention and Churn

Analyses subscription churn and compares active and churned customer accounts.

**Key KPIs:**
- Churned Subscription Accounts: 293
- Churned Subscription Share: 0.24
- Churned MRR: 159K
- Past Due Subscription Accounts: 30

**Visualisations include:**
- Churn share by subscription plan.
- Churn share by industry and country.
- Subscription status distribution.
- Active versus churned account comparison.
- Signup cohort churn analysis.
- Account-level drill-through analysis.

### Dashboard 3: Customer Support Intelligence

Evaluates customer support operations, ticket distribution, resolution efficiency and satisfaction.

**Key KPIs:**
- Support Ticket Count: 6,946
- Average Satisfaction Score: 4.02
- Median Resolution Hours: 38
- Unresolved Tickets: 123

**Visualisations include:**
- Support tickets by category.
- Ticket priority distribution.
- Median resolution time by priority.
- Satisfaction score distribution.
- Median resolution time by subscription status.
- Average satisfaction by subscription status.

## 7. Key Business Observations

- Enterprise and Business plans contribute approximately 80.7% of valid invoice amounts while representing 23.6% of accounts.
- The top 10 accounts contribute approximately 28.3% of the selected valid invoice amount.
- Starter and Growth plans show higher churn shares than Business and Enterprise plans.
- Customer support tickets are concentrated in categories such as Integrations and Bug Reports.
- The overall average customer satisfaction score is 4.02 out of 5.
- There are 123 unresolved support tickets, indicating an opportunity to improve support follow-up.

## 8. Business Recommendations

- Focus retention initiatives on subscription plans with higher churn shares.
- Monitor high-value accounts to reduce revenue concentration risks.
- Investigate recurring support issues in high-volume ticket categories.
- Improve resolution processes for tickets with longer resolution times.
- Monitor past-due subscriptions and unpaid invoices to reduce potential revenue loss.

## 9. Project Deliverables

- Power BI project file (.pbip).
- Power BI report and semantic model.
- Supporting source datasets.
- Interactive dashboards covering executive performance, retention and churn, and customer support.

## 10. How to Access the Project

1. Download the project ZIP from this repository.
2. Extract the ZIP file.
3. Open the `.pbip` file using Microsoft Power BI Desktop.
4. Reconnect the source datasets if Power BI requests updated file locations.
5. Refresh the data to explore the interactive dashboards.

## 11. Conclusion

This project demonstrates how Power BI can be used to analyse SaaS business performance by combining revenue, subscription, customer retention and support data into a unified business intelligence solution.

The dashboards enable stakeholders to monitor important business metrics, identify operational challenges and make informed decisions using data-driven insights.

---

**Project Domain:** SaaS Business Intelligence & Analytics  
**Primary Tool:** Microsoft Power BI  
**Project Type:** Data Analytics Capstone Project
