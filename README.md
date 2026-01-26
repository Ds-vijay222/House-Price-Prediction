# House Price Prediction – Machine Learning Project
 # Project Overview

This project focuses on predicting house prices using various machine learning regression models.
The goal was not only to achieve good accuracy but also to compare multiple models systematically and select the most reliable one based on evaluation metrics.

The project follows a complete data science workflow, starting from data preprocessing and feature engineering to model comparison and final model selection.

 Problem Statement

Predict the SalePrice of houses based on multiple numerical and categorical features such as:

Overall quality

Living area

Neighborhood

Year built

Garage, basement, and other structural attributes

This is a regression problem, and performance is evaluated using standard regression metrics.

# Dataset

Source: Kaggle – House Prices: Advanced Regression Techniques

Data includes:

train.csv – contains features + target (SalePrice)

test.csv – contains features only (used for final prediction)

Tools & Technologies Used:

# Language: Python

# Libraries:

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

# Environment: Jupyter Notebook

# Version Control: Git & GitHub

 # Project Workflow:

# Data Preprocessing:

Handled missing values based on feature meaning

Converted categorical variables using:

Label Encoding

One-Hot Encoding (where required)

Removed irrelevant or highly sparse features

Ensured train and test data had consistent feature sets

Exploratory Data Analysis (EDA):

Analyzed relationship between important features and SalePrice

Checked skewness in target variable

Identified strong predictors such as:

Overall Quality

Living Area

Neighborhood-related features

EDA helped guide feature selection and transformations.

Feature Engineering

Grouped rare categorical values to reduce noise

Created meaningful transformations where necessary

Ensured no data leakage between train and validation sets

Models Implemented

Multiple regression models were trained and evaluated using the same train–validation split to ensure a fair comparison.

# Models used:

Linear Regression

Ridge Regression

Lasso Regression

Random Forest Regressor

Voting Regressor (Ensemble Model)

#  Model Evaluation Strategy

All models were evaluated using the following metrics:

MAE (Mean Absolute Error)

RMSE (Root Mean Squared Error)  (Primary Metric)

R² Score

Lower RMSE indicates better performance.

Model Comparison Results
Model	MAE	RMSE	R² Score
Linear Regression	Moderate	Moderate	Good
Ridge Regression	Lower	Lower	Better
Lasso Regression	Similar	Similar	Comparable
Random Forest	Higher	Higher	Lower
Voting Regressor	Lowest	Lowest	Best

#  Insight:
Although Random Forest is a powerful model, it did not perform well on this dataset compared to linear models.
The Voting Regressor, which combines multiple models, achieved the best overall performance.

 # Final Model Selection

 Voting Regressor was selected as the final model because:

It achieved the lowest RMSE

It balanced bias and variance effectively

It leveraged strengths of individual models like Linear and Ridge Regression
Key Learnings

More complex models are not always better

Proper preprocessing and feature handling can make linear models outperform tree-based models

Model comparison using consistent metrics is crucial for selecting the right model

Ensemble methods can improve stability and performance

Future Improvements

Hyperparameter tuning using GridSearchCV

Cross-validation instead of a single validation split

Feature importance visualization

Deployment using Streamlit or Flask

 Author

Vijay
Aspiring Data Scientist | Machine Learning Enthusiast
