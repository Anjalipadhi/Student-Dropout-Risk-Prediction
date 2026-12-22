# Student Dropout Risk Prediction Using Machine Learning and Deep Learning

## 1. Project Overview

Student dropout is a significant challenge in the education sector. Identifying students who may be at risk of dropping out at an early stage can help educational institutions take appropriate measures and provide timely academic support.

This project focuses on developing an AI-driven student dropout risk prediction system that analyzes student-related data and classifies students into different risk categories using Machine Learning and Deep Learning approaches.

The system aims to support the early identification of potential academic risks and assist educators in making informed, data-driven decisions.

## 2. Project Objectives

- Analyze student-related data to understand patterns associated with dropout risk.
- Perform Exploratory Data Analysis (EDA) to identify meaningful trends and relationships.
- Apply data preprocessing and feature engineering techniques.
- Develop Machine Learning models for student risk classification.
- Evaluate model performance using appropriate classification metrics.
- Explore Deep Learning approaches as part of the planned project development.
- Support early intervention through data-driven insights.

## 3. Dataset Description

The dataset used in the current implementation contains:

- **Total Records:** 2,800
- **Total Columns:** 11
- **Predictor Variables:** 9
- **Target Variable:** Student Risk Category
- **Risk Categories:** Low, Medium, and High

The dataset is used to analyze student-related characteristics and classify their potential risk category.

## 4. Project Methodology

The project follows a systematic approach involving the following stages:

1. **Data Collection:** Loading the student dataset for analysis.
2. **Data Verification:** Checking missing values, duplicate records, and dataset structure.
3. **Exploratory Data Analysis:** Analyzing data distributions, correlations, and relationships.
4. **Feature Engineering:** Preparing and transforming relevant features.
5. **Data Preprocessing:** Applying suitable preprocessing techniques.
6. **Model Development:** Training and evaluating Machine Learning models.
7. **Model Evaluation:** Comparing model performance using cross-validation and test-set metrics.
8. **Prediction:** Demonstrating student risk classification using trained models.

## 5. Models and Implementation Status

The project follows a broader roadmap involving Machine Learning and Deep Learning approaches.

### Currently Implemented Models

- Random Forest Classifier
- LightGBM Classifier

The current implementation includes data preprocessing, feature engineering, five-fold cross-validation, model evaluation, confusion matrices, ROC curves, permutation feature importance, and a sample prediction demonstration.

### Planned Models and Enhancements

The following components are part of the future development roadmap and have not yet been implemented:

- XGBoost
- Artificial Neural Network (ANN/MLP)
- TabNet
- Tabular ResNet
- Hyperparameter Optimization using Optuna
- Model Explainability using SHAP
- Probability Calibration
- Fairness Evaluation
- Interactive Prediction Dashboard

## 6. Model Performance and Evaluation

The following results were obtained from the currently implemented models:

| Evaluation Metric | Random Forest | LightGBM |
|---|---:|---:|
| Cross-Validation Accuracy | 45.22% | 39.02% |
| Cross-Validation Macro-F1 | 0.2930 | 0.3277 |
| Test Accuracy | 45.00% | 39.29% |
| Test Macro-F1 | 0.2956 | 0.3476 |
| High-Risk Recall | 5.88% | 19.33% |
| ROC-AUC | 0.5049 | 0.5129 |

**Observation:** LightGBM achieved a higher Macro-F1 score and High-Risk Recall, whereas Random Forest achieved higher accuracy. The results indicate that further model improvement is required, particularly in identifying high-risk students.

## 7. Future Scope

The project will be further extended by:

- Implementing additional Machine Learning and Deep Learning models.
- Improving predictive performance through hyperparameter optimization.
- Incorporating explainability techniques to understand model predictions.
- Evaluating model fairness and reliability.
- Developing an interactive dashboard for student risk prediction.
- Supporting educators through interpretable, data-driven insights.

## 8. Project Status

**Current Stage: Initial Machine Learning Implementation**

Random Forest and LightGBM have been implemented and evaluated. The remaining models and advanced enhancements are planned for future development.

The proposed system is intended to serve as a human-centered decision-support tool for educators rather than an automated mechanism for making decisions about students.

## Author

**Anjali Padhi**  
B.Tech – Computer Science and Engineering (AI & ML)  
Siksha 'O' Anusandhan University

---

*This project is developed as part of an academic initiative focused on applying Artificial Intelligence and Machine Learning techniques to student dropout risk prediction.*
