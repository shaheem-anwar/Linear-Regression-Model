# Linear Regression Model

A machine learning project implementing a **Multiple Linear Regression** model using the Scikit-learn Diabetes dataset.

## 📌 Project Overview

This project explores how multiple patient-related features can be used to predict a quantitative measure of **disease progression one year after baseline**.

The dataset contains **442 observations** and 10 numerical predictive features, including age, sex, BMI, blood pressure, cholesterol measurements, and blood sugar level.

## 📊 Dataset

The project uses the built-in **Diabetes dataset from Scikit-learn**.

### Features

* Age
* Sex
* BMI
* Blood Pressure
* Total Serum Cholesterol (s1)
* LDL (s2)
* HDL (s3)
* Total Cholesterol / HDL (s4)
* Serum Triglycerides-related measure (s5)
* Blood Sugar Level (s6)

The dataset features are already mean-centered and scaled.

## ⚙️ Methodology

The project follows these main steps:

1. Load the Diabetes dataset using Scikit-learn.
2. Separate the predictor variables (`X`) and target variable (`y`).
3. Split the dataset into training and testing sets using an **80/20 split**.
4. Train a Multiple Linear Regression model.
5. Generate predictions on the test set.
6. Evaluate the model using:

   * Mean Squared Error (MSE)
   * R² (Coefficient of Determination)
7. Visualize actual versus predicted values using a scatter plot.

## 📈 Model Results

The current model achieved:

* **MSE:** 4081.57
* **R²:** 0.300

An R² of approximately 0.30 indicates that the model explains around 30% of the variance in the target variable on the test set.

## 📉 Actual vs Predicted

The project includes a scatter plot comparing the actual target values with the model's predicted values. This visualization helps assess how closely the predictions follow the observed values.

## 🛠️ Technologies

* Python
* NumPy
* Scikit-learn
* Seaborn
* Matplotlib
* Jupyter Notebook

## 📁 Project Structure

```text
Linear-Regression-Model/
│
├── Linear Regression.ipynb
└── README.md
```

## 🚀 Future Improvements

Potential improvements include:

* Feature selection and analysis
* Residual analysis
* Testing Linear Regression assumptions
* Cross-validation
* Comparing Linear Regression with Ridge and Lasso Regression
* Hyperparameter tuning and model comparison

## 📚 Dataset Source

The Diabetes dataset is provided through Scikit-learn and originates from research by Efron, Hastie, Johnstone, and Tibshirani.

---

**Author:** Shaheem Anwar
