# 🏡 House Price Prediction – ML Regression Project

This project predicts house prices using multiple Machine Learning models and compares their performance.

---

## 📌 Models Used
- Linear Regression
- Random Forest Regressor
- Gradient Boosting
- XGBoost
- Support Vector Regressor (removed due to negative R²)

---

## 📊 Results Summary
| Model | Train R² | Test R² |
|-------|----------|----------|
| Linear Regression | 0.681 | 0.658 |
| Random Forest | 0.948 | 0.589 |
| Gradient Boosting | 0.893 | 0.548 |
| XGBoost | 0.996 | 0.569 |
| SVR | ❌ Removed |

---

MAE:

- Linear Regression: 716583.44
- Random Forest: 793746.96
- Gradient Boosting: 832082.82
- XGBoost: 826035.75

---

MAPE:
- Linear Regression: 16%
- Random Forest: 17.5%
- Gradient Boosting: 17.8%
- XGBoost: 18%

---

## 🧠 Key Features
- OneHotEncoding (categorical features)
- Train/test evaluation
- Multiple metric comparison (R², MAPE)
- Visual model comparison graphs

---

## 🛠 Tech Stack
Python, Pandas, Numpy, Scikit-Learn, XGBoost, Matplotlib

## Google colab link
![house_price_prediction][def]

[def]: https://colab.research.google.com/drive/1ViXcpIC0sZbLpCPmQhG7zEL_-bMWm4gA?usp=sharing