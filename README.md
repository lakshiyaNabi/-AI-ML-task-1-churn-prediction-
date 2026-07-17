**# -AI-ML-task-1-churn-prediction-**

# 📊 Customer Churn Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting customer churn using machine learning techniques. Customer churn refers to when a customer stops using a company’s service. By analyzing customer data, we can identify patterns and predict which customers are likely to leave.

---

## 🎯 Objective

The main objective of this project is to:

* Analyze customer data from a telecom company
* Build a machine learning model to predict churn
* Help businesses improve customer retention strategies

---

## 📂 Dataset

We used the **Telco Customer Churn Dataset**, which contains customer details such as:

* Personal information (gender, senior citizen, dependents)
* Service usage (internet, phone, streaming)
* Billing details (monthly charges, total charges, payment method)
* Target variable: **Churn (Yes/No)**

---

## ⚙️ Technologies Used

* Python
* Pandas (Data Processing)
* NumPy (Numerical Operations)
* Scikit-learn (Machine Learning)
* Google Colab (Development Environment)

---

## 🔄 Project Workflow

### 1. Data Collection

* Dataset downloaded from Kaggle

### 2. Data Preprocessing

* Removed unnecessary columns (customerID)
* Converted categorical values to numerical
* Handled missing values
* Cleaned target column (Churn)

### 3. Feature Engineering

* Converted categorical features using **One-Hot Encoding**

### 4. Model Building

* Used **Logistic Regression** for prediction

### 5. Model Evaluation

* Accuracy Score
* Confusion Matrix
* Classification Report

---

## 🧠 Machine Learning Model

We used:

* **Logistic Regression**

Why?

* Simple and effective for binary classification
* Works well for churn prediction problems

---

## 📈 Results

* Achieved an accuracy of approximately **75% – 85%**
* Model successfully predicts customer churn

---

## 📊 Output

* Predicts:

  * **1 → Customer will churn**
  * **0 → Customer will stay**

---

## 🚀 Future Improvements

* Use advanced models like Random Forest or XGBoost
* Build a web application using Flask
* Add data visualization dashboards
* Improve accuracy with feature selection

---

## 🎤 Viva Explanation (Short)

This project predicts whether a telecom customer will leave the service using machine learning. We used Logistic Regression and achieved good accuracy after cleaning and processing the dataset.

---

## 📎 How to Run

1. Open Google Colab
2. Upload the dataset file
3. Run the Python code step by step
4. View predictions and accuracy

---

## 👩‍💻 Author

Lakshiya S S

---

## ⭐ Conclusion

Customer churn prediction helps businesses identify at-risk customers and take preventive actions. This project demonstrates how machine learning can be applied to solve real-world business problems.
