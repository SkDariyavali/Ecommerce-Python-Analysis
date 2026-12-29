# Olist Brazilian E-Commerce Data Analysis Using Python

![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

## Project Overview

An end-to-end e-commerce data analytics project using the Olist Brazilian E-Commerce dataset.

This project analyzes sales performance, customer behavior, product categories, seller performance, regional markets, delivery operations, payment preferences and customer satisfaction.

## Author

**Shaik Dariyavali**

GitHub: [SkDariyavali](https://github.com/SkDariyavali)

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Pillow

## Dataset Information

- Dataset: Olist Brazilian E-Commerce Public Dataset
- Country: Brazil
- Analysis Period: 2016–2018
- Total CSV Files: 9
- Original Records: 1,550,922
- Total Orders: 99,441
- Final Sales Records: 112,650

Dataset Source: [Kaggle - Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Project Objectives

- Analyze revenue and sales performance.
- Identify top-performing categories, products and sellers.
- Understand customer purchasing behavior.
- Evaluate delivery and logistics efficiency.
- Analyze payment methods and installment preferences.
- Measure customer satisfaction using review scores.
- Generate actionable business recommendations.

## Project Workflow

1. Data Import and Understanding
2. Data Quality Assessment
3. Data Cleaning
4. Feature Engineering
5. Data Transformation and Merging
6. Exploratory Data Analysis
7. Data Visualization
8. Business Insights and Recommendations
9. Final Project Validation

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Orders | 99,441 |
| Delivered Orders | 96,478 |
| Merchandise Revenue | R$13,221,498.11 |
| Freight Value | R$2,198,275.64 |
| Total Item Value | R$15,419,773.75 |
| Average Order Value | R$137.04 |
| Delivered Customers | 93,358 |
| Products Sold | 110,197 |
| Delivery Rate | 97.02% |
| Cancellation Rate | 0.63% |
| On-Time Delivery Rate | 91.89% |
| Repeat Purchase Rate | 3.00% |
| Average Review Score | 4.16/5 |
| Positive Review Rate | 78.92% |

## Executive KPI Dashboard

![Executive KPI Dashboard](Visualizations/01_Executive_KPI_Dashboard.png)

## Monthly Revenue Trend

![Monthly Revenue Trend](Visualizations/02_Monthly_Revenue_Trend.png)

## Product Category Performance

![Category Revenue](Visualizations/05_Top_10_Categories_by_Revenue.png)

## Regional Revenue Performance

![State Revenue](Visualizations/07_State_Wise_Revenue_Performance.png)

## Customer Purchase Behavior

![Customer Behavior](Visualizations/09_Customer_Purchase_Behavior.png)

## Delivery Performance

![Delivery Performance](Visualizations/10_Delivery_Performance.png)

## Payment Method Distribution

![Payment Methods](Visualizations/12_Payment_Method_Distribution.png)

## Customer Review Distribution

![Customer Reviews](Visualizations/14_Customer_Review_Distribution.png)

## Delivery, Satisfaction & Freight Dashboard

![Final Dashboard](Visualizations/15_Delivery_Satisfaction_Freight_Dashboard.png)

## All Visualizations

The project includes 15 high-resolution PNG visualizations at 300 DPI.

1. Executive KPI Dashboard
2. Monthly Revenue Trend
3. Yearly Revenue Performance
4. Order Status Distribution
5. Top 10 Categories by Revenue
6. Top 10 Categories by Sales Volume
7. State-wise Revenue Performance
8. Top 10 Sellers by Revenue
9. Customer Purchase Behavior
10. Delivery Performance
11. State-wise Delivery Delays
12. Payment Method Distribution
13. Credit Card Installment Behavior
14. Customer Review Distribution
15. Delivery, Satisfaction and Freight Dashboard

## Key Business Insights

- November 2017 recorded the highest monthly revenue of R$987,765.37.
- Revenue increased by 141.13% between the recorded January–August periods of 2017 and 2018.
- Health & Beauty was the highest revenue-generating category.
- Bed Bath Table recorded the highest sales volume.
- Sao Paulo contributed 38.33% of merchandise revenue.
- Only 3.00% of delivered customers made repeat purchases within the observed period.
- Credit cards contributed 78.46% of delivered-order payment value.
- On-time deliveries received an average review score of 4.29 compared with 2.57 for late deliveries.
- Shipping distance showed positive correlations with freight cost and delivery duration.

## Business Recommendations

- Evaluate customer loyalty and retention strategies.
- Improve delivery reliability and shipment monitoring.
- Investigate regional logistics bottlenecks.
- Prioritize inventory planning for high-performing categories.
- Maintain flexible and reliable payment options.
- Evaluate regional fulfillment strategies to reduce logistics costs.

## Data Validation

| Validation Type | Result |
|---|---:|
| EDA Validation Checks | 23/23 |
| Visualization File Checks | 15/15 |
| Final Project Checks | 11/11 |
| Failed Checks | 0 |

All implemented validation checks passed successfully.

## Project Structure

    Ecommerce-Python-Analysis/
    |
    |-- Dataset/
    |-- Notebooks/
    |   |-- Ecommerce_Python_Analysis.ipynb
    |-- Visualizations/
    |   |-- 15 PNG visualization files
    |-- requirements.txt
    |-- README.md

## How to Run the Project

1. Clone or download this repository.
2. Download the original Olist dataset from Kaggle.
3. Place all nine CSV files inside the Dataset folder.
4. Install Python 3.13 and the required libraries.

    pip install -r requirements.txt

5. Launch Jupyter Notebook from the project root.

    jupyter notebook

6. Open Notebooks/Ecommerce_Python_Analysis.ipynb.
7. Restart the kernel and run all cells.

## Project Limitations

- The analysis uses historical data from 2016–2018.
- Partial-year data limits annual growth comparisons.
- Monthly growth is calculated only between consecutive recorded calendar months.
- Customer satisfaction is based on numerical review scores.
- Shipping distances are approximate straight-line distances based on ZIP-code coordinates.
- Distance analysis is performed at the item level.
- Correlation does not imply causation.
- Merchandise revenue does not represent profit.

## Conclusion

This project demonstrates practical skills in Python programming, data cleaning, feature engineering, relational data merging, exploratory data analysis, data visualization and business intelligence.

The analysis provides insights into sales performance, customer retention, delivery reliability and marketplace operations.

## Acknowledgements

Dataset provided by Olist through Kaggle.
