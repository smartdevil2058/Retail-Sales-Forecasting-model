# Retail-Sales-Forecasting-model
Project Overview

This project focuses on predicting daily retail store sales using historical store data. Accurate sales forecasting helps businesses optimize inventory management, staffing, and promotional strategies.

The project applies data preprocessing, feature engineering, and machine learning models to forecast sales based on temporal and store-related features.

Objective

The goal of this project is to build a machine learning model that can:

Predict future retail sales

Extract meaningful patterns from historical data

Compare multiple regression models to determine the best-performing algorithm

Dataset

The dataset contains historical retail store information including:

Store ID

Date

Day of Week

Promotions

State Holidays

School Holidays

Competition Distance

Store Type

Assortment Type

Sales (Target Variable)

The dataset was processed to create additional time-series features.

Feature Engineering

Several new features were created to improve model performance:

Lag Features

Previous day sales (lag_1)

Rolling Statistics

7-day rolling average (rolling_7)

Date Features

Month

Week of year

Day of week

Competition Features

Competition age in months

These features help the model capture temporal patterns and store competition effects.

Data Preprocessing

The following preprocessing steps were applied:

Handling missing values

Converting date columns to datetime

Creating derived time features

Encoding categorical variables using OneHotEncoder

Scaling numerical features using StandardScaler

Building preprocessing pipelines using ColumnTransformer

Machine Learning Models

Several regression models were trained and compared:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

The models were evaluated to determine which algorithm best captured the patterns in the dataset.

Model Evaluation

Model performance was evaluated using:

R² Score

Root Mean Squared Error (RMSE)

Final model performance:
Technologies Used

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Jupyter Notebook
Key Learnings

Through this project I learned:

Time-series feature engineering techniques

Building machine learning pipelines

Handling categorical and numerical preprocessing

Comparing multiple regression algorithms

Evaluating forecasting models using R² and RMSE

Future Improvements

Possible improvements include:

Implementing XGBoost or LightGBM

Adding hyperparameter tuning

Building a dashboard for sales visualization

Author

Yug Patel

R² Score: 0.92

This indicates that the model explains 92% of the variance in retail sales, showing strong predictive capability.
