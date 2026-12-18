Customer Churn Prediction Using Logistic Regression
Project Details
Subject: Machine Learning
Task: Week 2
Model: Logistic Regression
Repository: ML-Skill
Folder: Week-2-Customer-Churn-Prediction
Objective
Build a machine learning model that predicts whether a telecommunications customer will churn (Yes) or stay (No).

Dataset file: WA_Fn-UseC_-Telco-Customer-Churn.csv

Download the CSV and place it in the same folder as the Jupyter Notebook. The notebook’s file path should match where you saved the CSV.

Features and Target
The model uses these input features:

tenure
MonthlyCharges
TotalCharges
Contract
InternetService
The target variable is Churn.

Implementation
The notebook:

Loads the dataset with Pandas and displays the first five rows.
Selects the input features and Churn target.
Converts TotalCharges to numeric values and handles blank entries.
Fills missing values, scales numeric features, and converts categorical features using one-hot encoding.
Splits the data into 80% training and 20% testing sets.
Trains a Logistic Regression model.
Predicts churn labels (Yes or No) and displays model accuracy.
Requirements
Python
Jupyter Notebook
Pandas
Scikit-learn
Install the required packages in a notebook cell:

%pip install pandas scikit-learn
Run the Notebook
Download WA_Fn-UseC_-Telco-Customer-Churn.csv from Kaggle.
Place the CSV beside Week2_Customer_Churn_Prediction.ipynb.
Open the notebook in Jupyter Notebook.
Run all cells from top to bottom.
Project Files
Week2_Customer_Churn_Prediction.ipynb — notebook containing the code and outputs
README.md — project description and instructions
WA_Fn-UseC_-Telco-Customer-Churn.csv — dataset (optional; download from Kaggle)
Evaluation
Model performance is reported using accuracy on the test dataset.
