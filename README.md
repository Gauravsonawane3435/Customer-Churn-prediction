# Telecom Customer Churn Prediction

## Overview
This project aims to predict customer churn for a telecom company using machine learning techniques. The goal is to identify customers who are likely to leave the service, enabling the company to take proactive retention measures.

## Dataset
The dataset (`data.csv`) contains customer information such as demographics, account details, and service usage. The target variable is `Churn`, indicating whether the customer left the company.

**Features include:**
- Customer demographics (gender, SeniorCitizen, Partner, Dependents)
- Account information (tenure, Contract, PaymentMethod, PaperlessBilling)
- Service usage (PhoneService, InternetService, OnlineSecurity, TechSupport, StreamingTV, etc.)
- Charges (MonthlyCharges, TotalCharges)

## Project Workflow
1. **Data Preprocessing:**
	- Handling missing values
	- Encoding categorical variables
	- Feature scaling
2. **Exploratory Data Analysis (EDA):**
	- Visualizing churn distribution
	- Analyzing feature relationships
3. **Model Building:**
	- Logistic Regression
	- Support Vector Machine (SVM)
	- K-Nearest Neighbors (KNN)
	- Decision Tree, Random Forest
	- AdaBoost, Gradient Boosting, Voting Classifier
4. **Model Evaluation:**
	- Accuracy, Precision, Recall, F1 Score, ROC-AUC
	- Cross-validation
5. **Hyperparameter Tuning:**
	- GridSearchCV, RandomizedSearchCV
6. **Feature Importance Analysis**

## Requirements
Install the following Python packages:
- pandas, numpy
- matplotlib, seaborn, plotly, missingno
- scikit-learn
- xgboost, catboost
- statsmodels

You can install them using:
```bash
pip install pandas numpy matplotlib seaborn plotly missingno scikit-learn xgboost catboost statsmodels
```

## Usage
1. Place the dataset (`data.csv`) in the project directory.
2. Run the Jupyter notebook:
	- `Scripts/Customer churn prediction.ipynb`
3. Follow the notebook for step-by-step analysis, model training, and evaluation.

## Results
- Multiple models are compared using cross-validation and ROC-AUC.
- Feature importance is analyzed to understand key drivers of churn.

## References
- [Predict Customer Churn in Python (Towards Data Science)](https://towardsdatascience.com/predict-customer-churn-in-python-e8cd6d3aaa7)

---
*Feel free to contribute or suggest improvements!*
