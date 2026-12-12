# Customer_Segmentation_RFM_Analysis
Customer segmentation using RFM analysis with Python, Pandas and Power BI. Includes customer behaviour analysis, revenue contribution, retention strategies and proposed marketing budget allocation.
# Customer Segmentation & RFM Analysis

**Tools:** Python | Pandas | Power BI | DAX  
**Domain:** Retail Analytics | Customer Intelligence | Marketing Analytics

## Project Overview

This project analyzes retail transaction data from the UCI Online Retail dataset to understand customer purchasing behaviour and identify customer segments that should be prioritized for retention campaigns.

The project applies Recency, Frequency and Monetary (RFM) analysis to classify customers into actionable segments and develops Power BI dashboards to support business decisions.

## Business Problem

Which customer segments should a retail business prioritize to improve customer retention, and how should the marketing team allocate its campaign budget?

## Objectives

- Clean and prepare retail transaction data.
- Calculate customer-level Recency, Frequency and Monetary metrics.
- Assign RFM scores and segment customers.
- Analyze customer distribution and historical revenue contribution.
- Identify high-value and potentially inactive customer groups.
- Recommend segment-specific retention campaigns.
- Develop a proposed marketing budget allocation.

## Dataset

**Source:** UCI Machine Learning Repository — Online Retail Dataset

The dataset contains retail transaction records, including invoice numbers, product descriptions, quantities, invoice dates, unit prices and customer identifiers.

Dataset source: https://archive.ics.uci.edu/dataset/352/online+retail

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data cleaning and transformation |
| Google Colab | Notebook development |
| RFM Analysis | Customer segmentation |
| Power BI | Interactive dashboards |
| DAX | KPIs and business calculations |

## Project Workflow

1. Data loading and exploration
2. Data cleaning and preprocessing
3. Transaction revenue calculation
4. Customer-level aggregation
5. RFM metric calculation
6. RFM scoring and customer segmentation
7. Segment performance analysis
8. Power BI dashboard development
9. Campaign strategy and proposed budget allocation

## RFM Methodology

- **Recency:** How recently a customer purchased.
- **Frequency:** How often a customer purchased.
- **Monetary:** How much a customer spent.

Customers are scored using these three dimensions and grouped into seven segments:

1. Champions
2. Loyal Customers
3. At Risk
4. Lost
5. Potential Loyalists
6. Need Attention
7. New Customers

## Key Business Findings

Based on the current analysis:

- Champions account for approximately 18% of customers.
- Champions contribute approximately 65% of historical revenue.
- At Risk and Lost customers together account for approximately 40% of the customer base.
- Customer segments require different retention and engagement strategies.

*Final customer counts and percentages should be validated against the refreshed Power BI model before publication.*

## Power BI Dashboard

The report contains four pages:

### 1. Executive Overview
Customer distribution, revenue contribution, key KPIs and segment performance.

### 2. Customer Segment Analysis
Customer purchasing behaviour, Recency, Frequency, Monetary metrics and customer-level details.

### 3. Campaign Budget Allocation
Illustrative £1,000 marketing budget allocation across customer segments.

### 4. Marketing Action Plan
Segment-specific campaign recommendations and business actions.

## Proposed Marketing Strategy

| Segment | Recommended Action |
|---|---|
| Champions | VIP rewards and exclusive benefits |
| Loyal Customers | Cross-selling and product bundles |
| At Risk | Personalized reactivation campaigns |
| Lost | Low-cost win-back campaigns |
| Potential Loyalists | Repeat-purchase incentives |
| New Customers | Welcome campaigns |
| Need Attention | Personalized engagement offers |

## Budget Allocation

An illustrative £1,000 pilot budget is allocated across customer segments to demonstrate how RFM insights can inform campaign planning.

This is a proposed allocation, not a proven optimal budget or measured campaign ROI.

## Business Value

The analysis provides a structured approach to:

- Identify high-value customers.
- Monitor customers showing inactivity.
- Prioritize retention activities.
- Align campaign strategies with customer behaviour.
- Support data-driven marketing decisions.

## Limitations & Future Improvements

The dataset contains historical transaction records but does not include campaign costs, campaign exposure, customer responses or a control group.

Future improvements could include:

- Campaign response tracking.
- Incremental revenue measurement.
- Customer Lifetime Value modelling.
- Campaign ROI evaluation.
- Customer purchase prediction.

## Author

**Nayan Vijay Kothari**

MSc Data Science | Aspiring Data Analyst

- GitHub: https://github.com/Nayan9689
- LinkedIn: https://www.linkedin.com/in/nayan-kothari-

---

*This project was developed for portfolio and business analytics learning purposes.*
