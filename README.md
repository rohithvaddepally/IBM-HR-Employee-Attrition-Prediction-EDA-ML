IBM Employee Attrition Prediction – EDA and Machine Learning

This project focuses on analyzing and predicting employee attrition using the IBM HR Analytics Employee Attrition and Performance dataset. The objective is to understand the key factors that influence employee turnover and to build machine learning models that can accurately predict whether an employee is likely to leave the organization. The dataset contains 1470 employee records with 35 features covering demographic, job-related, and performance-related attributes 


Exploratory Data Analysis was performed to study relationships between variables such as business travel, overtime, income, job level, and years at the company. Feature engineering included removing non-informative columns, encoding categorical variables, scaling numerical features, and handling class imbalance using SMOTE to improve model performance.

Multiple machine learning models were trained and evaluated, including Logistic Regression, Decision Tree, Support Vector Machine, Random Forest, AdaBoost, Gradient Boosting, and XGBoost. Model performance was assessed using accuracy, precision, recall, F1-score, and ROC-AUC metrics. Among all models, XGBoost achieved the highest accuracy of approximately 84 percent, while Gradient Boosting and AdaBoost performed well in terms of ROC-AUC.

The results demonstrate that ensemble learning methods are highly effective for predicting employee attrition. This analysis can help organizations proactively identify at-risk employees and design retention strategies to reduce turnover and improve overall workforce stability.
