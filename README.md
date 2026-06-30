# Exploratory Data Analysis: Heart Disease Prediction

Exploratory data analysis and classification model to predict the presence of heart disease based on clinical variables, using the UCI Heart Disease dataset.

## Context

This project was developed as a group assignment for a Data Mining course. My participation spanned the entire pipeline: from data loading and cleaning, through exploratory analysis and feature selection, to model training and evaluation.

## Objective

Explore the relationships between clinical variables (age, chest pain type, gender, etc.) and the presence of heart disease, and build a classification model capable of predicting it.

## Technologies and Libraries

- **Python**
- `pandas`, `numpy` — data manipulation
- `seaborn`, `matplotlib` — visualization
- `scikit-learn` — modeling and metrics

## Pipeline / Process

1. **Data Loading and Initial Exploration**
   - Review of data types and null values.
2. **Exploratory Data Analysis (EDA)**
   - Distribution of the target variable (healthy / diseased).
   - Relationship between chest pain type and heart disease.
   - Gender distribution.
   - Age distribution.
3. **Data Preparation**
   - Categorical variable encoding (`one-hot encoding`).
   - Correlation analysis and removal of highly correlated variables (threshold > 0.7) to reduce redundancy.
4. **Modeling**
   - Data split into training (80%) and testing (20%) sets.
   - Training a `RandomForestClassifier`.
5. **Evaluation**
   - Confusion matrix.
   - Classification report (precision, recall, F1-score).
   - Accuracy.

## Results

The model successfully classified most cases for both classes (healthy / diseased), showing a good balance between precision and recall. This indicates that the model is robust both in correctly identifying positive cases and avoiding false positives.

> Detailed metrics and full visualizations are available in the notebook.

## Repository Structure

```
exploratory-data-analysis/
│
├── heart_disease_eda.ipynb   # Notebook with the complete analysis
└── README.md                 # This file
```

## How to Run

```bash
pip install pandas numpy seaborn matplotlib scikit-learn
jupyter notebook heart_disease_eda.ipynb
```

## Authorship

Project developed as a team for the Data Mining course. I participated in all stages of the process: data exploration, cleaning, feature selection, and modeling.
