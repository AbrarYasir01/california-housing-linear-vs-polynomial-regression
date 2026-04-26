# 🏠 California Housing Price Prediction (Linear & Polynomial Regression)

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

This project builds and evaluates **Linear Regression and Polynomial Regression models** to predict housing prices using the California Housing dataset.

It demonstrates a complete ML workflow:

* Data loading and preprocessing
* Correlation analysis
* Model training
* Evaluation using multiple metrics
* Comparison of polynomial degrees

---

## 📊 Dataset

* Source: `sklearn.datasets.fetch_california_housing`
* Target Variable: **Median House Value (MedHouseVal)**
* Key Feature Used: **Median Income (MedInc)**

---

## 🧠 Models Used

### 🔹 Linear Regression

* Simple baseline model
* Assumes linear relationship between income and house price

### 🔹 Polynomial Regression

* Captures non-linear relationships
* Tested degrees: **1, 2, 3, 5**

---

## 📈 Evaluation Metrics

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* R² Score

---

## 📊 Results (Example)

| Degree | Train R²    | Test R²     | Train RMSE           | Test RMSE |
| ------ | ----------- | ----------- | -------------------- | --------- |
| 1      | ~0.47       | ~0.48       | Moderate             | Moderate  |
| 2      | Higher      | Higher      | Lower                | Lower     |
| 3      | Even Higher | Slight Drop | Risk of overfitting  |           |
| 5      | Very High   | Lower       | Overfitting observed |           |

✔ Polynomial models improve performance initially
❗ Higher degrees lead to **overfitting**

---

## 🔍 Correlation Analysis

A correlation matrix is plotted to understand relationships between features.

* Strong positive correlation between **MedInc and MedHouseVal**
* Helps justify feature selection

---

## 📁 Project Structure

```
california-housing-regression/
│
├── california-housing-regression.py
├── README.md
├── requirements.txt
```

---

## ⚙️ Installation

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

```bash
python california-housing-regression.py
```

---

## 🧠 Key Learnings

* Importance of feature selection
* Linear vs non-linear modeling
* Overfitting in higher-degree polynomial models
* Model evaluation using multiple metrics

---

## 🚀 Future Improvements

* Use multiple features instead of one
* Add regularization (Ridge, Lasso)
* Visualize regression curves
* Perform cross-validation

---

## 👨‍💻 Author

MD.Abrar Yasir

---

## ⭐ Support

If you found this helpful, consider giving it a ⭐ on GitHub!
