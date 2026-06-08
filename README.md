DecodeLabs Internship – Project 1

Project Overview

This project focused on understanding, cleaning, and visualizing an e-commerce sales dataset. The work was completed using Microsoft Excel and followed a structured data analysis workflow consisting of dataset understanding, data cleaning, and data visualization.


Task 1: Data Collection and Dataset Understanding

Objective

The objective of this task was to:

1. Identify columns and data types.
2. Understand dataset size and features.
3. Describe what the dataset represents.

Process Followed

Step 1: Upload Dataset

The dataset was imported into Microsoft Excel for analysis.

Step 2: Observe Dataset Structure

The column titles were examined to understand the available features in the dataset. A total of 14 columns were identified.

Step 3: Determine Dataset Size

The dataset size was determined by counting the rows and columns.

- Rows: 1,201
- Columns: 14

Step 4: Identify Data Types

Each column was examined to determine its data type.

Examples:

Column- Data Type
OrderID- Text/Identifier
Date- Date
CustomerID- Text
Product- Text
Quantity- Integer
Unit Price- Decimal/Float
Total Price- Decimal/Float

Exploratory Observations

During the initial review, decimal inconsistencies were observed. Some numeric values contained one decimal place while others contained two decimal places.

Step 5: Dataset Description

The dataset appears to represent e-commerce sales transaction records for various products sold between 2023 and 2025.

The dataset contains information such as:

- OrderID
- Date
- CustomerID
- Product
- Quantity
- Unit Price
- Shipping Address
- Payment Method
- Order Status
- Tracking Number
- Items in Cart
- Coupon Code
- Referral Source
- Total Price


Task 2: Data Cleaning

Objective

The purpose of this task was to improve data quality and prepare the dataset for analysis.

Process Followed

Phase 1: Duplicate Check

The dataset was examined for duplicate records.

Result: No duplicate records were found.

Phase 2: Missing Value Identification

Blank and incomplete cells were identified using:

Ctrl + G → Special → Blanks

Excel highlighted all blank cells within the dataset.

Missing Value Treatment

Blank cells found under the Coupon Code column were filled with:

"No CouponCode"

This ensured consistency and removed missing values from the column.

Phase 3: Formatting Corrections

Decimal inconsistencies identified during Task 1 were corrected.

Actions taken:

- Standardized decimal values.
- Ensured all monetary values displayed two decimal places.

Phase 4: Date Format Verification

The date column was reviewed to ensure consistency.

Result: All dates followed a uniform format and required no corrections.

Phase 5: Data Type Verification

A final review was conducted to confirm that all columns contained the correct data types.


Task 4: Data Visualization

Objective

The objective of this task was to create meaningful visualizations that communicate insights from the dataset.

Process Followed

Step 1: Define Required Insights

Key business questions were identified before creating visualizations.

Example:

- Which products were sold the most between 2023 and 2025?

Step 2: Select Appropriate Chart Types

Suitable chart types were chosen based on the nature of each analysis and insight required.

Step 3: Create Pivot Tables

Pivot Tables were used to summarize and aggregate data for visualization purposes.

Step 4: Create Charts

Charts were generated from the Pivot Tables to present findings visually.

Step 5: Improve Presentation

The charts were enhanced by:

- Adding chart titles.
- Naming axes appropriately.
- Improving readability and presentation.

Step 6: Interpret Insights

Insights obtained from each visualization were documented beneath the charts to explain key findings and trends.


Tools Used

- Microsoft Excel
- Pivot Tables
- Excel Charts


Key Skills Demonstrated

- Data Understanding
- Data Cleaning
- Data Quality Assessment
- Missing Value Handling
- Data Formatting
- Exploratory Data Analysis (EDA)
- Pivot Table Analysis
- Data Visualization
- Insight Generation

Conclusion
This project provided practical experience in understanding datasets, performing data cleaning procedures, and creating visualizations to communicate insights effectively. The dataset was successfully prepared for analysis and transformed into meaningful visual reports using Microsoft Excel.