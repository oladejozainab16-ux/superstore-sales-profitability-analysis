
# Superstore Sales & Profitability Analysis

### Business Intelligence | Excel | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft-Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Project Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## Project Overview

This project explores Superstore sales and profitability data to identify the factors affecting business performance, uncover loss-making areas and develop actionable recommendations.

Using Microsoft Excel and Power BI, I analysed sales, profit, discount patterns, regional performance and product profitability.

The goal was to turn business data into insights that could support better pricing, discount and product decisions.

## Business Problem

Despite generating substantial overall profit, the business experiences significant losses across certain orders, products and regions.

The analysis investigates:

- Which products and sub-categories are generating losses?
- How do discounts affect profitability?
- Which regions contribute most and least to profit?
- What actions can management take to improve profitability?

## Project Objectives

1. Examine overall sales and profitability performance.
2. Identify unprofitable orders and products.
3. Evaluate the relationship between discounts and profit.
4. Compare profitability across regions.
5. Develop evidence-based business recommendations.


## Dataset Overview

- Records analysed: 51,290
- Columns: 29
- Format: Excel workbook
- Dataset status: Pre-cleaned dataset obtained from an external source.
- Data source: Original download source is currently undocumented.

The dataset contains information on orders, customers, products, sales, discounts, profit and regional performance.

A data-quality assessment was conducted as part of this project to examine the consistency of relevant analytical fields.

**Dataset:** [View cleaned dataset](data/superstore_cleaned.xlsx)

## Data Quality Considerations

During validation, an inconsistency was identified between the `discount` and `discount_bin` fields.

The original source file for this 51,290-record dataset was unavailable for comparison. Therefore, discount-related classifications require further verification before being treated as definitive.

## Tools & Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data preparation and cleaning |
| Power BI | Data visualisation and dashboard development |
| Power Query | Data transformation |
| DAX | Measures and business calculations |


## Analytical Methodology

### 1. Data Preparation
- Worked with the cleaned Superstore dataset in Microsoft Excel.
- Reviewed the dataset structure and prepared the data for analysis.
- Organised relevant fields for business performance analysis.

### 2. Data Analysis
- Examined sales and profit performance.
- Compared profitability across product sub-categories and regions.
- Evaluated discount levels and their relationship with profit.
- Identified loss-making orders and areas requiring further investigation.

### 3. Dashboard Development
- Developed interactive Power BI dashboards.
- Used KPI cards, charts, tables and slicers to explore performance.
- Presented findings and recommendations through visual storytelling.

### 4. Business Interpretation
- Interpreted the results to identify profitability challenges.
- Developed recommendations around discount controls, product pricing and regional performance.


## Dashboard Preview

### 1. Profit Crisis Dashboard

![Profit Crisis Dashboard](dashboard-screenshots/01-profit-crisis-dashboard.png)

Examines overall profitability, loss-making orders and monthly loss-rate trends.

### 2. Product Analysis

![Product Analysis](dashboard-screenshots/02-product-analysis.png)

Identifies product sub-categories with strong profits and significant losses.

### 3. Regional Breakdown

![Regional Breakdown](dashboard-screenshots/03-regional-breakdown.png)

Compares regional profitability and highlights areas requiring management attention.


### Discount Impact

The dashboard includes an analysis of discount categories and their relationship with profitability.

However, during data validation, inconsistencies were identified between the `discount` and `discount_bin` fields.

Consequently, the reported results for high-discount transactions are provisional and require further verification before they can support definitive business decisions.



## Key Findings

### Overall Profitability
- Approximately 51.29K records were analysed.
- Total profit was approximately $1.47 million.
- The dashboard reported a loss rate of 24.5%.
- Reported losses amounted to approximately $920,650.

### Discount Impact
- Average order discount: 8.13%.
- Orders receiving discounts of 30% or more: 10,361.
- Reported profit from these highly discounted orders: approximately -$793,530.
- Average loss per highly discounted order: approximately $76.59.

### Regional Performance
- Central was identified as the most profitable region, generating approximately $311K.
- Canada was identified as the least profitable region, with approximately $17.8K in losses.
- Southeast Asia was highlighted as having the highest loss rate.

### Product Performance
- Tables showed substantial losses, including approximately $21,550 in Central.
- Copiers, Phones and Bookcases appeared among the strongest sub-categories by profit in the dashboard.

## Business Recommendations

1. Review high-discount transactions and assess whether discount levels are reducing profit margins.
2. Investigate loss-making products, particularly Tables, to understand pricing, shipping and discount issues.
3. Review Canada's profitability and identify opportunities to improve margins.
4. Evaluate regional and product-level performance regularly.
5. Introduce profitability monitoring alongside sales-volume reporting.

## Scenario Analysis

The dashboard estimates a potential profit recovery opportunity of approximately $814,682 from a proposed discount-control scenario.

This is a modelled estimate, not realised savings or a guaranteed business outcome. Its assumptions should be validated before implementation.

The estimated profit recovery opportunity of approximately $814,682 is a dashboard-generated scenario. It has not been independently validated because of the identified discount-field inconsistency. It should not be interpreted as realised savings or a guaranteed outcome.


## Project Files

- [Cleaned Excel Dataset](data/superstore_cleaned.xlsx)
- [Power BI Project File](power-bi/Superstore_Sales_Profitability_Analysis.pbix)
- [Dashboard Screenshots](dashboard-screenshots/)
- [Business Insights and Recommendations](insights-and-recommendations/)

## Skills Demonstrated

- Business data analysis
- Data preparation and cleaning
- Data visualisation
- Dashboard development
- Profitability analysis
- Discount impact analysis
- Business intelligence
- Insight communication and recommendations

## Author

**Zainab Oladejo**  
Business Data Analyst

[LinkedIn](https://www.linkedin.com/in/zainab-oladejo-zomoma2) | [GitHub](https://github.com/oladejozainab16-ux) | [Email](mailto:oladejozainab16@gmail.com)

---

*Turning Data Into Insights. Turning Insights Into Decisions.*
