# Customer Churn Prediction

## 📌 Project Overview

This project focuses on predicting whether a customer will churn (leave the service) using the Telco Customer Churn dataset. The goal is to build a machine learning model that helps identify customers at risk of leaving so that retention strategies can be applied.

---

## 📊 Dataset

The dataset contains customer information such as:

* Demographics (gender, senior citizen, dependents)
* Account details (tenure, contract type, payment method)
* Services subscribed (internet, streaming, tech support, etc.)
* Charges (monthly and total charges)

---

## ⚙️ Workflow

### 1. Data Preprocessing

* Handled missing values in `TotalCharges`
* Converted categorical variables using One-Hot Encoding
* Converted boolean features into numeric format

### 2. Train-Test Split

* Split dataset into training and testing sets (80/20)

### 3. Handling Class Imbalance

* Applied **SMOTE (Synthetic Minority Oversampling Technique)** on training data

### 4. Model Building

* Trained classification model (e.g., Logistic Regression / others)

### 5. Evaluation Metrics

* Accuracy Score
* Confusion Matrix
* Classification Report

---

## 📈 Results

* **Accuracy Score:** 0.7785

### Confusion Matrix

```
[[878 158]
 [154 219]]
```

### Classification Report

| Class | Precision | Recall | F1-score | Support |
| ----- | --------- | ------ | -------- | ------- |
| 0     | 0.85      | 0.85   | 0.85     | 1036    |
| 1     | 0.58      | 0.59   | 0.58     | 373     |

* **Macro Avg F1-score:** 0.72
* **Weighted Avg F1-score:** 0.78

---

## 🔍 Key Insights

* The model performs well on non-churn customers (class 0).
* Performance on churn customers (class 1) is moderate due to imbalance complexity.
* SMOTE improved minority class prediction.

---

## 🛠️ Tools & Technologies

* Python
* Pandas, NumPy
* Scikit-learn
* Imbalanced-learn (SMOTE)
* Matplotlib / Seaborn

---

## 🚀 Future Improvements

* Try advanced models (Random Forest, XGBoost, LightGBM)
* Hyperparameter tuning
* Feature selection
* Deploy using Streamlit

---

## 👨‍💻 Author

Your Name
