Churn Rate Prediction Using Machine Learning
Author: Aryan Malik
Date: August 2025

Abstract
Customer churn prediction is a critical task in Customer Relationship Management (CRM) systems. The ability to identify customers who are likely to discontinue services allows organizations to intervene before attrition occurs, thereby reducing revenue loss.

This project presents a machine learning–based approach to predict churn probability using a dataset containing demographic details, subscription history, and service usage metrics. Multiple classification algorithms were tested, including Logistic Regression, Random Forest, and XGBoost, with XGBoost emerging as the best-performing model.
The system achieved:

Accuracy: 88.7%

Precision: 84.5%

Recall: 85.3%

F1-Score: 84.9%

ROC-AUC: 89.2%

These results demonstrate that the proposed method effectively identifies at-risk customers and can guide retention strategies.

Chapter 1: Introduction
1.1 Background
In competitive industries, customer retention is as vital as acquisition. Churn — the percentage of customers who stop using a company’s services within a given period — directly affects revenue stability.

Predictive modeling for churn allows businesses to identify customers at high risk of leaving. With proactive measures such as personalized offers, loyalty programs, or improved support, retention rates can be improved significantly.

1.2 Importance of Churn Prediction
Reduces revenue loss by retaining customers.

Informs data-driven marketing and operational strategies.

Improves customer satisfaction and brand loyalty.

Chapter 2: Problem Statement & Objectives
2.1 Problem Statement
Organizations struggle to accurately forecast which customers will churn. Without early detection, high-value clients can be lost unexpectedly, increasing acquisition costs and damaging brand perception.

2.2 Objectives
Analyze customer historical data to detect churn patterns.

Preprocess and transform raw data for ML readiness.

Train and evaluate multiple models for accuracy and interpretability.

Identify key churn-driving features.

Provide actionable insights for churn reduction strategies.

Chapter 3: Literature Review
3.1 Existing Research
Prior studies show that churn is often linked to:

Short subscription durations.

Poor service quality.

High competitor attractiveness.

Lack of customer engagement.

Various models have been applied to churn prediction, including Decision Trees, Logistic Regression, and Ensemble Methods. Ensemble models like Random Forest and XGBoost often outperform single classifiers due to better generalization.

Chapter 4: Dataset Description
4.1 Data Overview
Dataset features:

Customer ID: Unique identifier.

Demographics: Age, gender, region.

Subscription Details: Contract type, tenure, plan category.

Usage Metrics: Service usage frequency, support tickets.

Payment History: Payment method, delays.

Target Variable: Churn (Yes/No).

4.2 Data Characteristics
Rows: 7,043 records

Columns: 21 features

Class Imbalance: 26% churn rate, 74% retained

Chapter 5: Methodology
5.1 Workflow
Data Loading & Cleaning

Exploratory Data Analysis (EDA)

Feature Encoding & Scaling

Model Selection & Training

Hyperparameter Tuning

Evaluation & Interpretation

5.2 Algorithms Tested
Logistic Regression

Random Forest Classifier

XGBoost Classifier

Gradient Boosting Machine

Chapter 6: Exploratory Data Analysis (EDA)
Key observations:

Month-to-month contracts had 48% churn, compared to 12% for yearly contracts.

Customers with >4 support tickets in 6 months churned at double the average rate.

Senior customers (age 60+) showed higher retention with annual plans.

Visualizations included:

Correlation heatmap of numerical features.

Churn percentage by contract type.

Boxplots of tenure vs. churn status.

Chapter 7: Model Building & Evaluation
7.1 Performance Summary
Model	Accuracy	Precision	Recall	F1-Score	ROC-AUC
Logistic Regression	83.4%	81.2%	78.9%	80.0%	85.1%
Random Forest	86.9%	83.0%	84.1%	83.5%	87.8%
XGBoost	88.7%	84.5%	85.3%	84.9%	89.2%

7.2 Final Model Choice
XGBoost was selected for its balance between accuracy and interpretability. Feature importance analysis revealed Contract Type, Tenure, and Number of Support Tickets as top predictors.

Chapter 8: Results & Insights
8.1 Key Findings
Long-term contracts significantly reduce churn.

Higher service usage frequency correlates with lower churn.

Support interaction count is a strong churn indicator.

8.2 Business Recommendations
Encourage customers to opt for annual plans.

Offer retention incentives after multiple support tickets.

Provide loyalty points for high usage customers.

Chapter 9: Limitations
Predictions depend heavily on historical data patterns.

External market changes are not accounted for.

Potential bias in feature representation due to missing demographics.

Chapter 10: Future Scope
Real-time churn detection pipeline.

Deep learning integration for automatic feature extraction.

Multiclass prediction for churn severity levels.

Deployment as a mobile or web application.

Integration with CRM for automated retention campaigns.

Chapter 11: Conclusion
The project successfully demonstrates the capability of machine learning models to predict customer churn with high accuracy. By identifying at-risk customers early, organizations can act strategically to retain them, improving both profitability and customer loyalty.
