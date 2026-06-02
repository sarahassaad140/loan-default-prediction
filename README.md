# Loan Default Prediction & Credit Risk Analysis

## Overview

This project develops an AI-powered credit risk assessment system capable of predicting whether a loan applicant is likely to default.

The objective is to support financial institutions in making data-driven lending decisions by identifying high-risk applicants and reducing potential financial losses.

---

## Business Problem

Loan default prediction is a critical task in banking and fintech. Incorrect lending decisions can result in significant financial losses.

This project uses machine learning techniques to classify applicants into default and non-default categories based on financial and demographic information.

---

## Dataset

Home Credit Default Risk Dataset

The dataset contains applicant information such as:

* Income
* Credit amount
* Loan annuity
* Family information
* Employment history
* Demographic attributes
* Financial indicators

Target Variable:

* TARGET = 1 → Default
* TARGET = 0 → No Default

---

## Data Preprocessing

* Missing value handling
* Median imputation for numerical features
* Mode imputation for categorical features
* One-hot encoding
* Feature scaling
* Train-test split with stratification

---

## Machine Learning Models

### Logistic Regression

* Baseline classification model

### Decision Tree

* Interpretable rule-based classifier

### Random Forest

* Ensemble learning model

### XGBoost

* Gradient boosting model used for deployment

---

## Evaluation Metrics

The models were evaluated using:

* Accuracy
* Recall
* ROC-AUC Score
* Confusion Matrix
* ROC Curve

---

## Best Model

### XGBoost

Selected for deployment because it achieved the strongest performance in separating default and non-default clients.

Advantages:

* Handles class imbalance effectively
* Strong predictive performance
* Widely used in financial risk modeling

---

## Deployment

A Streamlit dashboard was developed to provide:

### Dashboard Overview

* Dataset statistics
* Default rate analysis
* Business decision logic

### Risk Prediction

* Random client selection
* Default probability estimation
* Risk categorization
* Loan approval recommendations

### Model Comparison

* Accuracy comparison
* Recall comparison
* ROC-AUC comparison
* Confusion matrix analysis

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* XGBoost
* Matplotlib
* Joblib
* Streamlit

---

## Skills Demonstrated

* Machine Learning
* Classification Modeling
* Credit Risk Analysis
* Data Preprocessing
* Feature Engineering
* Model Evaluation
* Dashboard Development
* FinTech Analytics

---

## Project Structure

```text
proj.py
app.py
xgboost_model.pkl
scaler.pkl
model_columns.pkl
requirements.txt
```

---

## Future Improvements

* Hyperparameter optimization
* Explainable AI using SHAP
* Real-time API deployment
* Alternative boosting models
* Automated reporting system

---

## Author

Sarah Assaad

Master's Student in Data Science & Artificial Intelligence
