# employee-attrition-ml
Binary classification of employee attrition using Logistic Regression and Random Forest — MSc Machine Learning assignment, University of Exeter.
## Research Question
To what extent can machine learning models predict employee attrition based on workplace and demographic characteristics, and which factors most strongly influence turnover risk?

## Models
- Logistic Regression (baseline)
- Random Forest (final model, tuned via GridSearchCV)

## Dataset
IBM HR Analytics Employee Attrition dataset, available from Kaggle:
https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

Download the CSV and place it in the same directory as the notebook before running.

## Requirements
All code runs in Google Colab. No local installation required.

## How to Reproduce
1. Open the notebook in Google Colab
2. Upload the CSV file when prompted
3. Run all cells in order

## Key Findings
- Random Forest outperformed Logistic Regression on accuracy, precision and F1
- Monthly income, total working years and overtime were the strongest predictors of attrition
