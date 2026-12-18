# Telco Customer Churn Analysis

Introduction

A common issue for telecommunication services or companies providing recurring services in general is retaining its customers. These customers may cancel services on their own for a variety of reasons. This is called churn. Churn is detrimental for business success because it results in missed revenue opporunity. 

In this project, I will analyze the dataset titled "IBM Telco Customer Churn" to discover any trends in consumer behavior associated with customer churn and look into some suggestions that could increase retention. This dataset is composed of 7,043 rows of data. It includes important customer information such as demographics, service information, tenure, contract information, monthly costs, and whether or not the customer churned. 

This project is designed to explore important customer data to understand patterns in customer churn. These insights will allow us to make more educated data-driven decisions that could boost revenue long-term and build a stronger connection with our customers. 

Driving Questions and Key Performance Indicators

1. What percent of customers are churning?
2. Does a shorter or longer tenure associate with higher churn rates?
3. Does contract length associate with higher churn rates?
4. What product segments association with higher churn rates?
5. Do higher monthly charges associate with higher churn rates?

Based on this information, we need to decide which groups should be targeted to address larger churn rates and what advice would be helpful to target these rates. 


Tools 

Excel for inital data examination.
SQL via Google BigQuery for data cleaning, data exploration, and analysis.
Power BI for data visualization.

Data Exploration

I conducted data cleaning through SQL to identify null values and duplicates.

Data Cleaning

Data appeared to be cleaned prior to access through Kaggle. However, the data type for "TotalCharges" was presented in the form of a string while "MonthlyCharges" was presented in the form of a float. I replaced the table to make both data types consistent as floats. 

Data Analysis

In this step, I conducted several SQL queries to gather relevant consumer behavior information. I gathered summary statistics in churn as a percentage of total customers. I then gathered stastics on average monthly chargers, total charges, and tenure. I then gathered chrun rate relative to contract type, internet service type, tenure length, monthly charges, and whether or not they had received tech support. 

Dashboard

<img width="601" height="339" alt="image" src="https://github.com/user-attachments/assets/c84f5bdc-8a0b-4fdf-828e-2a5478327465" />


Significant Takeaways
1. 1,869 of the 7,043 telecommunications customers churned, resulting in a 26.54% churn rate.
2. The average customer tenure was just over 32 months with a maximum tenure of 72 months. A common occurence in the dashboard was higher churn rates for shorter tenures.
3. The monthly charge group with the highest churn rate was $75-100 and the monthly charge group with the lowest churn rate was $0-25.
4. The month-to-month contract type had a significantly larger churn rate than the next longest contract type (42.71% for month-to-month and 11.27% for one-year).
5. Customers who did not receive tech support had a significantly higher churn rate than those who did (41.64% vs 15.17%).
6. Customers who had Fiber Optic internet had a significantly higher churn rate than DSL and those without internet service (41.89% for Fiber Optic, 18.96% for DSL, and 7.40% for No Internet Service).

It appears that a majority of churn is associated with shorter tenures, higher monthly costs, shorter contract types, Fiber Optic internet plans, and a lack of tech support use. The biggest issue our company is facing in this scenario is a lack of customer commitment. This lack of commitment, paired with services issues, is making it difficult to maximize revenue.

Suggestions
1. Since Fiber Optic internet usage results in a higher churn rate compared to other internet services. It would be wise to investigate service quality and customer satisfaction to receive critical feedback to make Fiber Optic internet reliable.
2. Since higher churn rates are present in customers with shorter tenures, prioritizing a strong relationship with new customers would be extremely beneficial. This could including informing these new customers of tech support, customer services, or any other helpful tool that would benefit the relationship between service and customer.
3. Since monthly charges have some association with churn rate, competitive pricing may be beneficial to retaining customers. Most people who have internet services tend to switch services depending on pricing and quality of service. If we can manage to offer competitive pricing while ensuring quality of service, potential for growth would be significant.
4. Since month-to-month contract types yield the highest churn and 2-year contracts yield the lowest churn, we can observe that low commitment contract types are more likely to result in churn than longer contract types. In this scenario, the company would benefit from incentivizing customers to switch to longer contract types. There are a variety of incentives the company could implement, such as monthly bill discount, setup and/or equipment fee reduction, loyalty rewards, etc.

It is important to note that qualitative feedback and reasoning for churn is not available in this dataset. We have no knowledge of why customers are discontinuing their services. Customer feedback tools would be extremely beneficial to making solidified analysis and subsequent recommendations. 

To measure the effectiveness of these suggestions over a 12 month period, you could observe
1. Churn rate
2. Revenue per customer
3. Contract conversion rate
4. Incentive cost analysis

