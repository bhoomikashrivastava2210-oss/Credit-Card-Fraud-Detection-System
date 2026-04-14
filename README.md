# Credit-Card-Fraud-Detection-System
Cost-sensitive credit card fraud detection system using machine learning, featuring SMOTE for class imbalance, threshold optimization, and SHAP-based explainability to minimise financial risk.
Got you — here’s a **clean, polished, recruiter-level README** you can directly paste into GitHub. This is slightly refined to sound more professional and impactful.

---

# 💳 Credit Card Fraud Detection System

## 🚨 Problem Statement

A new credit card company aims to establish itself as one of the **safest providers** in the western United States.

The goal of this project is to build a **fraud detection system** that:

* Accurately identifies fraudulent transactions
* Prioritizes fraud detection (**high recall**)
* Minimizes financial loss from missed fraud
* Accepts higher false positives as a trade-off

---

## 🧠 Project Overview

This project develops an **end-to-end machine learning pipeline** focused on **business-driven fraud detection** rather than traditional accuracy-based modeling.

The system is designed to **align with real-world financial risk**, ensuring that fraudulent transactions are rarely missed.

---

## ⚙️ Approach

### 🔹 Data Preprocessing

* Handled missing values using median imputation
* Encoded categorical variables using OneHotEncoder
* Standardized numerical features

### 🔹 Feature Engineering

* Created behavioral features:

  * `is_night` → identifies late-night transactions
  * `high_amt` → flags unusually high transactions
* Derived `age` from customer date of birth

### 🔹 Handling Class Imbalance

* Applied **SMOTE (Synthetic Minority Oversampling Technique)**
* Improved detection of rare fraud cases

---

## 🤖 Model Development

Multiple models were evaluated, with **XGBoost** selected as the final model due to its strong performance on structured data.

### Key Techniques:

* Pipeline-based preprocessing + modeling
* Stratified train-test split
* Probability-based predictions
* Threshold tuning (instead of default 0.5)

---

## 💣 Cost-Sensitive Optimization

A custom cost function was designed to reflect real-world impact:

* False Negatives (missed fraud) → **High penalty**
* False Positives → Lower penalty

This ensures the model prioritizes **minimizing financial risk**.

---

## 📊 Model Evaluation

The model was evaluated using:

* **Recall** (primary metric for fraud detection)
* **Precision** (to monitor false alerts)
* **ROC-AUC**
* **Confusion Matrix**
* **Custom Cost Metric**

Threshold optimisation was applied to minimise total cost.

---

## 🔍 Model Explainability (SHAP)

SHAP (SHapley Additive exPlanations) was used to interpret model behavior.

### Key Findings:

* **Transaction amount (`amt`)** is the strongest fraud indicator
* High-value transactions significantly increase fraud probability
* Geographic features suggest regional fraud patterns
* Behavioural features (e.g., night transactions) influence risk

This ensures the model is **transparent and interpretable**.

---

## 📈 Key Insights

* Fraud is concentrated in specific transaction categories
* High-value transactions carry higher fraud risk
* Night-time transactions show elevated fraud probability
* Feature engineering significantly improved model performance

---

## 💼 Business Impact

* Reduced likelihood of missed fraudulent transactions
* Improved fraud detection through cost-sensitive modelling
* Enabled proactive monitoring of high-risk activity
* Provided actionable, explainable insights

---

## 🛠️ Tech Stack

* **Python**
* Pandas, NumPy
* Scikit-learn
* XGBoost
* Imbalanced-learn (SMOTE)
* Plotly (interactive visualisations)
* SHAP (model explainability)

---

## 🚀 Project Structure

```plaintext
credit-card-fraud-detection/
│
├── data/
├── notebooks/
├── src/
├── visuals/
├── README.md
├── requirements.txt
```

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
```

```bash
jupyter notebook
```

---

## 🎯 Key Highlight

> This project focuses on **business-aligned machine learning**, optimising fraud detection using cost-sensitive evaluation instead of traditional accuracy metrics.

---

## 👤 Author

**Bhoomika Anjali Shrivastava**
Aspiring Data Analyst / Data Scientist

