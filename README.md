# RetainIQ: Customer Churn Prediction

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange.svg)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)](#)

End-to-end machine learning project that predicts telecom customer churn and supports proactive customer retention decisions.

Professional project codename: RetainIQ.

## Contents

- [Why This Project Matters](#why-this-project-matters)
- [Business Objective](#business-objective)
- [Portfolio Highlights](#portfolio-highlights)
- [Tech Stack](#tech-stack)
- [Project Workflow](#project-workflow)
- [Results](#results)
- [Repository Structure](#repository-structure)
- [Skills Demonstrated](#skills-demonstrated)
- [Next Improvements](#next-improvements)

## Why This Project Matters

Customer acquisition is expensive, and losing existing users directly affects revenue. This project demonstrates how supervised learning can identify at-risk customers from service usage, tenure, and billing behavior.

## Business Objective

Build a reliable binary classification model that predicts whether a customer is likely to churn, enabling targeted retention campaigns.

## Portfolio Highlights

- Complete ML workflow from data understanding to model tuning
- Class imbalance handling with SMOTE
- Model comparison across multiple algorithms
- Hyperparameter tuning using GridSearchCV
- Clear, reproducible notebook-driven implementation

## Tech Stack

- Python
- pandas, NumPy
- matplotlib, seaborn
- scikit-learn
- imbalanced-learn

## Project Workflow

1. Data loading and quality checks
2. Exploratory data analysis
3. Categorical feature encoding
4. Train/test split
5. Class balancing with SMOTE (training set)
6. Baseline model training and comparison
7. Hyperparameter tuning with GridSearchCV
8. Final performance evaluation

## Results

| Metric | Value |
| --- | --- |
| Best tuned model | RandomForestClassifier |
| Best hyperparameters | criterion=entropy, max_depth=6, min_samples_leaf=1, min_samples_split=5 |
| Best cross-validation score | 0.7940 |
| Decision Tree accuracy | 0.7853 |
| Logistic Regression precision | 0.6835 |
| Logistic Regression recall | 0.5637 |

## Repository Structure

```text
Customer_Churn-ML/
|-- Customer_churn.ipynb
|-- Stats.ipynb
|-- customer_churn.csv
|-- requirements.txt
|-- README.md
```


## Skills Demonstrated

- Data preprocessing for tabular ML
- Feature encoding for categorical variables
- Imbalance mitigation strategy
- Model selection and hyperparameter optimization
- Performance interpretation using classification metrics

## Next Improvements

- Add model serialization and inference script
- Add threshold tuning based on business cost of false positives/negatives
- Deploy an interactive app (Streamlit) for live churn prediction
