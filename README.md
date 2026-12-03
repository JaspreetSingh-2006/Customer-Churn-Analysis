# Customer Churn Analysis & Business Insights

## Project Overview

Customer Churn Analysis is a data analytics project that explores customer behaviour, subscription patterns, retention, and revenue at risk.

The objective of this project is to identify factors associated with customer churn, understand customer cancellation behaviour, analyze subscription performance, and generate actionable business insights that can help improve customer retention.

The project uses Python, Pandas, NumPy, SQL, Matplotlib, and Seaborn to perform data cleaning, data preprocessing, feature engineering, exploratory data analysis (EDA), and visualization.

## Objectives

- Analyze overall customer churn and retention rates.
- Identify which subscription plans have higher churn rates.
- Compare monthly and annual contract performance.
- Analyze customer churn across different states.
- Understand cancellation reasons.
- Calculate monthly charges associated with churned customers.
- Examine customer complaints, escalations, and satisfaction scores.
- Identify areas where customer retention strategies could be improved.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| SQL / SQLite | Database management and data extraction |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis and documentation |
| Power BI | Dashboard visualization (planned) |

## Key Performance Indicators (KPIs)

The following KPIs were calculated from the project dataset:

| KPI | Result |
|---|---:|
| Total Customers | 21 |
| Churned Customers | 6 |
| Retained Customers | 15 |
| Churn Rate | 28.57% |
| Retention Rate | 71.43% |
| Monthly Charges at Risk | 73.94 |
| Average Monthly Charges | 18.85 |

*Note: The dataset does not specify a currency unit. Monthly charges are therefore presented without a currency symbol.*

## Business Questions Answered

1. What is the overall customer churn rate?
2. What percentage of customers are retained?
3. Which subscription plan has the highest churn rate?
4. Which contract type experiences more customer churn?
5. Which states have higher customer churn rates?
6. Which subscription acquisition source has the highest churn rate?
7. What are the most common reasons for customer cancellations?
8. How much monthly recurring revenue is associated with churned customers?
9. What is the average monthly charge per customer?
10. How do customer complaints and escalations relate to churn?
11. What are the customer satisfaction scores among customers with recorded support interactions?
12. Which customer segments should be investigated for retention improvements?

## Key Business Insights

### 1. Overall Customer Churn
- Total customers analyzed: 21.
- 6 customers have churned.
- 15 customers have been retained.
- Overall churn rate is 28.57%.

### 2. Churn by Plan Type
- Basic Plan: 60% churn rate (3 out of 5 customers).
- Standard Plan: 22.22% churn rate (2 out of 9 customers).
- Premium Plan: 14.29% churn rate (1 out of 7 customers).

**Insight:** The Basic Plan has the highest observed churn rate and deserves further investigation.

### 3. Churn by Contract Type
- Monthly Contract: 55.56% churn rate (5 out of 9 customers).
- Annual Contract: 8.33% churn rate (1 out of 12 customers).

**Insight:** Monthly-contract customers show substantially higher churn in this sample than annual-contract customers.

### 4. Churn by Subscription Source
- Referral: 83.33% churn rate (5 out of 6 customers).
- Paid: 16.67% churn rate (1 out of 6 customers).
- Organic: 0% churn rate (0 out of 9 customers).

**Insight:** Referral-acquired customers have the highest observed churn rate. The acquisition journey and customer expectations should be investigated.

### 5. Churn by State
- Karnataka: 100% (2 out of 2 customers).
- Meghalaya: 66.67% (2 out of 3 customers).
- Telangana: 50% (1 out of 2 customers).
- Delhi: 25% (1 out of 4 customers).

**Insight:** Karnataka and Meghalaya have higher observed churn rates, but their small customer counts mean these percentages should not be treated as reliable regional trends.

### 6. Cancellation Reasons
Among the six churned customers:
- Switched to competitor: 2 customers.
- Too expensive: 1 customer.
- Not enough content: 1 customer.
- Poor streaming quality: 1 customer.
- Forgot to cancel trial: 1 customer.

**Insight:** Competitor switching is the most frequently recorded cancellation reason.

### 7. Revenue at Risk
- Monthly charges associated with churned customers: 73.94.
- Average monthly charges across all customers: 18.85.

**Insight:** The business should investigate retention opportunities among customers who have cancelled to understand the potential impact on recurring revenue.

## Project Workflow

1. Data collection and database exploration.
2. Data extraction using SQL and SQLite.
3. Data cleaning and preprocessing using Pandas.
4. Handling missing values and correcting data types.
5. Feature engineering.
6. Joining customer, subscription, and support datasets.
7. Exploratory Data Analysis (EDA).
8. Customer segmentation and churn analysis.
9. KPI calculation.
10. Data visualization and business insights.

## Business Recommendations

Based on the observed results:

- Investigate why Basic Plan customers have higher churn.
- Explore retention incentives for monthly-contract customers.
- Review the referral acquisition process and customer expectations.
- Investigate competitor switching and pricing concerns.
- Improve content availability and streaming quality.
- Monitor customer complaints and satisfaction.
- Collect more customer data before making regional business decisions.

## Project Limitations

- The current dataset contains only 21 customer records.
- The results are descriptive and should not be generalized to a larger customer population.
- Some support information is missing for customers without recorded support interactions.
- Correlation and observed patterns do not establish causation.
- The revenue figures have no specified currency unit.
- The project currently focuses on exploratory data analysis, not a validated predictive machine learning model.

## Future Improvements

- Build an interactive Power BI dashboard.
- Expand the dataset to thousands of customer records.
- Develop customer churn prediction models using Scikit-learn.
- Compare Logistic Regression, Decision Tree, and Random Forest.
- Evaluate models using precision, recall, F1-score, and ROC-AUC.
- Develop customer segmentation and retention strategies.

## Conclusion

This project demonstrates practical data analytics skills through customer data processing, SQL database connectivity, exploratory data analysis, KPI calculation, and business interpretation.

It provides insights into customer retention, subscription performance, cancellation behaviour, and revenue at risk.

The project helped develop practical experience with Python, Pandas, NumPy, SQL, and data visualization while applying analytical techniques to a business problem.

---

**Project Category:** Data Analytics / Business Intelligence

**Author:** Jaspreet Singh

**Academic Background:** Final-Year B.Tech Computer Science and Engineering
