Customer Churn Prediction Using Logistic Regression
Machine Learning – Week 2 Task
GitHub Repository: ML-Skill
Folder Name: Week-2-Customer-Churn-Prediction

1. Project Objective
The objective of this project is to implement Logistic Regression using Python to predict whether a telecom customer will leave the company (Churn = Yes) or continue using its services (Churn = No).

2. Dataset Details
Dataset: Telco Customer Churn
CSV File: WA_Fn-UseC_-Telco-Customer-Churn.csv
Dataset Source: Kaggle – Telco Customer Churn
Download the CSV file from Kaggle. The dataset file is optional in the GitHub submission, so it does not have to be uploaded if the dataset link is provided.

3. Technologies Used
Python
Jupyter Notebook
Pandas
Scikit-learn
4. Input Features and Target
The model uses these five input features:

tenure
MonthlyCharges
TotalCharges
Contract
InternetService
Target variable: Churn

5. Implementation Steps
Load the Telco Customer Churn dataset using Pandas.
Display the first five records.
Select the five input features and the target column.
Convert TotalCharges into numeric data and handle missing values.
Convert categorical features into numerical values using One-Hot Encoding.
Split the dataset into 80% training data and 20% testing data.
Train a Logistic Regression model.
Predict whether customers will churn or stay.
Calculate and display model accuracy.
6. How to Run the Project
Download WA_Fn-UseC_-Telco-Customer-Churn.csv from the Kaggle dataset link above.

Place the CSV file in the same folder as the Jupyter Notebook.

Install the required libraries if they are not already installed:

pip install pandas scikit-learn notebook
Open Jupyter Notebook:

jupyter notebook
Open Week2_Customer_Churn_Prediction.ipynb.

Run all cells from top to bottom.

7. Expected Output
First five rows of the dataset.
Preprocessed dataset.
Predicted customer churn values (Yes or No).
Model accuracy.
8. Project Files
Week-2-Customer-Churn-Prediction/
│
├── Week2_Customer_Churn_Prediction.ipynb
└── README.md
The dataset CSV can also be added to this folder, but it is optional.

9. Conclusion
This project demonstrates how Logistic Regression can be used for a binary classification problem. The model uses customer information to predict whether a customer is likely to leave or stay with the telecom company.
