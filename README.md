<div align="center">

# 🏦 Holistic Data Preparer
### Customer Credit Risk: Data Preprocessing & Feature Engineering

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-purple)
![NumPy](https://img.shields.io/badge/NumPy-Scientific_Computing-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)


## 🎥 Project Video

[![Watch the project video](https://img.youtube.com/vi/O5Ymkmq_4fc/hqdefault.jpg)](https://youtu.be/O5Ymkmq_4fc)

▶️ **[Watch the video on YouTube](https://youtu.be/O5Ymkmq_4fc)**



**Raw customer data (3,000 × 15) → numeric, gap-free dataset (3,000 × 42)**

[Overview](#-overview) • [Data](#-dataset) • [Architecture](#%EF%B8%8F-project-architecture) • [Pipeline](#-pipeline) • [Results](#-key-results) • [Visuals](#-visualizations) • [Run](#%EF%B8%8F-how-to-run) • [Roadmap](#-roadmap)

</div>

---

## 🎯 Overview

This project prepares a customer credit risk dataset for Machine Learning. The target is `default_flag` (0 = no default, 1 = default), a **binary classification** problem.

Since defaulters are the minority class, the planned evaluation metrics are **Recall, F1 and ROC-AUC**. No model is trained yet.

## 📊 Dataset

The dataset is synthetic and intended for educational use.

| Property | Value |
|---|---|
| Rows | 3,000 |
| Original columns | 15 |
| Final columns | 42 |
| Class balance | 70.7% non-default, 29.3% default |

**Original columns**

| Type | Columns |
|---|---|
| Identifier | `customer_id` |
| Numeric | `age`, `annual_income`, `loan_amount`, `credit_score`, `repayment_history`, `transaction_count`, `spending_ratio` |
| Categorical | `gender`, `region`, `education_level`, `employment_type`, `loan_purpose` |
| Date | `join_date` |
| Target | `default_flag` |

**Missing values**

| Column | Missing | % |
|---|---:|---:|
| `annual_income` | 227 | 7.6 |
| `age` | 199 | 6.6 |
| `employment_type` | 199 | 6.6 |
| `credit_score` | 162 | 5.4 |
| `gender` | 138 | 4.6 |

Dropping every incomplete row would leave only 2,175 of 3,000 rows, so values are imputed instead.

## 🗺️ Project Architecture

<div align="center">

[![Architecture diagram of mukesh-kote-official/holistic-data-preparer](https://gitdiagram.com/mukesh-kote-official/holistic-data-preparer/diagram.png)](https://gitdiagram.com/mukesh-kote-official/holistic-data-preparer?utm_source=readme&utm_medium=picture)

*Overview of the notebook stages (generated with GitDiagram). For the exact execution order, see the pipeline below.*

</div>

## 🔄 Pipeline

```mermaid
flowchart LR
    A[Raw CSV<br/>3000 × 15] --> B[Data<br/>understanding]
    B --> C[Imputation]
    C --> D[IQR capping]
    D --> E[Date, encoding<br/>and binning]
    E --> F[Ratios and<br/>transforms]
    F --> G[Standard<br/>scaling]
    G --> H[Final data<br/>3000 × 42]
```

### 1. Missing value imputation

| Columns | Final method |
|---|---|
| `age`, `annual_income`, `loan_amount`, `credit_score` | MICE (`IterativeImputer`) with valid-range limits |
| `gender`, `employment_type` | Most frequent value |
| `annual_income` | Extra `income_was_missing` indicator |

Also demonstrated: mean, median, KNN, random sample and complete case analysis. Mean, median, KNN and MICE are compared by hiding 15% of known incomes and measuring MAE.

### 2. Outlier treatment

| Column | Z-score | IQR | Percentile |
|---|---:|---:|---:|
| `annual_income` | 40 | 160 | 60 |
| `loan_amount` | 40 | 205 | 60 |
| `credit_score` | 46 | 56 | 30 |

**IQR capping** (1.5 × IQR) is applied to the final data, so no rows are removed. Winsorization and Z-score trimming are shown as demos.

### 3. Encoding and binning

| Technique | Applied to |
|---|---|
| Ordinal encoding | `education_level` |
| Label encoding | `gender` |
| One-hot encoding | `region`, `loan_purpose`, `employment_type` |
| Equal-width binning | `annual_income` |
| Custom binning | `repayment_history` |
| Quantile and K-Means binning | `transaction_count` |
| Binarization | `credit_score` > 700 → `high_credit` |

### 4. Feature engineering

| Feature | Definition |
|---|---|
| `debt_to_income` | `loan_amount / annual_income` |
| `avg_monthly_trans` | `transaction_count / 6` (assumes a 6-month window) |
| `spending_to_income` | `spending_ratio / 100` (percentage as a fraction) |
| `join_year`, `join_month`, `join_day`, `join_weekday` | Parts of `join_date` |

### 5. Transformation and scaling

| Feature | Skew |
|---|---:|
| `spending_ratio` (original) | 1.06 |
| Square root | 0.27 |
| Log | -0.53 |
| Reciprocal | 3.24 |
| `loan_amount` (after capping) | 1.04 |
| Box-Cox | -0.02 |
| Yeo-Johnson | -0.02 |

StandardScaler, MinMaxScaler, MaxAbsScaler, RobustScaler and Normalizer are compared. **StandardScaler** is used for the final data.

A `ColumnTransformer` + `Pipeline` demo also imputes, scales and one-hot encodes the raw data in one step (output: 3,000 × 22).

## 🔍 Key Results

Correlation with `default_flag`:

| Feature | Correlation |
|---|---:|
| `repayment_history` | +0.316 |
| `credit_score` | -0.307 |
| `debt_to_income` | +0.146 |
| `loan_amount` | +0.109 |
| `spending_ratio` | +0.045 |
| `annual_income` | -0.016 |

- Repayment history and credit score show the strongest linear relationships with default.
- The engineered `debt_to_income` correlates more strongly than `loan_amount` or `annual_income` alone.
- Correlation measures linear association only. It is not proof of cause or of model importance.

## 📈 Visualizations

### Missing values
![Missing Values](images/01_missing_values.png)

### Imputation error comparison
![Imputation Comparison](images/02_imputation_comparison.png)

### Outliers before and after
![Outlier Detection](images/03_outliers_before_after.png)

### Feature transformation
![Feature Transformation](images/04_transformations.png)

### Feature scaling
![Feature Scaling](images/05_scaling_comparison.png)

### Correlation heatmap
![Correlation Heatmap](images/06_correlation_heatmap.png)

## 📁 Project Structure

```text
Customer_Credit_Risk/
│
├── Credit_Risk_Project.ipynb          # Main notebook: poora preprocessing workflow
├── README.md                          # Project documentation
│
├── data/
│   ├── credit_risk_data.csv           # Raw dataset (3,000 × 15)
│   └── final_processed_data.csv       # Processed dataset (3,000 × 42)
│
├── data_quality_report.html           # ydata-profiling report (raw data)
│
└── images/
    ├── 01_missing_values.png          # Missing values per column
    ├── 02_imputation_comparison.png   # Imputation error (MAE) comparison
    ├── 03_outliers_before_after.png   # Boxplots: capping se pehle aur baad
    ├── 04_transformations.png         # Skew: transformation se pehle aur baad
    ├── 05_scaling_comparison.png      # Paanch scalers ka comparison
    └── 06_correlation_heatmap.png     # Important features ka correlation
```

## ⚙️ How to Run

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter ydata-profiling
jupyter notebook Credit_Risk_Project.ipynb
```

Before running:

1. In the data loading cell, set the path to `data/credit_risk_data.csv`.
2. To export the processed data, uncomment the `final.to_csv(...)` line.

## ⚠️ Limitations

- Imputation, capping and scaling are fitted on the full dataset. For modelling, split into train and test first and fit on train only, to avoid **data leakage**.
- The final data keeps several versions of the same feature (transforms and bins), so feature selection is needed.
- The data is synthetic, so findings should not be used for real lending decisions.

## 🚀 Roadmap

- [ ] Stratified train/test split
- [ ] Leakage-safe end-to-end `Pipeline`
- [ ] Logistic Regression baseline
- [ ] Random Forest and model comparison
- [ ] Evaluation with Recall, F1 and ROC-AUC
- [ ] Class imbalance handling
- [ ] Feature selection

## 👨‍💻 Author

**Mukesh Kote**, Data Science & AIML Student

<div align="center">

⭐ **If you found this project useful, consider giving it a star!**

</div>
