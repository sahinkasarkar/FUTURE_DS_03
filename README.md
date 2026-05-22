# Ecommerce Funnel & Conversion Performance Dashboard

## Project Overview
This project analyzes ecommerce customer behavior and funnel conversion performance using the Ecommerce Behavior Dataset (October 2019). The dashboard was developed in Microsoft Power BI to identify customer drop-off points, analyze conversion rates, evaluate category and brand performance, and generate actionable business insights.

The project focuses on understanding how users move through the ecommerce funnel:

**View → Cart → Purchase**


## Project Objective
The main objectives of this project were to:

- Analyze ecommerce funnel performance
- Measure conversion rates at each funnel stage
- Identify customer drop-off points
- Analyze top-performing categories and brands
- Monitor revenue and purchase trends
- Build an interactive Power BI dashboard
- Provide recommendations to improve conversions


## Tools Used
- Microsoft Power BI
- Power Query Editor
- DAX (Data Analysis Expressions)


## Dataset Used
Dataset: **Ecommerce Behavior Dataset (2019-Oct.csv)**

Source:  
https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store

## Project Workflow

### 1. Data Import
- Imported the `2019-Oct.csv` dataset into Power BI

### 2. Data Cleaning
- Removed unnecessary columns
- Replaced missing values with `"Unknown"`
- Corrected data types
- Created date fields
- Filtered required event types:
  - view
  - cart
  - purchase

### 3. KPI & Funnel Metric Creation
Created DAX measures for:
- Visitors
- Carts
- Purchases
- View → Cart Conversion %
- Cart → Purchase Conversion %
- Revenue

### 4. Dashboard Development
Built an interactive dashboard to analyze:
- Funnel conversion performance
- Customer drop-off points
- Revenue analysis
- Purchase trends
- Category and brand performance

## Key Insights
- Major customer drop-off occurs during the **View → Cart** stage.
- Only **11.15%** of users move from product views to cart additions.
- Cart → Purchase conversion rate is relatively strong at **60.15%**.
- Electronics categories generated the highest purchases and revenue.
- Samsung emerged as the top-performing brand.
- Revenue contribution is concentrated among a few high-performing categories.

## Dashboard Features
- KPI Cards
- Customer Conversion Funnel
- Daily Purchase Trend Analysis
- Top Categories by Purchases
- Top Brands by Purchases
- Revenue Contribution Analysis
- Interactive Filters and Slicers
- Reset button

## Skills Demonstrated
- Funnel Analysis
- Ecommerce Analytics
- Data Cleaning & Transformation
- DAX Calculations
- KPI Reporting
- Data Visualization
- Dashboard Design
- Business Intelligence
- Insight Generation

## Dashboard Preview

![Dashboard Preview](Dashboard.png)


## Power BI Dashboard File
https://drive.google.com/file/d/1Nb9smRdQd1LKykvSfA2x9EP5LlTnPrld/view?usp=drive_link

## Author
**Sahinka Sarkar**
