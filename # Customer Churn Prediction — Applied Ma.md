# Customer Churn Prediction — Applied Machine Learning Case Study

## Overview
Customer churn is a critical challenge for subscription-based businesses, where retaining
existing customers is often more cost-effective than acquiring new ones. This project
develops a machine learning model to predict customer churn and identify the key drivers
of attrition, with an emphasis on real-world applicability and sound evaluation practices.

## Objectives
- Predict customer churn using supervised machine learning
- Compare a simple, interpretable baseline with a more flexible tree-based model
- Identify and interpret the primary factors associated with churn
- Translate model insights into actionable business recommendations

## Dataset
The dataset contains customer demographic, contract, pricing, and service interaction
features, along with a binary churn indicator. Predefined training and test splits are
used to ensure unbiased evaluation.

## Methodology
The analysis follows a structured workflow:

1. **Exploratory Data Analysis**
   - Focused on understanding churn patterns and data quality
   - Hypotheses (e.g., inferring missing service attributes) were tested and rejected
     when unsupported by the data

2. **Feature Handling**
   - Categorical variables encoded using one-hot encoding
   - Unique customer identifiers removed to prevent leakage-by-identity
   - Missingness handled conservatively to avoid introducing noise

3. **Modeling**
   - Baseline logistic regression model for comparison
   - LightGBM classifier to capture nonlinear relationships and feature interactions

4. **Evaluation**
   - Model development performed on training data with a validation holdout
   - Final performance reported once on a held-out test set (ROC-AUC ≈ 0.82)

5. **Explainability & Insights**
   - Feature importance analysis to identify key churn drivers
   - Results translated into business-oriented insights and recommendations

## Key Results
- The LightGBM model demonstrates strong generalization performance
- Churn risk is primarily associated with pricing pressure, short customer tenure,
  frequent support interactions, and contract structure
- The model supports targeted, proactive retention strategies

## Business Recommendations
- Prioritize early engagement for short-tenure, high-charge customers
- Use repeated support interactions as churn risk signals
- Encourage longer-term contracts through targeted incentives
- Bundle value-added services such as security and technical support

## Limitations & Future Work
- The analysis is based on static snapshot data and does not model time-to-churn
- Incorporating customer lifetime value could further refine retention prioritization
- Future work may include survival analysis or behavioral usage modeling

## Tools & Technologies
- Python, pandas, NumPy
- scikit-learn
- LightGBM
- Matplotlib / Seaborn

## Author
H. Elise Ramsey

This project was completed as part of ongoing data science skill development and portfolio building.