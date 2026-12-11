# Customer Churn Prediction Using Machine Learning

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/Domain-Machine%20Learning-orange.svg)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Status-In%20Progress-yellow.svg)]()

## Overview

Customer churn is a major challenge for telecommunications companies. This project focuses on predicting whether customers are likely to leave a telecommunications company using machine learning techniques.

The project explores customer information, service subscriptions, contract details, and billing patterns to identify factors associated with customer churn.

## Problem Statement

Customer churn can negatively affect a company's revenue and long-term growth. Identifying customers who are likely to leave can help businesses develop effective customer retention strategies.

This project aims to develop and compare machine learning classification models for customer churn prediction.

## Objectives

- Explore customer characteristics and churn patterns.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Develop a baseline classification model.
- Implement XGBoost and Multi-Layer Perceptron models.
- Apply hyperparameter tuning.
- Evaluate and compare model performance.

## Dataset

The project uses the Telco Customer Churn dataset.

- Original records: 7,043
- Original columns: 21
- Target variable: `Churn`
- Problem type: Binary Classification

The dataset contains customer demographics, subscribed services, contract information, and billing details.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost

## Project Workflow

1. Data loading and understanding
2. Data cleaning
3. Target variable preparation
4. Exploratory Data Analysis
5. Train-test splitting
6. Baseline model development
7. Data preprocessing
8. XGBoost model development
9. MLP model development
10. Hyperparameter tuning
11. Model evaluation and comparison

## Exploratory Data Analysis

The analysis includes:

- Customer churn distribution
- Churn rate by contract type
- Customer tenure by churn status
- Monthly charges by churn status

## Machine Learning Models

The following models are developed:

- Dummy Classifier (Baseline)
- XGBoost Classifier
- Multi-Layer Perceptron (MLP) Classifier

## Model Evaluation

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score

Stratified 5-fold cross-validation is used during model selection and hyperparameter tuning.

## Results

The current test-set results are:

| Metric | XGBoost | MLP |
|---|---:|---:|
| Accuracy | 79.60% | 79.82% |
| Precision | 63.64% | 64.80% |
| Recall | 54.28% | 52.67% |
| F1-score | 58.59% | 58.11% |

## Conclusion

This project demonstrates the application of machine learning techniques to customer churn prediction. The performance of XGBoost and MLP models is compared using multiple evaluation metrics.

## Repository Structure

```text
customer-churn-prediction/
├── notebooks/
│   └── customer_churn_prediction.ipynb
├── data/
│   └── README.md
├── images/
├── README.md
├── requirements.txt
└── .gitignore
```

## Author

**Y. Anopa**

Statistics and Operations Research Undergraduate  
University of Peradeniya, Sri Lanka

---

*Developed as part of my learning journey in Data Science and Machine Learning.*
