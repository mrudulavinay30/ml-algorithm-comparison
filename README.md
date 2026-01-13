# Heart Disease Prediction – ML Algorithm Comparison

## 📌 Project Overview
This project builds and compares multiple Machine Learning classification algorithms to predict the presence of heart disease using the UCI Heart Disease dataset. The goal is to analyze model performance, understand bias–variance behavior, and select the most suitable model based on evaluation metrics.

---

## 🎯 Objectives
- Predict whether a patient has heart disease
- Compare performance of multiple ML algorithms
- Understand overfitting vs generalization
- Use proper evaluation metrics beyond accuracy

---

## 📊 Dataset
- **Source:** UCI Heart Disease Dataset
- **Target Variable:** `num`
  - Converted to binary:
    - `0` → No heart disease
    - `1` → Presence of heart disease

---

## ⚙️ Machine Learning Models Used
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)

---

## 🛠️ Technologies & Libraries
- Python
- Pandas, NumPy
- Scikit-learn
- Jupyter Notebook

---

## 🔄 Workflow
1. Data loading and exploration
2. Data preprocessing
   - Handling categorical variables using One-Hot Encoding
   - Feature scaling using StandardScaler
3. Train-test split
4. Model training
5. Model evaluation using multiple metrics

---

## 📈 Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

---

## 🧪 Sample Results (Logistic Regression)
- **Accuracy:** ~85%
- **ROC-AUC:** ~0.91
- Strong balance between precision and recall

---

## 🔍 Key Learnings
- Accuracy alone is not sufficient for evaluation
- Random Forest reduces overfitting compared to Decision Trees
- Feature scaling is essential for distance-based models like KNN and SVM
- Ensemble models improve generalization

---

## 🚀 How to Run the Project

### 1️⃣ Install dependencies
```bash
pip install -r requirements.txt
