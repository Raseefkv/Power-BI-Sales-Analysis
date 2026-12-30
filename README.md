# Power BI Sales Analysis

## Dashboard Preview

![Power BI Sales Analysis Dashboard](Preview/dashboard.png)

## Overview

This project involves cleaning and analyzing sales data using Microsoft Power BI. It explores regional order distribution, popular products, and profit trends through interactive visualizations.

## Tools Used
- Power BI
- Power Query
- DAX

## Data Cleaning
- Removed duplicate records.
- Handled missing values in relevant columns.
- Replaced missing customer names, regions, and product names with "Unknown".
- Derived missing values in UnitPrice, Sales, Cost, and Profit using relationships between the columns.
- Standardized the OrderDate column.
- Removed one record with an unrecoverable missing order date.

## Analysis
- Analyzed order distribution across regions.
- Identified the top 5 products based on order count.
- Examined profit trends over time.

## DAX Calculations
- **EastRegionOrders:** Created a calculated table containing orders from the East region.
- **ProfitCostDifference:** Created a calculated column to calculate the difference between Profit and Cost.
- **TotalProfit:** Created a measure to calculate total profit.

## Dataset

The project uses `SalesData_1000Rows_WithIssues_copy.csv`, included in the `Raw Data` folder.
