Customer Churn Prediction Using Logistic Regression

Machine Learning – Week 2 

GitHub Repository

ML-Skill

Folder Name

Week-2-Customer-Churn-Prediction

1. Project Objective

The main objective of this project is to build a Machine Learning model using Logistic Regression to predict whether a telecom customer will leave the company or continue using its services.

2. Dataset Details

Dataset Name: Telco Customer Churn

CSV File: WA_Fn-UseC_-Telco-Customer-Churn.csv

Dataset Source: Kaggle – Telco Customer Churn

Target Column: Churn

3. Technologies Used

Python

Jupyter Notebook

Pandas

Scikit-learn

4. Input Features

The model uses the following five input features:

Tenure

Monthly Charges

Total Charges

Contract

Internet Service

Target Variable: Churn (Yes / No)

5. Implementation Steps

Import the required Python libraries.

Load the dataset using Pandas.

Display the first five rows of the dataset.

Select the required input features and target variable.

Convert Total Charges into numeric format.

Handle missing values.

Apply One-Hot Encoding to categorical features.

Split the dataset into training and testing data (80:20).

Train the Logistic Regression model.

Predict customer churn.

Evaluate the model using accuracy.

6. Project Features

Customer data analysis.

Data preprocessing and cleaning.

Categorical data encoding.

Logistic Regression model implementation.

Customer churn prediction.

Model accuracy evaluation.

7. How to Run the Project

Download the dataset from Kaggle.

Place the CSV file in the project folder.

Install the required libraries:

pip install pandas scikit-learn notebook

Open Jupyter Notebook.

Run the following command:

jupyter notebook

Open Week2_Customer_Churn_Prediction.ipynb.

Run all cells to execute the project.

8. Expected Output

First five rows of the dataset.

Preprocessed data.

Predicted customer churn values (Yes / No).

Model accuracy.

9. Project Files

Week-2-Customer-Churn-Prediction/
│
├── Week2_Customer_Churn_Prediction.ipynb
└── README.md

Note: The dataset CSV file is optional in the GitHub repository. The Kaggle dataset link can be used to download it.

10. Conclusion

This project demonstrates the implementation of Logistic Regression for binary classification. It helps predict whether a telecom customer is likely to leave or continue using the company's services based on customer information.
