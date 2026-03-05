Retail Sales Performance Dashboard
Project Overview

The Retail Sales Performance Dashboard is a Power BI project designed to analyze and visualize retail sales data. The dashboard provides insights into sales trends, product performance, regional distribution, and customer behavior.

The objective of this project is to transform raw transactional data into meaningful business insights that support data-driven decision-making.

Dataset Description

The project is built using four structured datasets:

Sales Table

Contains transaction-level data:

Order ID

Order Date

Customer ID

Product ID

Region

Quantity

Unit Price

Cost

Return Flag

Customers Table

Contains customer details:

Customer ID

Customer Name

City

Segment

Products Table

Contains product information:

Product ID

Product Name

Category

Date Table

Supports time-based analysis:

Date

Year

Month

Quarter

Data Model

A Star Schema model was implemented:

Sales – Fact Table

Customers, Products, Date – Dimension Tables

Relationships:

Customers (1) → Sales (*)

Products (1) → Sales (*)

Date (1) → Sales (*)

This structure ensures accurate aggregation and efficient filtering across visuals.

Calculated Columns

The following calculated columns were created using DAX:

Total Sales = Quantity * Unit Price
Profit = Total Sales - Cost
Profit Category = IF(Profit > 10000, "High Profit", "Low Profit")
Measures Created

Key performance measures include:

Total Sales Measure

Total Profit

Profit %

Sales YTD

Sales LY

YoY Growth %

Running Total

Advanced Measures

Additional analytical calculations:

Rolling 12 Months Sales

Contribution % by Product

Average Order Value

Repeat Customers

Dashboard Structure
Page 1 – Executive Sales Overview

KPI Cards (Total Sales, Total Profit, Profit %, YoY Growth)

Sales Trend Line Chart

Sales by Region Column Chart

Page 2 – Product Performance Analysis

Top 5 Products by Sales

Category Sales Matrix

Profit by Category Chart

Page 3 – Customer Insights Dashboard

Sales by Customer Segment

Top Customers Table

Customer Growth Trend

Business Insights

The dashboard enables stakeholders to:

Identify top-performing products

Analyze profitable regions

Evaluate customer segments

Monitor sales growth trends

Track long-term business performance

Tools Used

Microsoft Power BI

DAX (Data Analysis Expressions)

Star Schema Data Modeling

Conclusion

This project demonstrates how Power BI can convert raw business data into actionable insights through effective data modeling, DAX calculations, and interactive visualizations. The dashboard provides a comprehensive and dynamic view of business performance.
