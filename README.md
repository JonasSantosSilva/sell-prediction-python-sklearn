# Health Insurance Cross-Sell Prediction

A machine learning project to predict whether existing health insurance customers are likely to purchase vehicle insurance — helping insurers target cross-sell campaigns more effectively.

---

## Overview

This notebook covers the full pipeline from exploratory data analysis to model training and prediction using a real-world Kaggle dataset.

---

## Dataset

**Source:** [Health Insurance Cross Sell Prediction — Kaggle](https://www.kaggle.com/datasets/anmolkumar/health-insurance-cross-sell-prediction/data)
**Author:** Anmol Kumar (2021)

| File | Description |
|------|-------------|
| `train.csv` | Labelled training data |
| `test.csv` | Unlabelled test data for predictions |

**Key Features:** `Age`, `Driving_License`, `Region_Code`, `Previously_Insured`, `Annual_Premium`, `Policy_Sales_Channel`, `Vintage`
**Target:** `Response` (1 = interested, 0 = not interested)

---

## Exploratory Data Analysis

- Histograms for feature distributions
- Correlation heatmap
- Bar plots of `Response` rate by `Age`
- Box plots and pairplots for numerical features
- Outlier handling (removed `Annual_Premium > 30,000`)

---

## Machine Learning Models

Models evaluated using **Stratified K-Fold Cross-Validation (10 splits)**:

- Logistic Regression
- Decision Tree
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Naive Bayes

Model performance is compared using a box plot of cross-validation scores.

---

## Project Structure

```
├── Sell-Prediction-Python-Sklearn.ipynb   # Main notebook
├── train.csv                              # Training dataset
├── test.csv                               # Test dataset
└── README.md
```

---

## Author

**Jonas dos Santos Silva**
Electronics Engineer / Data Scientist
eng.jonas.s@gmail.com

---

## References

- Anmol Kumar (2021). *Health Insurance Cross Sell Prediction*. Kaggle.
- Prashant Kumar (2025). *Health Insurance Cross Sell Prediction*. Kaggle.
