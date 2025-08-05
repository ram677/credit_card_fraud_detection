# 💳 Credit Card Fraud Detection

## 🧠 Project Overview

The goal of this project is to develop a machine learning model that accurately detects fraudulent credit card transactions using historical data. By analyzing transaction patterns, the model can distinguish between legitimate and fraudulent activity — helping financial institutions to **flag suspicious behavior early and reduce financial risk**.

### 🚩 Key Challenges
- **Highly imbalanced dataset** (fraudulent transactions are only ~0.02% of total).
- Need for **high precision** to minimize false positives.
- Need for **high recall** to catch as many actual frauds as possible.

---

## 📁 Dataset

- **Source:** [Kaggle Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- **Features:**
  - `Time`: Seconds elapsed between the transaction and the first transaction in the dataset.
  - `V1` to `V28`: PCA-transformed features for confidentiality.
  - `Amount`: Transaction amount.
  - `Class`: Target (0 = legitimate, 1 = fraud).

---

## 📊 Evaluation Summary

| Metric                    | Value     |
|--------------------------|-----------|
| Accuracy                 | 0.9996    |
| Precision                | 0.9873    |
| Recall                   | 0.7959    |
| F1-Score                 | 0.8814    |
| Matthews Corr. Coef.     | 0.8863    |

> ⚠️ **Note**: Despite high accuracy, the model may still miss some fraud cases due to class imbalance. Precision and recall are more meaningful here.

---

## 📊 Visualizations

- **Correlation Heatmap** for feature relationships.
- **Confusion Matrix** for performance analysis.
- **Distribution of Transaction Amounts** by class.

---

## 🚀 Future Improvements

- Apply **SMOTE**, **undersampling**, or **oversampling** techniques.
- Try alternative algorithms: **XGBoost**, **Isolation Forest**, **Autoencoders**.
- Deploy the model in a **real-time fraud monitoring system**.

---

## 🧪 Requirements

- Python 3.x
- pandas, numpy
- matplotlib, seaborn
- scikit-learn