

# **2019 E-Commerce Sales Analysis with Python**

## Table of Contents

1. [Project Overview](#project-overview)
2. [Objectives](#Objectives)
3. [Dataset Description](#dataset-description)
4. [Tools and Technologies](#tools-and-technologies)
5. [Data Cleaning and Preparation](#data-cleaning-and-preparation)
6. [Exploratory Data Analysis](#exploratory-data-analysis)
7. [Key Findings and Visualizations](#key-findings-and-visualizations)
9. [Machine Learning_Linear_Regreation](#machine-learning-linear-regreation)
10. [Recommendations](#Recommendations)

## Project Overview

This project analyzes 2019 electronics sales data using Python to uncover sales trends, evaluate product performance, and understand customer purchasing behavior.

The analysis combines 12 monthly sales datasets containing approximately 186,850 original records. After data cleaning and preparation, 185,686 records remained for analysis.

The project explores revenue performance across products, cities, months, days of the week, and hours of the day. It also examines frequently purchased product combinations and applies machine learning models to predict individual transaction sales.

The goal is to transform raw sales data into meaningful business insights that can support inventory planning, marketing strategies, product bundling, and business decision-making.

## Objectives

The primary objectives of this project were to:

1. **Analyze overall sales performance:** Calculate key performance indicators (KPIs), including total revenue, total units sold, total orders, and average order value.

2. **Evaluate product performance:** Identify the highest and lowest revenue-generating products and compare product revenue with sales volume.

3. **Analyze geographical performance:** Determine which cities generate the highest revenue and identify differences in purchasing patterns across locations.

4. **Identify sales trends:** Examine monthly, daily, and hourly sales patterns to understand changes in customer purchasing activity.

5. **Explore customer purchasing behavior:** Identify products frequently purchased.

6. **Apply machine learning:** Develop and evaluate regression models to predict individual transaction sales using product, city, month, and hour.

## Dataset Description

The dataset consists of 12 monthly CSV files containing electronics sales transactions from January through December 2019.

The original dataset contained approximately 186,850 records and six columns. After removing missing values, duplicate records, and repeated header rows, 185,686 records remained for analysis. More columns were also created for analysis. 

### Data Source

The dataset was obtained from a publicly available electronics sales dataset and organized into 12 monthly CSV files for analysis.

## Tools and Technologies

The following tools and libraries were used throughout the project:

| Tool / Technology | Purpose |
|---|---|
| Python | programming language for data analysis |
| Pandas | Data cleaning, manipulation, and aggregation |
| NumPy | Numerical operations and calculations |
| Matplotlib | Data visualization and chart creation |
| Seaborn | Statistical visualizations and exploratory data analysis |
| Scikit-learn | Machine learning model development and evaluation |
| Jupyter Notebook | Interactive analysis and documentation |
| Visual Studio Code | Development environment |
| Tableau | Interactive dashboard for reporting |

## Data Cleaning and Preparation

Before conducting the analysis, the 12 monthly CSV files were combined into a single dataset and cleaned using Pandas.

The following data preparation steps were performed:

1. **Data Import and Consolidation**
   - Imported all 12 monthly CSV files.
   - Combined the files into one DataFrame using Pandas `concat()`.

2. **Missing Value Handling**
   - Identified missing values across the dataset.
   - Removed 545 records containing missing values.

3. **Duplicate Removal**
   - Identified and removed 618 duplicate records.

4. **Repeated Header Removal**
   - Identified and removed one repeated header row that appeared within the dataset.

5. **Data Type Conversion**
   - Converted `Quantity Ordered` to an integer data type.
   - Converted `Price Each` to a floating-point data type.
   - Converted `Order Date` to a datetime data type.

6. **Feature Engineering**
   - Created a `Sales` column by multiplying quantity ordered by price per unit.
   - Extracted `Month`, `Year`, and `Hour` from the order date.
   - Extracted `City` from the purchase address.
   - Created a `Day_of_Week` column to support weekly sales analysis.

#### Final Dataset
Final records | 185,686 |
Final columns after featured engineering | 11 |

The final dataset contained no missing values or duplicate records and was ready for exploratory data analysis.

## Exploratory Data Analysis (EDA)

After cleaning and preparing the dataset, Exploratory Data Analysis (EDA) was performed to identify sales trends, evaluate product performance, and understand purchasing behavior.

The following areas were explored:

### 1. Key Performance Indicators (KPIs)

Calculated the following metrics:

- Total Revenue: $34,465,537.94
- Total Units Sold: 208,812
- Total Orders: 178,437
- Average Order: $193.15
- Average Selling Price: $165.06

### 2. Monthly Sales Analysis

- Analyzed revenue performance across all 12 months.
- Identified December as the highest revenue-generating month.
- Examined month-over-month revenue changes.
- Identified significant increases and decreases in monthly sales.

### 3. Product Performance Analysis

- Identified the highest revenue-generating products.
- Compared product revenue with units sold.
- Analyzed monthly product performance.
- Examined product performance across different cities.

### 4. Geographical Sales Analysis

- Compared revenue across nine cities.
- Identified San Francisco as the highest revenue-generating city.
- Examined monthly revenue performance by city.
- Compared product revenue and sales volume across locations.

### 5. Hourly Sales Analysis

- Analyzed revenue and order volume by hour.
- Identified 7 PM as the highest revenue-generating hour.
- Examined average order value across different hours.

### 6. Day-of-Week Analysis

- Compared revenue across all seven days.
- Identified Tuesday as the highest revenue-generating day.
- Examined differences between weekday and weekend sales.

### 7. Statistical Analysis

- Calculated descriptive statistics for transaction-level sales.
- Examined the distribution of sales using histograms.
- Examined relationships between numerical variables using correlation analysis and a correlation heatmap.
- Used a Q-Q plot to evaluate the distribution of sales against a theoretical normal distribution.

## Key Findings and Visualizations

### 1. Revenue Performance
- Total revenue reached **$34.47 million** across the dataset.
- December generated the highest monthly revenue at **$4.61 million**.
- January recorded the lowest monthly revenue at **$1.82 million**.

![](IMAGE/Monthly_Revenue_2019.jpg)

![](IMAGE/Month-over-Month_Revenue_Growth.jpg)

### 2. Product Performance
- MacBook Pro Laptop was the highest revenue-generating product, contributing **$8.03 million**.
- iPhone generated **$4.79 million**, followed by ThinkPad Laptop at **$4.13 million**.
- The top five products accounted for approximately **65.89%** of total revenue.
- AAA Batteries (4-pack) had the highest sales volume, with **30,986 units sold**.

![](IMAGE/top_5_products_2019.jpg)

### 3. Geographic Performance
- San Francisco led all cities with approximately **$8.25 million** in revenue.
- Los Angeles ranked second at **$5.45 million**.
- San Francisco generated the highest monthly revenue among the nine cities throughout the year.

![](IMAGE/monthly_Revenue_by_City.jpg)

### 4. Hourly Sales Trends
- 7 PM recorded the highest hourly revenue at approximately **$2.41 million**.
- The highest order volume also occurred at 7 PM, with **12,377 orders**.
- Sales activity was generally stronger between 11 AM and 8 PM.

![](IMAGE/hourly_revenue.jpg)

![](IMAGE/Number_of_Orders_per_Hour.jpg)

### 5. Purchasing Behavior
- iPhone and Lightning Charging Cable appeared together in **1,011 orders**.
- Google Phone and USB-C Charging Cable appeared together in **997 orders**.
- These combinations suggest opportunities for product bundles and cross-selling.

![](IMAGE/Product_Quantity_Sold_vs_Average_Price.jpg)

### 6. Day-of-Week Performance
- Tuesday recorded the highest revenue at approximately **$5.09 million**.
- Thursday recorded the lowest revenue at approximately **$4.83 million**.
- Revenue remained relatively consistent throughout the week.

![](IMAGE/daily_revenue.jpg)

## Machine Learning: Linear Regression

A Linear Regression model was developed using Scikit-learn to predict individual transaction sales based on four input features:

- Product
- City
- Month
- Hour

### Model Development
- Selected Product, City, Month, and Hour as independent variables.
- Used one-hot encoding to convert categorical variables into numerical features.
- Split the dataset into 80% training data and 20% testing data.
- Trained the Linear Regression model using Scikit-learn.
- Evaluated predictions using MAE, MSE, RMSE, and R².

![](IMAGE/Actual_Predicted_Sales.jpg)

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | $1.94 |
| Mean Squared Error (MSE) | 153.35 |
| Root Mean Squared Error (RMSE) | $12.38 |
| R² Score | 0.9986 |

### Model Interpretation

The model achieved an R² score of approximately 0.9986 on the test dataset, indicating that it explained approximately 99.86% of the variation in transaction sales within this evaluation.

The MAE of $1.94 indicates that the model's predictions differed from actual transaction sales by approximately $1.94 on average.

### Limitations

- The model predicts individual transaction sales rather than future monthly or daily revenue.

## Recommendations

Based on the exploratory data analysis and findings, the following recommendations could help improve business performance:

### 1. Optimize Inventory Management
Prioritize inventory planning for high revenue products such as MacBook Pro Laptops, iPhones, and ThinkPad Laptops. Maintain sufficient stock of frequently purchased accessories, particularly batteries and charging cables.

### 2. Develop Product Bundles
Use purchasing patterns to create complementary product bundles. For example:
- iPhone + Lightning Charging Cable
- Google Phone + USB-C Charging Cable
- iPhone + Wired Headphones

These combinations could encourage cross-selling and increase revenue per order.

### 3. Prepare for Seasonal Demand
December generated the highest monthly revenue. Businesses should consider preparing inventory, staffing, and promotional campaigns ahead of the holiday season.

### 4. Align Staffing with Customer Activity
Sales and order activity were strongest during the afternoon and evening, particularly around 7 PM. Staffing and customer support resources could be adjusted to accommodate these busier periods.

### 5. Strengthen Geographic Strategies
San Francisco generated the highest revenue among the cities analyzed. Businesses could investigate successful strategies in this market and evaluate opportunities to improve performance in lower-revenue cities.

## Limitations and Future Improvements

Although this project provides useful insights into sales performance and purchasing behavior, there are several limitations and opportunities for improvement.

### Limitations

1. **Limited Time Period:** The dataset contains sales records from 2019 only. The findings may not reflect current market conditions or purchasing behavior.

2. **Limited Customer Information:** The dataset does not include customer demographics, customer profiles, or detailed purchasing histories, limiting customer segmentation and behavioral analysis.

### Future Improvements

- Analyze sales data from additional years to identify long-term trends and seasonal patterns.
- Develop customer segmentation if customer-level data becomes available.
