# 📞 Will They Stay or Will They Go?
### Customer Churn Analysis & Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Status](https://img.shields.io/badge/Analysis-Complete-success)

> Every customer tells a story. Can data help us spot the ones who might leave?

## 🔍 The challenge
This project explores telecom customer churn and compares three classification models to identify customers at risk of leaving.

## 📊 The dataset at a glance
| Customers | Retained | Churned | Churn rate |
|---:|---:|---:|---:|
| 7,043 | 5,174 | 1,869 | 26.54% |

Source: [IBM Telco Customer Churn dataset](https://github.com/IBM/telco-customer-churn-on-icp4d).

## 🧭 The journey
Data loading → Cleaning → Exploratory analysis → Preprocessing → Model training → Evaluation → Business insights

The notebook uses a stratified 80/20 train/test split, preprocessing pipelines, and five-fold cross-validation with GridSearchCV to select models using churn-class F1.

## 🏆 The model leaderboard
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 74.24% | 50.95% | **78.61%** | 61.83% | 84.09% |
| Decision Tree | 74.59% | 51.40% | 78.34% | 62.08% | 81.44% |
| Random Forest | **76.37%** | **53.79%** | 77.81% | **63.61%** | **84.35%** |

Random Forest was selected using training cross-validation (F1 = 0.6344). Logistic Regression achieved the highest test recall.

## 💡 What the data revealed
**Churn by contract type**

```text
Month-to-month  █████████████████████  42.71%
One year        ██████                 11.27%
Two year        █                       2.83%
```

- Electronic check users: 45.29% observed churn.
- Fiber-optic subscribers: 41.89% observed churn.
- Churned customers had an average tenure of 17.98 months, compared with 37.57 months for retained customers.
- Top predictors: contract type, internet service, tenure, total charges and online security.

## 🎯 From predictions to action
Consider targeted onboarding support, appropriate contract options and low-cost retention outreach. These are potential strategies, not proven causal effects. External validation, threshold selection and cost analysis remain future work.

## 🚀 Explore the project
Open [Customer_Churn_Final_Project.ipynb](Customer_Churn_Final_Project.ipynb) in GitHub or upload it to [Google Colab](https://colab.research.google.com/) and select **Runtime → Run all**. The notebook loads the dataset directly from IBM's public repository and includes saved outputs and figures.

## 👩‍💻 About the project
**Dipika Bohara** · Wichita State University  
CS 746: Perspectives on Data Science · Fall 2026

*Turning customer data into meaningful business insights.*
