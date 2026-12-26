
<div align="center">

# 🏦 Holistic Data Preparer
### Customer Credit Risk — Data Preprocessing & Feature Engineering

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-purple)
![NumPy](https://img.shields.io/badge/NumPy-Scientific_Computing-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

**An End-to-End Data Preprocessing and Feature Engineering Project**

</div>

---

## 🎯 Project Objective

The main objective of this project is to prepare a Customer Credit Risk Dataset for Machine Learning.

This project covers:

- Data Understanding
- Data Cleaning
- Missing Value Imputation
- Outlier Detection & Treatment
- Categorical Encoding
- Numerical Encoding
- Feature Scaling
- Feature Transformation
- Feature Engineering

## 📊 Dataset Information

| Information | Details |
|---|---|
| Project | Customer Credit Risk |
| Domain | Finance |
| Rows | 3,000 |
| Original Columns | 15 |
| Final Columns | 42 |
| Target Variable | default_flag |
| Problem Type | Binary Classification |

## 🔄 Project Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Missing Value Handling
5. Outlier Detection
6. Encoding
7. Binning
8. Feature Scaling
9. Feature Transformation
10. Feature Engineering
11. Final Dataset Preparation

---

# 📈 Project Visualizations

## 1. Missing Values Analysis

![Missing Values](images/01_missing_values.webp)

## 2. Imputation Error Comparison

![Imputation Comparison](images/02_imputation_comparison.webp)

## 3. Outlier Detection Before & After

![Outlier Detection](images/03_outliers_before_after.webp)

## 4. Feature Transformation

![Feature Transformation](images/04_transformations.webp)

## 5. Feature Scaling Comparison

![Feature Scaling](images/05_scaling_comparison.webp)

## 6. Correlation Heatmap

![Correlation Heatmap](images/06_correlation_heatmap.webp)

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook

## 🧰 Techniques Used

### Missing Value Imputation
- Mean
- Median
- Mode
- KNN Imputer
- MICE
- Random Sample Imputation
- Missing Indicator

### Outlier Handling
- Z-Score
- IQR
- Percentile
- Winsorization

### Encoding
- Label Encoding
- Ordinal Encoding
- One-Hot Encoding

### Feature Scaling
- StandardScaler
- MinMaxScaler
- MaxAbsScaler
- RobustScaler
- Normalizer

### Transformation
- Log Transformation
- Square Root
- Reciprocal
- Box-Cox
- Yeo-Johnson

## 🧪 Feature Engineering

New features created:

1. Debt-to-Income Ratio
2. Average Monthly Transactions
3. Spending-to-Income Ratio
4. Join Year
5. Join Month
6. Join Day
7. Join Weekday

**Formula:**

```python
debt_to_income = loan_amount / annual_income

avg_monthly_trans = transaction_count / 6

spending_to_income = spending_ratio / 100
```

## 📁 Project Structure

```text
Customer_Credit_Risk/
│
├── Credit_Risk_Project.ipynb
├── README.md
├── requirements.txt
│
├── data/
│   ├── credit_risk_data.csv
│   └── final_processed_data.csv
│
├── reports/
│   └── data_quality_report.html
│
└── images/
    ├── 01_missing_values.webp
    ├── 02_imputation_comparison.webp
    ├── 03_outliers_before_after.webp
    ├── 04_transformations.webp
    ├── 05_scaling_comparison.webp
    └── 06_correlation_heatmap.webp
```

## ⚙️ Installation

Install required libraries:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

## ⚠️ Important Note

This project focuses on Data Preprocessing and Feature Engineering.

The dataset is synthetic and intended for educational purposes. A final Machine Learning model and leakage-safe evaluation pipeline are future improvements.

## 🚀 Future Improvements

- Build a complete Machine Learning Pipeline.
- Add Logistic Regression.
- Add Random Forest.
- Perform model evaluation.
- Improve feature selection.
- Add model comparison.

## 👨‍💻 Author

**Mukesh Kote**

Data Science & AIML Student

---

<div align="center">

**Thank You for Visiting My Project!**

</div>
