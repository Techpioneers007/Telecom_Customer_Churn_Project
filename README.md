# Telecom_Customer_Churn_Project
Telecom Customer Churn Prediction

Overview

An end-to-end machine learning project focused on predicting customer churn in the telecommunications industry using customer data, exploratory data analysis, feature engineering and classification models.

Objectives

- Analyze customer churn behavior.
- Perform data cleaning and preprocessing.
- Explore important customer patterns through EDA.
- Engineer predictive features.
- Train and evaluate multiple machine learning models.
- Tune the best-performing model.
- Develop business recommendations.

Dataset

The dataset contains approximately 100,000 customer records from two files:

- "Client.csv"
- "Record.csv"

Both datasets were merged using "Customer_ID".

Target variable: "churn"

- "0": Customer stayed
- "1": Customer churned

Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

Workflow

1. Data loading and integration
2. Data quality checks
3. Exploratory Data Analysis
4. Correlation analysis
5. Feature engineering
6. Feature importance analysis
7. Model training
8. Model evaluation
9. Hyperparameter tuning
10. Business analysis

Models

- Logistic Regression
- Random Forest Classifier
- Extra Trees Classifier

Random Forest was selected for hyperparameter tuning.

Final Model Performance

Metric| Score
Accuracy| 63.09%
Precision| 62.48%
Recall| 63.85%
F1 Score| 63.16%
ROC-AUC| 0.68367

Key Findings

- Equipment age was among the most influential predictive features.
- Changes in customer usage were informative.
- Customer tenure contributed to predictive patterns.
- Revenue-change patterns were explored.

Business Recommendations

- Investigate retention opportunities for customers with older equipment.
- Monitor changes in customer usage.
- Consider proactive retention campaigns.
- Use predictive scores to prioritize customer support.

Limitations

The model achieved moderate predictive performance. Predictive associations do not establish causality, and further validation is necessary before real-world deployment.

Future Work

- Explore XGBoost, LightGBM and CatBoost.
- Use SHAP for model interpretation.
- Optimize prediction thresholds.
- Build an interactive dashboard.
- Improve model performance through additional feature engineering.

Project

GCC World 2026 — Data Science & AI Final Assignment
