
# Customer Churn & Retention Intelligence Platform

An end-to-end Machine Learning project designed to analyze customer behavior, predict customer churn, explain churn predictions, and support data-driven customer retention decisions.

## Project Overview

Customer churn is a major challenge for subscription-based businesses. Losing existing customers can affect revenue and long-term business growth.

This project aims to build a machine learning-powered platform that identifies customers at risk of leaving, analyzes factors associated with churn, and provides actionable insights to support retention strategies.

## Objectives

- Analyze customer data using Python and SQL.
- Perform exploratory data analysis and feature engineering.
- Build and compare multiple machine learning models.
- Handle class imbalance and evaluate model performance.
- Explain predictions using SHAP.
- Develop a REST API using FastAPI.
- Build an interactive dashboard using Streamlit.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Database | SQL |
| Machine Learning | Scikit-learn, XGBoost |
| Explainable AI | SHAP |
| Backend | FastAPI |
| Dashboard | Streamlit, Plotly |
| Version Control | Git, GitHub |

## Dataset

**IBM Telco Customer Churn Dataset**

Source: [Kaggle Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

The dataset contains customer information, account details, subscribed services, billing information, and churn status.

## Project Architecture

Raw Data → Data Cleaning → Exploratory Data Analysis → Feature Engineering → Model Training → Model Evaluation → SHAP Explainability → FastAPI → Streamlit Dashboard

## Project Structure

```text
customer-churn-retention-intelligence/
├── data/
├── notebooks/
├── src/
├── sql/
├── models/
├── api/
├── dashboard/
├── tests/
├── reports/
├── README.md
└── .gitignore
```

## Current Development Status

- [x] GitHub repository setup
- [x] Initial project structure
- [x] Git configuration
- [ ] Data collection and understanding
- [ ] Exploratory data analysis
- [ ] Data preprocessing
- [ ] Model development and comparison
- [ ] Model explainability using SHAP
- [ ] FastAPI development
- [ ] Streamlit dashboard
- [ ] Testing and deployment

## Future Improvements

- Customer segmentation
- Revenue-at-risk analysis
- Retention prioritization
- Model monitoring and performance tracking

## Limitations

Predictions will be based on historical churn patterns in the available dataset. Retention recommendations will be treated as decision-support suggestions, not as proven causal interventions.

---

**Project Status:** In Development
