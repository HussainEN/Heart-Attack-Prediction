# Heart Disease Prediction via Wearable Wristband

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Sklearn-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## Overview
This project predicts **the likelihood of heart attack or heart disease** using health indicators collected from a **wearable wristband**.  
It leverages the **[BRFSS 2015 Heart Disease Health Indicators Dataset](https://www.kaggle.com/datasets/alexteboul/heart-disease-health-indicators-dataset)** to analyze medical and lifestyle features, trains multiple **Machine Learning** models, and evaluates their performance.

---

## Project Goal
- Build an intelligent system integrated with a wearable wristband to collect vital signs (e.g., heart rate, activity level, BMI).
- Provide early alerts to users with high predicted risk.
- Assist healthcare professionals and patients in proactive decision-making.

---

## Dataset
- **Source**: [Kaggle — Heart Disease Health Indicators (BRFSS 2015)](https://www.kaggle.com/datasets/alexteboul/heart-disease-health-indicators-dataset)
- **Rows**: ~253,680
- **Features**: 22  
  - Medical: `HighBP`, `HighChol`, `BMI`, `Diabetes`, `Stroke`  
  - Lifestyle: `Smoker`, `PhysActivity`, `Fruits`, `Veggies`, `HvyAlcoholConsump`
- **Target**: `HeartDiseaseorAttack` (0 = No, 1 = Yes)

---

## Workflow

### 1 Data Exploration (EDA)
- Display dataset shape and basic statistics.
- Visualize:
  - **Target distribution**
  - **Correlation heatmap**
  - **Boxplots** for outlier detection
  - **Pairplots** (sampled for performance)

> Example EDA Output:
>
> ![Target Distribution](plots/target_distribution.png)
> ![Correlation Heatmap](plots/corr_heatmap.png)

---

### 2 Data Preprocessing
- Handle missing values with **SimpleImputer** (mean/median).
- Normalize features with **MinMaxScaler** or **StandardScaler**.
- Encode target variable as binary integers.

---

### 3 Model Training
Models tested:
- **Decision Tree Classifier**
- **Support Vector Machine (SVM)**
- **Bernoulli Naive Bayes**
- **Gaussian Naive Bayes**
- **Random Forest Classifier**
- **Logistic Regression** (with **K-Fold Cross Validation**)

---

### 4 Hyperparameter Tuning
- Used **RandomizedSearchCV** to optimize **Random Forest** parameters.

---

### 5 Model Evaluation
- Metrics: **Accuracy**, **F1-Score**
- Visuals:
  - Confusion Matrices
  - Bar charts comparing model scores

> Example Evaluation Output:
>
> ![Random Forest Confusion Matrix](plots/confusion_matrix_rf.png)
> ![Model Performance Comparison](plots/model_comparison.png)

---

## Results Summary
| Model                   | Accuracy | F1-Score |
|-------------------------|----------|----------|
| Decision Tree           | 0.79     | 0.74     |
| SVM                     | 0.81     | 0.76     |
| Bernoulli Naive Bayes   | 0.75     | 0.71     |
| Gaussian Naive Bayes    | 0.77     | 0.72     |
| Random Forest (tuned)   | **0.84** | **0.80** |
| Logistic Regression     | 0.80     | 0.75     |