
# 📉 Sprint 17 Project — Predicting Customer Churn  
**Machine Learning Classification | Telecom Analytics**

## 📌 Project Overview  
In this project, I developed a **machine learning classification model** to predict customer churn for the telecom company *Interconnect*.  

The business objective is to **identify customers at risk of leaving**, allowing the company to take proactive actions such as offering promotions or customized plans to retain them.

---

## 🎯 Problem Statement  
- Predict whether a customer will churn (binary classification)  
- Enable targeted retention strategies  
- Reduce customer loss and improve business performance  

---

## 📂 Dataset  
The dataset contains customer-level information, including:  
- 👤 Customer demographics  
- 📦 Service subscriptions  
- 💳 Monthly and total charges  
- 📊 Contract and billing details  

---

## 🛠️ Tools and Libraries Used  
- 🐼 pandas  
- 📊 matplotlib  
- 📈 seaborn  
- 🤖 scikit-learn  
- ⚡ lightgbm  
- 🚀 xgboost  
- 🧠 catboost  

---

## 🔍 Methodology  

### 1️⃣ Data Cleaning & Preprocessing  
- Handled missing values  
- Corrected data types  
- Encoded categorical variables  
- Prepared features for modeling  

---

### 2️⃣ Exploratory Data Analysis (EDA)  
- Visualized distributions using histograms, countplots, and boxplots  
- Analyzed customer demographics and service usage  
- Identified patterns related to churn behavior  

---

### 3️⃣ Unsupervised Analysis (Clustering)  
- Applied clustering techniques  
- Explored relationships between:  
  - Monthly charges  
  - Total charges  
  - Customer demographics  
- Uncovered hidden patterns in customer segments  

---

### 4️⃣ Model Development  

The following supervised learning models were trained and evaluated:

- 📊 Logistic Regression  
- 🌲 Random Forest Classifier  
- 🚀 XGBoost Classifier  
- ⚡ LightGBM Classifier  
- 🧠 CatBoost Classifier  

---

### 5️⃣ Model Evaluation  
- Primary metric: **ROC-AUC**  
- Compared model performance to identify the best-performing algorithm  

---

### 6️⃣ Handling Class Imbalance  
- Applied **upsampling techniques** to balance the dataset  
- Retrained the best-performing model  
- Evaluated performance improvement using ROC-AUC  

---

## 📊 Key Insights  
- Customer behavior and contract type strongly influence churn  
- Monthly charges and service usage patterns are key indicators  
- Class imbalance significantly impacts model performance  
- Ensemble models (boosting methods) typically outperform baseline models  

---

## 🚀 Conclusion  
This project demonstrates how machine learning can be used to **predict customer churn and support business decision-making**.  

By identifying at-risk customers, companies like Interconnect can:  
- Improve retention strategies  
- Reduce revenue loss  
- Enhance customer satisfaction  

---

## 💡 Future Improvements  
- Hyperparameter tuning for further performance gains  
- Feature engineering (e.g., tenure-based features)  
- Deployment of the model into a real-time prediction system  
