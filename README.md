# Task 03: Decision Tree Classifier - Bank Marketing Prediction
Decision Tree Classifier to predict customer product subscription using Bank Marketing dataset.

## 📌 Project Overview
Build a Decision Tree Classifier to predict whether a customer will purchase/subscribe to a term deposit based on demographic and behavioral data using the Bank Marketing dataset from the UCI Machine Learning Repository.

## 🛠️ Tech Stack & Libraries
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn

## 📊 Dataset Information
- **Source:** UCI Machine Learning Repository (Bank Marketing Dataset)
- **Total Records:** 45,211 rows
- **Target Variable:** `y` (Has the client subscribed a term deposit? Yes/No)

## 🚀 Workflow
1. **Data Preprocessing:** Checked missing values, mapped target variable (`yes`/`no` -> `1`/`0`), and encoded categorical variables using One-Hot Encoding (`pd.get_dummies`).
2. **Train-Test Split:** Split data $80\%$ for training and $20\%$ for testing using stratified sampling.
3. **Model Building:** Trained a `DecisionTreeClassifier` with `max_depth=5` to prevent overfitting.
4. **Evaluation:** Evaluated model performance using Accuracy Score, Confusion Matrix, and Classification Report.
5. **Visualization:** Plotted the decision tree structure and feature importances.

## 📈 Results & Key Features
- **Top Decision Features:** `duration` (call duration) and `poutcome_success` (previous campaign outcome) were the primary drivers for predicting customer conversion.

## 📷 Output Visualizations
![Decision Tree](decision_tree.png)
