Telco Customer Churn Analysis: Data Wrangling
Project overview: This project is part of a one week learning sprint. The first day focuses on data wrangling using Pandas and NumPy to uncover why the customers are leaving.

The Goal: Identify trends in customer retention (churn) to help a telecommunications company understand which segments are most at risk.

Data Wrangling & Cleaning Steps
To prepare the dataset for analysis, I performed the following:

-Loading & Type Conversion: Loaded the Kaggle Telco Churn dataset and converted the  TotalCharges column to numeric using errors='coerce' to handle hidden blank spaces.

-Handling Missing Values: Identified 11 missing values in TotalCharges created by the  type conversion and resolved them using .fillna(0).

-Feature Transformation: Mapped the categorical Churn column from 'Yes'/'No' to numeric  1/0 to enable statistical calculations.

-Grouping & Aggregation: Leveraged .groupby() and .mean() to compare behaviors between  customers who stayed and those who quit.

Key Data Insights
By analyzing the wrangled data, I uncovered the following critical drivers of churn:

The Fiber Optic Trap: Customers with Fiber optic service have a churn rate of 41.89%, nearly double the overall company average of 26.54%.

Contract Volatility: Month-to-month contracts see a staggering churn rate of 42.7%, while Two-year contracts are highly stable at only 2.8%.

Price Sensitivity: Customers who quit were paying an average of $74.44/month, whereas those who stayed paid only $61.27/month.

The 18-Month Threshold: On average, customers who churn leave after ~18 months, while loyal customers average over 3 years (37.5 months) of tenure.

Technologies Used
Python

Pandas

NumPy

Jupyter Notebook
