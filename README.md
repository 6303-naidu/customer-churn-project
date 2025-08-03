# 📊 Customer Churn Prediction Using Machine Learning

This project focuses on predicting customer churn using various machine learning algorithms. Accurately identifying customers at risk of leaving helps businesses retain users and reduce churn-related revenue loss.

---

## 🧠 Objective

To build and compare multiple ML models that predict whether a telecom customer will churn based on their profile, usage, and subscription details.

---

## 📁 Dataset

- **Source**: [Kaggle - Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Rows**: ~7,000
- **Target**: `Churn` (Yes/No)
- **Features**: 
  - Demographics: gender, senior citizen, partner, dependents
  - Services: internet, phone, streaming, contract type
  - Account Info: tenure, payment method, total charges, etc.

---

## 🛠️ Tools & Libraries Used

- Python 3
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Google Colab

---

## 🤖 Machine Learning Models

Models trained and evaluated:

| Model                 | Accuracy (approx.) |
|----------------------|--------------------|
| Logistic Regression  | 80%                |
| Random Forest        | 83%                |
| Support Vector Machine (SVM) | 81%       |
| **XGBoost**          | ✅ 85% (Best)      |

---

## 🔍 Project Workflow

1. Load and clean dataset
2. Encode categorical variables
3. Train/test split
4. Train models using scikit-learn and XGBoost
5. Evaluate with accuracy, precision, recall, and F1-score
6. Select best-performing model

---

## ✅ Key Findings

- Churn is higher among customers with month-to-month contracts and higher monthly charges.
- Longer-tenure customers are more likely to stay.
- XGBoost achieved the best balance between precision and recall.

---

## 🚀 How to Run

1. Open the notebook in [Google Colab](https://colab.research.google.com)
2. Upload the `Telco Customer Churn.csv` dataset when prompted
3. Run the cells from top to bottom to train models and view results

---

## 📌 Author

- **Your Name** (Varri Appalanaidu)
- **GitHub**: [6303-naidu](https://github.com/6303-naidu/customer-churn-project.git)

---

## 📜 License

This project is open-source under the [MIT License](LICENSE).
