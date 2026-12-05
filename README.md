# Sales-and-Financial-Performance-Analysis
An end-to-end sales and financial performance analysis using Power BI, exploring revenue, profitability, product performance, regional sales, and salesperson target performance.



## 1. Project Overview

This project focuses on analysing sales and financial performance using a Reseller Sales and Financial Dataset. It was completed as a practical training exercise at Incubator Hub.

The analysis explores revenue, profitability, product performance, regional sales, and salesperson territory performance against assigned targets.

Power BI was used to prepare the data, build relationships between tables, create DAX measures, and develop visualisations to examine business performance and identify areas that require attention.

## 2. Business Problem

The company needs a clearer understanding of its sales and financial performance across products, regions, and financial periods.

High sales revenue does not necessarily translate into high profitability. The business therefore needs to understand its profit margins, identify profitable and loss-making products, monitor regional performance, track sales trends, and evaluate territory sales against assigned targets.

This project explores these areas to provide insights that can support better business decisions.

## 3. Project Objectives

- Analyse revenue, cost, and profit trends across financial periods.
- Evaluate product category and subcategory profitability.
- Compare sales performance across regions and territories.
- Examine product contributions to total revenue and profit.
- Compare salesperson territory sales against assigned targets.
- Develop visualisations to communicate key business performance indicators.

## 4. Dataset Description

The project uses a Reseller Sales and Financial Dataset provided as multiple CSV files.

The dataset consists of seven primary tables:

| Table | Description |
|---|---|
| Sales | Contains sales transaction records. |
| Product | Contains product details and classifications. |
| Reseller | Contains reseller information. |
| Region | Contains sales territory and regional information. |
| Salesperson | Contains salesperson details. |
| SalespersonRegion | Maps salespeople to their assigned territories. |
| Targets | Contains monthly sales targets. |

The Sales table contains 57,851 sales order lines, covering the period from July 2017 to May 2020.

An additional ColorFormats query was used as a formatting helper and was not loaded into the data model.

## 5. Tools and Technologies

- **Power BI Desktop:** Data modelling and visualisation.
- **Power Query:** Data import and transformation.
- **DAX:** Calculated measures and analytical calculations.
- **CSV files:** Source data format.

## 6. Data Cleaning and Preparation

The source files were imported individually into Power Query for preparation.

The preparation process involved:

- Promoting the first rows to column headers.
- Assigning appropriate data types to columns.
- Converting monetary fields to currency format.
- Transforming the TargetMonth column from datetime to date.
- Removing unnecessary time and text components from the target date.
- Renaming the transformed date column.

Most tables required the standard import, header promotion, and data type assignment steps. The Targets table required additional transformations to prepare its date column for the data model.

## 7. Data Modelling

The prepared tables were connected in Power BI to create a data model consisting of nine tables:

- Sales
- Product
- Reseller
- Region
- Salesperson
- Salesperson (Performance)
- SalespersonRegion
- Targets
- Date

The model follows a star-schema structure, with Sales serving as the central fact table and supporting dimension tables providing additional information for analysis.

A separate Targets fact table supports salesperson target analysis, while SalespersonRegion acts as a bridge between salespeople and their assigned territories.

A calculated Date table was also created to support time-based analysis using a July–June financial year.

### Data Model

![Power BI Data Model](images/data-model.png)

## 8. DAX Measures and Calculations

DAX was used to create 18 measures across the Sales and Targets tables.

The measures support:

- **Profitability analysis:** Profit and Profit Margin.
- **Order analysis:** Distinct Orders and Order Lines.
- **Pricing analysis:** Average, Median, Minimum, and Maximum Price.
- **Regional analysis:** Sales contributions and percentage comparisons across regions, countries, and groups.
- **Time intelligence:** Fiscal Year-to-Date Sales and Year-over-Year Sales Growth.
- **Target analysis:** Target, Variance, and Variance Margin.

These measures support the evaluation of financial performance, regional contributions, pricing patterns, and salesperson territory performance against assigned targets.

## 9. Dashboard Development

**Status: In Progress**

Individual visualisations have been created to explore different aspects of the business, including:

- Monthly sales and profit trends.
- Sales distribution across regional groups.
- Product category sales and quantity performance.
- Revenue, profit, and profit margin across financial periods.
- Salesperson territory performance against assigned targets.
- Product and subcategory profitability.

The next stage is to arrange these visualisations into an interactive Power BI report that presents the analysis in a clear and structured format.

---

*Project developed using Power BI as part of a practical training exercise at Incubator Hub.*
