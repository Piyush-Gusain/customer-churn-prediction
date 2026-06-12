# Customer Churn Prediction

Machine learning project to predict customer churn for a telecom company using the Telco Customer Churn dataset (7,043 records, 19 features).

## Overview
- Data preprocessing and cleaning (handling missing values, encoding categorical features)
- Addressed class imbalance (73:27) using SMOTE
- Trained and compared three models: Logistic Regression, Random Forest, and XGBoost
- Evaluated using F1-score, ROC-AUC, precision, and recall

## Results

| Model | F1 Score (Churn) | ROC-AUC | Accuracy |
|---|---|---|---|
| Logistic Regression | 0.62 | 0.839 | 74% |
| Random Forest | 0.58 | 0.823 | 77% |
| XGBoost | 0.59 | 0.817 | 78% |

## Tech Stack
Python, Pandas, NumPy, Scikit-learn, Imbalanced-learn, XGBoost, Matplotlib, Seaborn

## How to Run
1. Clone this repository
2. Install dependencies: `pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn xgboost`
3. Open `churn_prediction.ipynb` in Jupyter Notebook
4. Run all cells