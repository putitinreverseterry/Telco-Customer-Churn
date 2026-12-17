# Telco-Customer-Churn

Introduction

A common issue for telecommunication services or companies that provide recurring services is retaining its customers. These customers may cancel services on their own for a variety of reasons. This is called churn. Churn is detrimental for business success because it results in missed revenue opporunity. 

In this project, I will analyze the dataset titled "IBM Telco Customer Churn" to discover any trends in consumer behavior associated with customer churn. This dataset is composed of 7,043 rows of data. It includes important customer information such as demographics, service information, tenure, contract information, monthly costs, and whether or not the customer churned. 

This project is designed to explore important customer data to understand patterns in customer churn. These insights will allow us to make more educated data-driven decisions that could boost revenue long-term and build a stronger connection with our customers. 

Driving Questions and Key Performance Indicators

1. What percent of customers are churning?
2. Does a shorter or longer tenure associate with churn rates?
3. Does contract length associate with churn rates?
4. What product segments association with larger churn rates?

Based on this information, we need to decide which groups should be targeted to address larger churn rates and what advice would be helpful to target these rates. 


Tools 

Excel for inital data examination,
SQL via Google BigQuery for data cleaning, data exploration, and querying,
Power BI for data visualization

Data Exploration

I conducted data cleaning through SQL to identify null values and duplicates. Those steps can be found here.

Data Cleaning

Data appeared to be cleaned prior to access through Kaggle. However, the data type for "TotalCharges" was presented in the form of a string while "MonthlyCharges" was presented in the form of a float. I replaced the table to make both data types match as floats. 

Data Analysis

In this step, I conducted several SQL queries to gather relevant consumer behavior information. I gathered summary statistics in churn as a percentage of total customers. I then gathered stastics on average monthly chargers, total charges, and tenure. I then gathered chrun rate relative to contract type, internet service type, tenure length, monthly charges, and whether or not they had received tech support. 

Dashboard

<img width="601" height="339" alt="image" src="https://github.com/user-attachments/assets/c84f5bdc-8a0b-4fdf-828e-2a5478327465" />


Significant Takeaways
1.
