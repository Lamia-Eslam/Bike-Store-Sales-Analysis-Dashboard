# Bike Store Sales Analysis & Business Intelligence Dashboard

## Project Overview

This project analyzes Bike Store sales data from 2016 to 2019 using Power BI, with the goal of evaluating business performance, identifying sales trends, and uncovering opportunities for improving revenue and product performance.

The project goes beyond sales visualization by exploring the relationships between regions, sales channels, product categories, pricing, and discount strategies.

## Tools & Technologies

- **Power Query:** Data cleaning, transformation, and combining sales data from multiple Excel sheets and workbooks.
- **Power BI Data Modeling:** Building a unified data model and connecting sales data with Product, Region, and Channel lookup tables.
- **DAX:** Creating calculated measures, KPIs, previous-year revenue, and variance calculations.
- **Time Intelligence:** Using `SAMEPERIODLASTYEAR` for year-over-year comparisons.
- **Data Visualization:** Designing interactive dashboards with charts, KPIs, and slicers.

## Data Preparation & Modeling

- Combined four annual sales datasets (2016–2019) from separate Excel sheets into one unified `All Sales` query using Power Query.
- Imported Product, Region, and Channel lookup tables from a separate Excel workbook.
- Established relationships between the sales table and lookup tables to create a structured data model.
- Created a dedicated Date Table to support time-based analysis.

## DAX & Business Metrics

Created DAX measures to calculate:
- Total Revenue
- Previous Year Revenue (Revenue LY)
- Revenue Variance

Used `CALCULATE` and `SAMEPERIODLASTYEAR` to compare current-year revenue against the previous year.

Added conditional indicators to highlight positive and negative revenue variance using green upward and red downward arrows.

Year-over-year comparison KPIs were designed to appear only when a single year is selected, ensuring meaningful comparisons without combining multiple years into misleading cumulative results.

## Dashboard Structure

### Page 1 – Sales Performance Overview

An interactive overview of business performance featuring:
- KPI Cards: Items Sold, Revenue, Revenue LY, Variance %, and total Commissions.
- Revenue by Region.
- Revenue and Quantity by Sales Channel.
- Revenue Trends over time (Year / Quarter / Month) based on the chosen hierarchy.
- Top 5 Products by Revenue.
- Revenue and Quantity by Category.
- Commission by Category.
- Region and Year slicers.

### Page 2 – Product & Discount Analysis

A deeper investigation into product performance and pricing, focusing on low-performing regions, categories and products, featuring:
- Decomposition Tree: Category → Product → Region.
- Average Discounts by Category.
- Bottom 5 Products by Revenue.
- Average Prices by Category.
- Total Items Sold KPI.

This page was designed without slicers to provide an unrestricted view of product-level performance and highlight weaker areas that might otherwise be hidden by filters.

## Key Business Insights

**1. Regional Performance**
- Cairo and Giza consistently led in sales performance across the analyzed metrics.
- Sinai and Upper Egypt recorded the lowest performance.

**2. Sales Channel Performance**
- Wholesale was the strongest sales channel.
- Door-to-door recorded the lowest performance.

**3. Product Category Performance**
- Bikes generated the highest revenue despite relatively low sales volume, mainly due to their higher average selling prices.
- Other categories generated considerably higher sales volumes but lower revenue compared to Bikes.
- Components was the weakest-performing category, with Saddles recording particularly low sales and revenue.

**5. Pricing & Discount Strategy**
- Discount levels were relatively similar across product categories despite significant differences in their price ranges.
- Applying similar discount rates to lower-priced categories may unnecessarily reduce revenue, while higher-priced products such as Bikes may be better positioned to absorb comparable discounts.

## Business Recommendations

- Review the discount strategy by product category instead of applying similar discount rates across products with very different price levels.
- Investigate the weak performance of Components and individual products such as Saddles.
- Evaluate opportunities to improve sales through the underperforming Door-to-door channel.

## Project Outcome

Built a two-page interactive Power BI dashboard that combines multi-year sales analysis, time intelligence, product performance evaluation, and business insights to support more informed commercial decisions.
