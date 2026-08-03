Project Overview
This project analyzes health metrics to predict the likelihood of diabetes. It compares two Logistic Regression models using Receiver Operating Characteristic (ROC) curves and Area Under the Curve (AUC) scores to evaluate performance across different feature sets.

Features
Exploratory Data Analysis (EDA): Loads and summarizes the Pima Indians Diabetes dataset (768 records, 9 clinical features).

Data Preprocessing: Standardizes features using StandardScaler and splits data into training and testing sets (70/30 split).

Model Comparison:

Model 1 (All Features): Trains a Logistic Regression model using all available health indicators.

Model 2 (Feature Subset): Trains a Logistic Regression model using a reduced feature set (Glucose, BMI, Age).

Evaluation & Visualization: Computes ROC-AUC scores and plots comparative ROC curves using matplotlib to determine the better-performing model.