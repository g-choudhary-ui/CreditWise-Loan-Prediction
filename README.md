# CreditWise - Loan Approval Prediction

## Overview

CreditWise is a machine learning project that predicts whether a loan application will be approved based on applicant financial and demographic information.

## Features

* Data Cleaning & Missing Value Handling
* Exploratory Data Analysis (EDA)
* Feature Encoding
* Feature Scaling
* Correlation Analysis
* Loan Approval Prediction

## Models Used

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Gaussian Naive Bayes

## Results

| Model                | Accuracy |
| -------------------- | -------- |
| Logistic Regression  | 87.5%      |
| KNN                  | 75.5%      |
| Gaussian Naive Bayes | 86.5%      |

## Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

## Project Structure

```text
CreditWise-Loan-Prediction/
├── CreditWise_Loan_Approval_Prediction.ipynb
├── README.md
├── requirements.txt
└── dataset.csv
```

## Future Improvements

* Hyperparameter Tuning
* Random Forest & XGBoost
* Streamlit Deployment



## Exploratory Data Analysis

### Correlation Heatmap

![Correlation Heatmap](images/heatmap.png)

### Credit Score Distribution

![Credit Score Distribution](images/credit_score_distribution.png)

## Feature Analysis using Boxplots

![Feature Analysis](images/loan_approval_vs_financial_features.png)
