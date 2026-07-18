# Enterprise Customer Churn Predictive System

## 📌 Project Overview
This repository contains the end-to-end data science pipeline developed for my Master of Science in Data Analytics (MSDA) Capstone at Western Governors University. The goal of this project is to build an enterprise-level predictive model that identifies high-propensity customer churn risks using multi-dimensional account metrics, behavioral data, and historical service indicators. By translating raw relational data into clean, actionable diagnostic risks, this system enables business retention teams to execute targeted mitigation strategies.

## 🚀 Key Features
*   **Robust Data Engineering Pipeline:** Implemented advanced data preprocessing modules covering multi-collinearity diagnosis, automated outlier treatment, and missing-value imputation.
*   **High-Performance Classification Modeling:** Evaluated and optimized multiple supervised machine learning architectures—including ensemble methods—to maximize predictive accuracy and classification metrics.
*   **Production-Ready Diagnostics:** Designed structured feature scaling and variable encoding pipelines to ensure reliable model inference and repeatable evaluation constraints.
*   **Executive Business Intelligence:** Developed analytical matrices mapped to diagnostic risk classifications, serving as a functional engine for interactive business visualizations (Tableau/Power BI).

## 🛠️ Tech Stack & Libraries
*   **Languages:** Python (v3.9+), SQL
*   **Data Wrangling & Analysis:** Pandas, NumPy, SciPy
*   **Machine Learning Ecosystem:** Scikit-learn, XGBoost, Statsmodels
*   **Visualization:** Seaborn, Matplotlib, Tableau Desktop

## 📊 Data Pipeline Architecture
The predictive pipeline follows a rigorous four-stage architecture to transform raw data into enterprise insights:

1. **Ingestion & Auditing:** Systematic importing of tabular customer records (`churn_prepared.csv`) with automated checks for data integrity, missing indices, and tracking anomalies.
2. **Exploratory Data Analysis (EDA):** Applied rigorous statistical profiling, including feature correlation matrices, Variance Inflation Factor (VIF) assessments to address collinearity, and distribution skew inspections.
3. **Feature Engineering & Preprocessing:** Executed categorical label/one-hot encoding, feature normalization (StandardScaler), and structured data splits based on strict evaluation boundaries to prevent data leakage.
4. **Model Training & Hyperparameter Tuning:** Trained baseline and tuned classifiers, validating performance against localized cross-validation targets.

## 📈 Key Results & Metrics
*   **Data Quality Assurance:** Achieved a 100% clean data profile post-preprocessing through structural multi-variable imputation scripts.
*   **Business Impact:** Successfully isolated the leading indicators driving client churn, providing an analytical framework capable of reducing customer attrition via proactive risk identification.

## 📂 Repository Structure
```text
├── data/
│   └── churn_prepared.csv          # Cleaned, high-dimensional account dataset
├── notebooks/
│   └── Capstone_Modeling_Pipeline.ipynb  # Comprehensive development notebook
├── src/
│   ├── preprocessing.py            # Custom scripts for encoding, scaling, and imputation
│   └── model_eval.py               # Evaluation loops, validation splits, and metric scoring
├── README.md                       # Repository documentation
└── requirements.txt                # Python environment tracking dependencies
```

## ⚙️ Installation & Usage

1. **Clone the Repository:**
   ```bash
   git clone https://github.com
   cd WGU-MSDA-DATA-SCIENCE-D606-Capstone
   ```

2. **Set Up Your Environment:**
   ```bash
   python -m venv venv
   source venv/bin/bin/activate  # On Windows use: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Run the Notebook Pipeline:**
   Launch your Jupyter environment to explore the complete model building and data preparation pipeline:
   ```bash
   jupyter lab
   ```

## 🎓 Academic Context
* **Author:** David W. Barker, MS (Student ID: 001016436)
* **Institution:** Western Governors University (WGU)
* **Program:** Master of Science, Data Analytics (Data Science Track)
* **Course:** Graduate Data Science Capstone (D606)
