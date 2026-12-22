# Student-Dropout-Risk-Prediction
An AI-driven student dropout risk prediction system using Machine Learning and Deep Learning approaches to analyze student data, identify potential academic risks, and support early intervention through data-driven insights.

# Student Dropout Risk Prediction Using Machine Learning and Deep Learning

##  Project Overview

Student dropout is a significant challenge in the education sector. Identifying students who may be at risk of dropping out at an early stage can help educational institutions take appropriate measures and provide timely academic support.

This project focuses on developing an AI-driven student dropout risk prediction system that analyzes student-related data and classifies students into different risk categories using Machine Learning and Deep Learning approaches.

The system aims to support early identification of potential academic risks and assist educators in making informed, data-driven decisions.

##  Project Objectives

- Analyze student-related data to understand patterns associated with dropout risk.
- Perform Exploratory Data Analysis (EDA) to identify meaningful trends and relationships.
- Apply data preprocessing and feature engineering techniques.
- Develop Machine Learning models for student risk classification.
- Evaluate model performance using appropriate classification metrics.
- Explore Deep Learning approaches as part of the planned project development.
- Support early intervention through data-driven insights.

##  Dataset Description

The dataset used in the current implementation contains:

- **Total Records:** 2,800
- **Total Columns:** 11
- **Predictor Variables:** 9
- **Target Variable:** Student Risk Category
- **Risk Categories:** Low, Medium, and High

The dataset is used to analyze student-related characteristics and classify their potential risk category.

##  Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning and model evaluation |
| LightGBM | Gradient boosting model |
| Jupyter Notebook | Development and experimentation |

##  Project Workflow

1. **Data Collection:** Load the student dataset.
2. **Data Verification:** Check missing values, duplicate records, and dataset structure.
3. **Exploratory Data Analysis:** Analyze data distributions, correlations, and relationships.
4. **Feature Engineering:** Prepare and transform relevant features.
5. **Data Preprocessing:** Apply suitable preprocessing techniques.
6. **Model Development:** Train and evaluate the implemented Machine Learning models.
7. **Model Evaluation:** Compare model performance using cross-validation and test-set metrics.
8. **Prediction:** Demonstrate student risk classification using the trained models.

##  Models and Implementation Status

The project follows a broader roadmap involving Machine Learning and Deep Learning approaches.

### Currently Implemented Models

- Random Forest Classifier
- LightGBM Classifier

The current notebook includes data preprocessing, feature engineering, five-fold cross-validation, model evaluation, confusion matrices, ROC curves, permutation feature importance, and a sample prediction demonstration.

### Planned Models and Enhancements

The following components are part of the future development roadmap and are not yet implemented in the current codebase:

- XGBoost
- Artificial Neural Network (ANN/MLP)
- TabNet
- Tabular ResNet
- Hyperparameter optimization using Optuna
- Model explainability using SHAP
- Probability calibration
- Fairness evaluation
- Interactive prediction dashboard

##  Current Model Performance

The following results were obtained from the current notebook implementation:

| Evaluation Metric | Random Forest | LightGBM |
|---|---:|---:|
| Cross-Validation Accuracy | 45.22% | 39.02% |
| Cross-Validation Macro-F1 | 0.2930 | 0.3277 |
| Test Accuracy | 46.10% | 39.29% |
| Test Macro-F1 | 0.2956 | 0.3476 |
| High-Risk Recall | 5.88% | 19.33% |
| ROC-AUC | 0.5049 | 0.5129 |

**Observation:** LightGBM achieved a higher Macro-F1 score and High-Risk Recall, while Random Forest achieved higher accuracy. The current results indicate that model performance requires further improvement, particularly in identifying high-risk students.

##  Repository Structure

```text
Student-Dropout-Risk-Prediction/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── RF_LGBM_Implementation.ipynb
│
├── data/
│   └── README.md
│
└── report/
    └── Project_Report.pdf
```

##  Future Scope

The project will be further extended by implementing additional Machine Learning and Deep Learning models, optimizing model performance, incorporating explainability techniques, and developing an interactive dashboard.

The long-term objective is to develop a reliable, interpretable, and human-centered student risk prediction system that can assist educational institutions in identifying students who may require additional academic support.

##  Project Status

**Current Stage:** Initial Machine Learning Implementation

Random Forest and LightGBM have been implemented and evaluated. The remaining models and advanced enhancements are planned for future development.

The system is intended as a decision-support tool for educators and not as an automated mechanism for making decisions about students.

##  Author

**Anjali Padhi**

B.Tech – Computer Science and Engineering (AI & ML)  
Siksha 'O' Anusandhan University
