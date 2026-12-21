# AI-Driven-Fairness-and-Bias-Mitigation-in-Credit-Scoring
# AI-Driven Fairness and Bias Mitigation in Credit Scoring

## Project Overview
This project focuses on detecting and evaluating bias in machine learning models used for credit scoring. It aims to examine whether credit risk predictions differ unfairly across demographic groups and explore fairness-aware machine learning techniques to reduce such differences.

## Problem Statement
Traditional credit scoring models may produce biased predictions for different groups of applicants. Such differences can affect the fairness of credit approval decisions. This project investigates prediction differences and evaluates fairness alongside model accuracy.

## Objectives
- Predict credit risk using machine learning algorithms.
- Identify potential bias in credit scoring predictions.
- Evaluate fairness across gender groups.
- Apply fairness-aware machine learning techniques.
- Compare model accuracy and fairness metrics.
- Visualize results through an interactive Power BI dashboard.

## Dataset
**Dataset:** German Credit Dataset  
**Source:** Kaggle  
**Link:** https://www.kaggle.com/datasets/kabure/german-credit-data-with-risk

The dataset contains information such as:
- Age
- Gender
- Job
- Housing
- Saving Accounts
- Checking Accounts
- Credit Amount
- Duration
- Purpose
- Credit Risk

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Fairlearn
- Power BI

## Methodology
1. Dataset collection from Kaggle.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Machine learning model development.
5. Bias detection using gender as a sensitive feature.
6. Fairness-aware model training using Fairlearn.
7. Evaluation using accuracy, Demographic Parity Difference and Equalized Odds Difference.
8. Visualization of results using Power BI.

## Machine Learning Algorithms
- Logistic Regression
- Decision Tree
- Random Forest
- Fairness-aware Logistic Regression

## Fairness Evaluation Metrics
- **Demographic Parity Difference:** Measures differences in positive prediction rates between demographic groups.
- **Equalized Odds Difference:** Measures differences in prediction performance across groups.

Lower difference values generally indicate smaller disparities.

## Dashboard
The Power BI dashboard presents:
- Model Accuracy Comparison
- Bias Before and After Mitigation
- Gender-wise Credit Prediction Analysis
- Equalized Odds Comparison
- Credit Risk Distribution

## Expected Outcomes
- Identification of potential bias in credit scoring predictions.
- Comparison of original and fairness-aware models.
- Understanding the relationship between prediction accuracy and fairness.
- Interactive visualization of fairness evaluation results.

## Conclusion
This project demonstrates how machine learning and fairness evaluation techniques can be combined to investigate bias in credit scoring. It highlights the importance of considering both predictive performance and fairness when developing responsible AI systems.

## Future Scope
- Explore additional demographic groups and fairness metrics.
- Evaluate more machine learning algorithms.
- Test on larger and more diverse datasets.
- Develop a web-based credit fairness evaluation application.

## Author
**Name:** E. Rakshitha  
**Department:** Data Science  
**Project:** AI-Driven Fairness and Bias Mitigation in Credit Scoring

---

*Note: This project is an academic research prototype using the German Credit Dataset. It is not intended for real-world credit approval decisions.*
