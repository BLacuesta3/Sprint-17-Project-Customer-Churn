Project Title: Sprint 17 Project/ Predicting Customer Churn

Task Presented In This Project: The telecom operator Interconnect would like to be able to forecast their churn of clients. If it's discovered that a user is planning to leave, they will be offered promotional codes and special plan options. 

Project Description:

This project focuses on solving a binary classification task using supervised machine learning to predict whether customers of the telecom operator Interconnect will churn (leave their current plans). The project includes a full data preprocessing pipeline, exploratory data analysis, and model development.

The workflow consists of the following components:

Data Cleaning & Preprocessing: Handling missing values, correcting data types, encoding categorical features, and preparing the dataset for modeling.

Exploratory Data Analysis (EDA): Visualizing customer demographics and service usage through histograms, countplots, and boxplots to better understand customer behavior and distributions.

Unsupervised EDA (Clustering): Applying clustering techniques to analyze relationships between customer charges (monthly and total) and customer demographics, helping uncover underlying patterns within the data.

For the predictive task, several supervised learning models are trained and evaluated, including:

Logistic Regression

Random Forest Classifier

XGBoost Classifier

LightGBM Classifier

CatBoost Classifier

Model performance is assessed using the ROC-AUC metric to determine the best-performing model. After selecting the top model, the training data is upsampled to address class imbalance, and the model is retrained to evaluate whether upsampling improves its ROC-AUC score. 

Libaries Used In This Project:

* pandas

* matplotlib

* seaborn

* scikit-learn
  
* lightgbm

* xgboost

* catboost
  
