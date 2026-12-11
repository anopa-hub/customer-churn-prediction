# Customer Churn Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Domain-Machine_Learning-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Overview

Customer churn is an important challenge for businesses, particularly in the telecommunications industry. Predicting which customers are likely to leave a service can help companies take appropriate actions to improve customer retention.

This project focuses on predicting customer churn using machine learning classification techniques. It explores customer data, identifies patterns associated with churn, and compares the performance of XGBoost and Multi-Layer Perceptron (MLP) models.

## Problem Statement

Customer churn can negatively affect business revenue and long-term customer relationships. Therefore, identifying customers who are likely to discontinue a service is important.

This project uses historical customer information to develop machine learning models that predict whether a customer will leave or continue using a telecommunications service.

## Project Objectives

- Explore customer data and identify patterns related to churn.
- Perform data cleaning and preprocessing.
- Apply machine learning classification algorithms.
- Tune model hyperparameters to improve performance.
- Compare model performance using appropriate evaluation metrics.
- Identify the better-performing model based on cross-validation results.

## Dataset

This project uses the **Telco Customer Churn Dataset**.

**Dataset details:**

- Original records: 7,043
- Original features: 21 columns
- Target variable: `Churn`
- Problem type: Binary classification
- Records retained after data cleaning: 7,032

The target variable indicates whether a customer has left the service (`Yes`) or stayed (`No`).

**Data preprocessing included:**

- Converting `TotalCharges` into a numeric format.
- Handling missing values by removing 11 records with missing `TotalCharges`.
- Removing the unnecessary `customerID` column.
- Encoding the target variable into binary values.

*Note: The dataset is not included in this repository. Please obtain it from its original source and place it in the appropriate data directory.*

## Technologies and Libraries

The following tools and libraries were used:

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Jupyter Notebook
- Google Colab

## Project Workflow

The project follows these main steps:

1. **Data Loading** – Import the dataset and inspect its structure.
2. **Data Cleaning** – Handle missing values, convert data types, and remove unnecessary columns.
3. **Exploratory Data Analysis (EDA)** – Explore customer characteristics and churn patterns using visualizations.
4. **Feature and Target Separation** – Separate input features and the target variable.
5. **Data Preprocessing** – Apply missing-value imputation, feature scaling, and one-hot encoding.
6. **Train-Test Split** – Divide the dataset into training and testing sets using stratified sampling.
7. **Baseline Model** – Establish a baseline using a Dummy Classifier.
8. **Model Development** – Build XGBoost and MLP classification models.
9. **Hyperparameter Tuning** – Tune XGBoost hyperparameters using RandomizedSearchCV.
10. **Model Evaluation** – Compare model performance using classification metrics and cross-validation.

## Exploratory Data Analysis (EDA)
![EDA Overview](images/eda_overview.png)
Exploratory Data Analysis was performed to understand customer characteristics and identify patterns associated with churn.

The following visualizations were created:

- Customer churn distribution.
- Churn rate by contract type.
- Customer tenure by churn status.
- Monthly charges by churn status.

### Key Observations

- Most customers stayed with the company, while a smaller proportion discontinued the service.
- Customers with month-to-month contracts showed a higher churn rate than customers with longer-term contracts.
- Customers who churned generally had shorter tenures.
- Customers who churned tended to have higher monthly charges.

## Machine Learning Models

Three classification approaches were considered.

### 1. Dummy Classifier

A baseline model was developed to establish a reference performance before applying more advanced machine learning algorithms.

### 2. XGBoost

XGBoost is an ensemble learning algorithm based on gradient boosting. It was used to identify patterns in customer data and predict churn.

Hyperparameter tuning was performed using RandomizedSearchCV with stratified 5-fold cross-validation.

### 3. Multi-Layer Perceptron (MLP)

MLP is an artificial neural network-based classification algorithm. It was applied to identify relationships and patterns within the customer dataset.

## Model Evaluation

The models were evaluated using the following performance metrics:

- **Accuracy:** Measures the proportion of correctly classified customers.
- **Precision:** Measures how many customers predicted as churners actually churned.
- **Recall:** Measures how many actual churners were correctly identified.
- **F1-score:** Represents the balance between precision and recall.
- **Cross-validation F1-score:** Measures model performance across multiple validation folds.

### Model Performance Comparison

| Evaluation Metric | XGBoost | MLP |
|---|---:|---:|
| Accuracy | 79.60% | 79.82% |
| Precision | 63.64% | 64.80% |
| Recall | 54.28% | 52.67% |
| F1-score | 58.59% | 58.11% |
| Cross-validation F1-score | 0.588 | 0.591 |

*Note: These results are based on the current notebook results and should be updated if the final model evaluation produces different values.*

## Conclusion

This project demonstrates how machine learning techniques can be applied to predict customer churn in the telecommunications industry.

Both XGBoost and MLP achieved similar performance on the test dataset. XGBoost obtained a slightly higher test F1-score, while MLP achieved a slightly higher cross-validation F1-score.

The project provided practical experience in data cleaning, exploratory data analysis, feature preprocessing, machine learning model development, hyperparameter tuning, and model evaluation.

## Repository Structure

```text
customer-churn-prediction/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── customer_churn_prediction.ipynb
│
├── data/
│   └── README.md
│
└── images/
    └── eda_overview.png
```

## Installation

Clone the repository:

```bash
git clone https://github.com/anopa-hub/customer-churn-prediction.git
```

Move into the project directory:

```bash
cd customer-churn-prediction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Download the Telco Customer Churn dataset from its original source.
4. Place the dataset in the appropriate directory.
5. Open the Jupyter Notebook or Google Colab.
6. Update the dataset file path if necessary.
7. Run the notebook cells sequentially.

## Author

**Y. Anopa**

Undergraduate in Statistics and Operations Research  
Faculty of Science  
University of Peradeniya, Sri Lanka

---

*Developed as part of my learning journey in Data Science and Machine Learning.*


