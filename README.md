# Customer Churn Prediction using Machine Learning

## Project Overview

Customer churn is one of the most significant challenges faced by subscription-based businesses. Retaining existing customers is generally more cost-effective than acquiring new ones. This project develops an end-to-end machine learning pipeline to predict whether a customer is likely to churn using the IBM Telco Customer Churn dataset.

The project covers the complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model building, hyperparameter tuning, model evaluation, and business recommendations.

---

## Objectives

- Predict customer churn using machine learning.
- Identify the key factors influencing churn.
- Compare multiple classification models.
- Improve model performance through hyperparameter tuning.
- Provide actionable business recommendations.

---

## Dataset

- **Dataset:** IBM Telco Customer Churn Dataset
- **Records:** 7,043 customers
- **Target Variable:** Churn (Yes/No)

The dataset contains customer demographic information, subscribed services, account details, and billing information.

---

## Project Workflow

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Preprocessing
- Train-Test Split
- Feature Scaling
- Machine Learning Model Development
- Model Evaluation
- Hyperparameter Tuning
- Feature Importance Analysis
- Business Recommendations

---

## Exploratory Data Analysis

Key findings from EDA include:

- Approximately **26.6%** of customers churned.
- Customers on **month-to-month contracts** exhibited the highest churn rates.
- Customers using **Fiber Optic Internet** were more likely to churn.
- Customers paying via **Electronic Check** showed higher churn.
- Longer customer tenure was associated with lower churn.

---

## Machine Learning Models

The following classification algorithms were implemented:

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbours (KNN)
- Support Vector Machine (SVM)

Hyperparameter tuning was performed using **GridSearchCV** for Logistic Regression and Random Forest.

---

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | AUC |
|------|---------:|----------:|--------:|---------:|----:|
| Logistic Regression | 0.804 | 0.648 | 0.575 | 0.609 | **0.836** |
| Tuned Logistic Regression | 0.800 | 0.633 | **0.591** | **0.611** | 0.832 |
| Random Forest | 0.796 | 0.644 | 0.521 | 0.576 | 0.818 |
| Tuned Random Forest | 0.792 | 0.633 | 0.516 | 0.568 | 0.833 |

The tuned Logistic Regression model was selected as the final model because it achieved the highest F1-score while improving recall, making it more suitable for identifying customers likely to churn.

---

## Feature Importance

The final model identified the following key drivers of churn.

### Factors Increasing Churn

- Month-to-month contracts
- Fiber Optic Internet
- Electronic Check payment
- Paperless Billing
- No Online Security
- No Technical Support
- Higher Monthly Charges

### Factors Reducing Churn

- Longer customer tenure
- Two-year contracts
- One-year contracts
- DSL Internet Service
- Online Security
- Technical Support
- Automatic Bank Transfer

---

## Business Recommendations

- Encourage customers to switch to long-term contracts.
- Focus retention campaigns on new customers.
- Promote Online Security and Technical Support.
- Encourage automatic payment methods.
- Monitor customers with high monthly charges.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Repository Structure

```text
Customer-Churn-Prediction/
│
├── Customer_Churn_Prediction.ipynb
├── README.md
├── Customer_Churn_Project_Report.docx
├── Telco-Customer-Churn.csv
└── images/
```

---

## Conclusion

An end-to-end customer churn prediction pipeline was successfully developed. Multiple machine learning models were compared, and Logistic Regression demonstrated the strongest overall performance. The project also translated model outputs into practical business recommendations that can help improve customer retention.

---

## Author

**Anay Mondal**

MSc Business Analytics  
The University of Edinburgh
