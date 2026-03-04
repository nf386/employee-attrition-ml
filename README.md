# employee-attrition-ml

Binary classification of employee attrition using Logistic Regression and Random Forest — MSc Machine Learning assignment, University of Exeter.

## Research Question
To what extent can machine learning models predict employee attrition based on workplace and demographic characteristics, and which factors most strongly influence turnover risk?

## Models
- Logistic Regression (baseline, with StandardScaler and class_weight='balanced')
- Random Forest (final model, tuned via GridSearchCV with 5-fold cross-validation, class_weight='balanced')

## Dataset
IBM HR Analytics Employee Attrition dataset (1,470 records, 35 variables), available from Kaggle:
https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

Download the CSV and place it in the same directory as the notebook before running.

## Key Findings
- Random Forest outperformed Logistic Regression on accuracy (0.83 vs 0.75), precision (0.48 vs 0.35) and F1 score (0.49 vs 0.44)
- Monthly income, total working years and overtime were the strongest predictors of attrition
- SHAP analysis confirmed that low income and working overtime push predictions strongly towards attrition

## Requirements
All code runs in Google Colab. No local installation required. The following libraries are used:
- pandas, numpy, matplotlib, seaborn
- scikit-learn
- shap

## How to Reproduce
1. Download the dataset from the Kaggle link above
2. Open `employee_attrition_ml.ipynb` in Google Colab
3. Upload the CSV file to the Colab file panel
4. Run all cells in order from top to bottom

## Environment
- Python 3
- Google Colab
- All dependencies installed via pip within the notebook
