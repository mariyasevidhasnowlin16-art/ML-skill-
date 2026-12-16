Week 1 - Sales Prediction Using Simple Linear Regression
1. Project Overview
This project is based on Machine Learning. It uses the Superstore retail dataset to predict sales using a Linear Regression algorithm.

The model takes Quantity and Discount as input features and predicts the Sales value.

2. Objective
To understand the basic concept of Linear Regression.
To load and explore a real-world dataset.
To identify input features and target variables.
To train and test a Machine Learning model.
To predict sales and evaluate model performance.
3. Dataset Description
Dataset Name: Superstore Dataset - Final

Dataset File: Sample - Superstore.csv

Dataset Source: Kaggle

The dataset contains retail transaction information such as:

Order Details
Customer Information
Product Categories
Quantity
Discount
Sales
Profit
4. Technologies Used
Python – Programming Language
Pandas – Data Loading and Data Analysis
NumPy – Numerical Operations
Matplotlib – Data Visualization
Scikit-learn – Machine Learning Model
Google Colab / Jupyter Notebook – Development Platform
5. Input Features and Target Variable
Input Features (X)
Quantity
Discount
Target Variable (y)
Sales
The model uses Quantity and Discount to predict the Sales value.

6. Implementation
Step 1: Import Libraries
Import the required Python libraries for data analysis, visualization and Machine Learning.

Step 2: Load Dataset
Load the Superstore CSV file using Pandas.

Step 3: Explore Dataset
Display the first five records, dataset shape, column names and data types.

Step 4: Select Features
Choose Quantity and Discount as input features and Sales as the target variable.

Step 5: Split Dataset
Divide the dataset into:

80% Training Data
20% Testing Data
Step 6: Create Model
Create a Linear Regression model using Scikit-learn.

Step 7: Train Model
Train the model using the fit() method.

Step 8: Make Predictions
Predict sales values using the predict() method.

Step 9: Evaluate Model
Evaluate the model using Mean Absolute Error and R2 Score.

Step 10: Visualization
Compare actual sales and predicted sales using a scatter plot.

7. Evaluation Metrics
Mean Absolute Error (MAE)
MAE measures the average absolute difference between actual sales and predicted sales. A lower MAE indicates smaller prediction errors.

R2 Score
R2 Score measures how well the model explains the variation in sales. A score closer to 1 generally indicates a better fit.

8. Expected Output
First five rows of the dataset.
Dataset shape.
Column names and data types.
Selected input features (X).
Selected target variable (y).
Training and testing dataset shapes.
Predicted sales values.
Mean Absolute Error (MAE).
R2 Score.
Actual vs Predicted Sales visualization.
Prediction for new input values.
9. Learning Outcomes
Learned how to load datasets using Pandas.
Understood input features and target variables.
Learned training and testing data splitting.
Implemented Linear Regression using Scikit-learn.
Predicted sales values.
Evaluated model performance using MAE and R2 Score.
Understood basic data visualization.
10. Conclusion
This project successfully demonstrates the implementation of a Linear Regression model for sales prediction. It provides practical knowledge of data preprocessing, model training, prediction and evaluation using Python.

11. Project Files
Week1_Sales_Prediction.ipynb – Python notebook containing code and outputs.
README.md – Project documentation.
Sample - Superstore.csv – Dataset (optional; dataset link provided above).
