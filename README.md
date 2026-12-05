
# Sales and Financial Performance Analysis Using Power BI

An end-to-end Power BI analysis of sales, profitability, product performance, regional trends, and salesperson territory performance against targets.

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Problem](#2-business-problem)
3. [Project Objectives](#3-project-objectives)
4. [Dataset Description](#4-dataset-description)
5. [Tools and Technologies](#5-tools-and-technologies)
6. [Data Cleaning and Preparation](#6-data-cleaning-and-preparation)
7. [Data Modelling](#7-data-modelling)
8. [DAX Measures and Calculations](#8-dax-measures-and-calculations)
9. [Data Visualisation and Analysis](#9-data-visualisation-and-analysis)
10. [Key Findings](#10-key-findings)
11. [Business Recommendations](#11-business-recommendations)
12. [Dashboard Development](#12-dashboard-development)
13. [Conclusion](#13-conclusion)
14. [Project Status](#14-project-status)

---

## 1. Project Overview

This project focuses on analysing sales and financial performance using a Reseller Sales and Financial Dataset. It was completed as a practical training exercise at Incubator Hub.

The analysis explores revenue, cost, profitability, product performance, regional sales, and salesperson territory performance against assigned targets.

Power BI was used for data preparation, data modelling, DAX calculations, and data visualisation to examine business performance and identify areas that require attention.

## 2. Business Problem

The business needs a clearer understanding of its sales and financial performance across products, regions, and financial periods.

High sales revenue does not necessarily translate into high profitability. The business therefore needs to understand its profit margins, identify profitable and loss-making products, monitor regional performance, track sales trends, and evaluate sales against assigned targets.

This project examines these areas to provide insights that can support better business decisions.

## 3. Project Objectives

The objectives of this analysis are to:

- Analyse sales revenue, cost, and profit.
- Evaluate profit margins across products and financial periods.
- Identify product categories and subcategories contributing to revenue and profitability.
- Examine sales performance across regions, countries, and regional groups.
- Analyse salesperson territory performance against assigned targets.
- Explore sales trends across financial periods.
- Develop visualisations to communicate key business performance indicators.

## 4. Dataset Description

The project uses a Reseller Sales and Financial Dataset provided in CSV format.

The source data consists of seven primary tables:

| Table | Description |
|---|---|
| Sales | Contains sales transaction records. |
| Product | Contains product details and classifications. |
| Reseller | Contains reseller information. |
| Region | Contains sales territory and regional information. |
| Salesperson | Contains salesperson details. |
| SalespersonRegion | Maps salespeople to their assigned territories. |
| Targets | Contains monthly sales targets. |

The Sales table contains 57,851 sales order lines, covering the period from 1 July 2017 to 31 May 2020.

An additional ColorFormats query was used as a formatting helper and was not loaded into the data model.

## 5. Tools and Technologies

- **Power BI Desktop:** Data modelling and visualisation.
- **Power Query:** Data import and transformation.
- **DAX:** Measures, calculated tables, and calculated columns.
- **CSV:** Source data format.

## 6. Data Cleaning and Preparation

The source CSV files were imported individually into Power Query for preparation.

The preparation steps included:

- Promoting the first rows to column headers.
- Assigning appropriate data types to columns.
- Applying currency formatting to monetary fields.
- Transforming the `TargetMonth` column from datetime to date.
- Removing unnecessary time and text components from the target date.
- Renaming the transformed date column.

Most tables required the standard import, header promotion, and data type assignment steps. The Targets table required additional date transformation to prepare it for the data model.

## 7. Data Modelling

The prepared tables were connected in Power BI to create a data model consisting of nine tables:

1. Sales
2. Product
3. Reseller
4. Region
5. Salesperson
6. Salesperson (Performance)
7. SalespersonRegion
8. Targets
9. Date

The model follows a star-schema structure, with Sales serving as the central fact table and supporting dimension tables providing additional information for analysis.

The Targets table serves as a separate fact table for target analysis, while SalespersonRegion acts as a bridge between salespeople and their assigned territories.

Two salesperson tables serve different analytical purposes:

- **Salesperson:** Supports salesperson-related sales analysis.
- **Salesperson (Performance):** Supports target and territory performance analysis.

A calculated Date table was created using `CALENDARAUTO(6)` to support time-based analysis with a July–June financial year.

Additional calculated date columns were created for Year, Quarter, Month, and MonthKey.

### Data Model

![Power BI Data Model](Data%20modelling.png).

## 8. DAX Measures and Calculations

A total of 18 DAX measures were created across the Sales and Targets tables.

The measures cover the following analytical areas:

**Profitability Analysis**
- Profit
- Profit Margin

**Order Analysis**
- Orders
- Order Lines

**Pricing Analysis**
- Average Price
- Median Price
- Minimum Price
- Maximum Price

**Regional Analysis**
- Sales across all regions
- Sales contribution across all regions
- Sales contribution by country
- Sales contribution by regional group

**Time Intelligence**
- Sales Year-to-Date
- Year-over-Year Sales Growth
- 2019 Sales

**Target Performance**
- Target
- Variance
- Variance Margin

These measures support the analysis of financial performance, pricing patterns, regional contributions, sales trends, and performance against assigned targets.

## 9. Data Visualisation and Analysis

Individual visualisations were created to examine different aspects of the business.

The visualisations cover:

- Monthly sales and profit trends.
- Sales distribution across regional groups.
- Product category sales and quantity performance.
- Revenue, profit, and profit margin across financial periods.
- Salesperson territory performance against assigned targets.
- Product and subcategory profitability.
- Regional and country-level sales contributions.

The report also includes a Product Details drill-through page designed to support more detailed product analysis.

## 10. Key Findings

The analysis produced the following overall financial and sales figures:

| Metric | Result |
|---|---:|
| Total Sales | $77,548,570 |
| Total Cost | $76,549,076 |
| Total Profit | $999,495 |
| Profit Margin | Approximately 1.29% |
| Total Orders | 3,616 |
| Total Order Lines | 57,851 |
| Total Quantity Sold | 204,114 units |

### Key Observations

**1. High revenue does not necessarily mean high profitability.**

The business generated approximately $77.55 million in sales but recorded approximately $999,495 in profit. This represents a profit margin of about 1.29%, showing that profitability deserves as much attention as revenue growth.

**2. Costs account for a substantial share of revenue.**

Total costs were approximately $76.55 million. This highlights the importance of monitoring costs alongside sales when evaluating financial performance.

**3. Sales performance needs to be evaluated across multiple dimensions.**

Looking at total revenue alone does not explain which products, regions, or financial periods contribute most to business performance. Product, regional, and time-based analysis provides additional context.

**4. Target performance requires a separate assessment.**

Comparing sales across territories with assigned targets provides another way to evaluate performance. This analysis considers territory sales against targets rather than assuming that all territory sales represent an individual's personal sales.

**5. The reporting period requires consideration.**

The dataset covers 1 July 2017 to 31 May 2020. The 2020 financial year therefore contains 11 months of data rather than a complete 12-month period. Comparisons involving FY2020 should take this into account.

## 11. Business Recommendations

Based on the overall financial results and the areas examined in the analysis, the following actions are recommended:

**1. Review cost management.**

With costs accounting for a substantial proportion of revenue, the business should investigate major cost drivers and identify opportunities to improve operational efficiency without compromising product quality.

**2. Prioritise profitability alongside revenue growth.**

Sales growth should not be the only measure of success. Management should monitor profit and profit margin to understand whether increased sales are translating into stronger financial performance.

**3. Review product-level performance.**

Products and subcategories should be evaluated based on both revenue and profitability. This can help management identify products that contribute strongly to profit and those that may require pricing or cost reviews.

**4. Monitor regional performance.**

Regional and country-level sales contributions should be reviewed regularly to identify areas of strong performance and territories that may require additional attention.

**5. Track territory performance against targets.**

Management should regularly compare territory sales with assigned targets, investigate performance gaps, and use the results to support more informed sales planning.

**6. Use consistent financial-period comparisons.**

Financial performance should be compared across equivalent reporting periods, especially when evaluating FY2020, which contains only 11 months of available data.

## 12. Dashboard Development

**Status: In Progress**

Individual visualisations and analytical components have been created. The next stage is to arrange them into a structured and interactive Power BI report.

The planned report pages are:

- **Overview:** A summary of key sales and financial performance indicators.
- **Profit:** Analysis of profit, profit margins, and product profitability.
- **Performance:** Analysis of territory sales against assigned targets.
- **Product Details:** A hidden drill-through page for more detailed product analysis.

The dashboard layout, arrangement, and final report presentation will be updated after development is complete.

## 13. Conclusion

This project demonstrates how Power BI can be used to transform sales and financial data into meaningful business information.

Through data preparation, data modelling, DAX calculations, and visualisation, the analysis examines revenue, costs, profitability, product performance, regional contributions, and territory performance against targets.

One of the key observations is that substantial revenue does not automatically translate into strong profitability. The overall profit margin of approximately 1.29% reinforces the need for businesses to monitor costs and profitability alongside sales growth.

The analysis provides a foundation for more informed decisions around cost management, product performance, regional sales, and target monitoring.

Dashboard development is still in progress, and the final report presentation will be added once completed.

## 14. Project Status

| Project Component | Status |
|---|---|
| Data Import | Completed |
| Data Preparation | Completed |
| Data Modelling | Completed |
| DAX Measures | Completed |
| Individual Visualisations | Completed |
| Dashboard Arrangement | In Progress |
| Final Report Presentation | In Progress |

---

*Project developed using Power BI as part of a practical training exercise at Incubator Hub.*

