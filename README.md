Sales Data Analysis and Interactive Dashboard (Excel)
Project Overview
This project is an Excel-based sales analysis workbook built to organize transaction data, calculate key business metrics, analyze customer and sales performance, and present results through a dashboard.

The workbook uses Excel formulas, date and time functions, filtering, conditional formatting, scenario analysis, regression output, customer analysis, PivotTable-style summaries, and dashboard charts.
Dataset
The workbook contains 250 sales transactions covering 11 April 2024 to 11 April 2025.

The original data includes these fields:
Column	Description
Transaction_ID	Unique transaction reference
Date	Transaction date
Customer_ID	Customer identifier
Customer_Name	Customer name
Product_ID	Product identifier
Product_Name	Product name
Category	Product category
Quantity	Number of units sold
Unit_Price	Price per unit
Payment_Method	Payment method used
Region	Sales region
Customer_Segment	Customer segment
Customer_Since	Customer registration date
Total_Amount	Total transaction amount


Workbook Structure
The Excel workbook contains the following worksheets:
Worksheet	Purpose
raw data	Original transaction dataset
sales_data	Structured sales data formatted as an Excel table
Date_Analysis	Date calculations, current date/time, customer age, and month-end date
filter function	Worksheet for demonstrating Excel FILTER functionality
conditional formating	Worksheet for conditional formatting
timestamp	Timestamp column using the current date
what if analysis	Scenario Manager summary with Best Case, Normal Case, and Worst Case scenarios
linear regression	Regression summary output
analysis	Key performance indicators and sales by region
Customer Analysis	Customer purchase totals and transaction counts
pivot table	Sales summaries by category, month, payment method, and region
dashboard	KPI summary and three charts


Main Analysis and Features
1. Data Organization
- Keeps the original sales records in a dedicated worksheet.
- Formats the sales data as an Excel table for easier sorting, filtering, and reference.
- Uses transaction, customer, product, category, region, and payment details for analysis.
2. Date and Time Analysis
The Date_Analysis worksheet demonstrates date-related calculations, including:
- TODAY() for the current date.
- NOW() for the current date and time.
- DATEDIF() for calculating customer age/tenure from the customer-since date.
- EOMONTH() for finding the month-end date.
3. FILTER Function
The filter function worksheet is included for demonstrating Excel's FILTER() function to return records that match selected criteria.
4. Conditional Formatting
The conditional formating worksheet is included to demonstrate conditional formatting for highlighting important values and patterns in the sales data.
5. Timestamp
The timestamp worksheet contains a timestamp column populated using the current date. Since TODAY() and NOW() are volatile functions, their displayed values can update when Excel recalculates the workbook. For a permanent entry timestamp, copy the result and paste it as a value.
6. What-If Analysis
The what if analysis worksheet contains a Scenario Manager summary with:
- Best Case
- Normal Case
- Worst Case
The summary displays scenario changing cells and result cells as recorded in the workbook.
7. Linear Regression
The linear regression worksheet contains a regression summary output. The recorded output includes:
- Multiple R: approximately 0.9288
- R Square: approximately 0.8628
- Adjusted R Square: approximately 0.8616
- Standard Error: approximately 384.04
- Observations: 250
The R Square value indicates that the fitted regression model explains about 86.3% of the variation in the dependent variable for the data used in that regression. Refer to the worksheet's input and output labels when interpreting the model.
8. KPI and Customer Analysis
The analysis worksheet calculates key metrics from the raw data. The workbook's recorded KPI values include:
KPI	Value
Total Revenue	229,192.47
Total Transactions	250
Total Quantity Sold	753
Average Order Value	916.77
Unique Customers	50
Highest Transaction	4,499.95
Lowest Transaction	59.99


The Customer Analysis worksheet summarizes total purchases and transaction counts by customer.
9. Pivot Summaries
The pivot table worksheet contains summaries for sales by:
- Product category
- Month
- Payment method
- Region
10. Dashboard
The dashboard worksheet contains KPI formulas and three charts to support visual review of sales performance.
Key Findings from the Raw Data
Based on the 250 records in raw data:
- Total transaction value is 229,192.47.
- Electronics is the largest category by transaction value.
- The East region has the highest total sales among the five regions.
- There are 50 unique customers and 753 units sold.
How to Use the Workbook
1. Open final project.xlsx in Microsoft Excel.
2. Start with raw data to review the original transactions.
3. Use sales_data when sorting, filtering, or adding structured records.
4. Review the analysis worksheets for date calculations, filtering, conditional formatting, scenarios, regression, and customer summaries.
5. Open pivot table to review grouped sales summaries.
6. Open dashboard to view the KPI summary and charts.
7. If you change or add source records, update formula ranges and refresh/rebuild relevant PivotTables and charts so that the summaries reflect the latest data.
Important Validation Note
The analysis KPI formulas calculate total revenue from all 250 records in raw data (229,192.47). However, the saved pivot table worksheet currently shows a grand total of 100,576.73 for its displayed category/payment summaries. These figures do not match the raw-data total. Refresh or rebuild the PivotTables using the full raw data range before relying on those pivot totals. Also verify the regression worksheet's input-variable labels and ranges before interpreting its results.
Tools and Excel Features Used
- Microsoft Excel
- Excel Tables
- SUM(), COUNTA(), AVERAGE(), MAX(), and MIN()
- TODAY(), NOW(), DATEDIF(), and EOMONTH()
- FILTER()
- Conditional Formatting
- What-If Analysis / Scenario Manager
- Data Analysis ToolPak / Linear Regression
- Customer-level aggregation formulas such as SUMIF() and COUNTIF()
- PivotTables and charts
Project Objective
The objective of this project is to demonstrate how Microsoft Excel can be used to transform raw transaction records into useful sales summaries, customer insights, statistical analysis, and a visual dashboard that supports business decision-making.
