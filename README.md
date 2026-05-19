# CSC44112 Part 2: Breast Cancer Machine Learning Report

## Project Title
Predicting Breast Cancer Diagnosis Using Machine Learning: A Comparative Data Science Study

## Module
CSC-44112 Advanced Applications of AI and ML  
Assessment Part 2: Technical Data Science Report  
Keele University  
MSc Artificial Intelligence and Data Science

## Student ID
25032989

## Project Overview
This repository contains the practical code, outputs and final report for the CSC-44112 Assessment Part 2 Technical Data Science Report.

The project uses the Breast Cancer Wisconsin Diagnostic Dataset to build and evaluate machine learning models for classifying breast cancer tumours as malignant or benign. The work follows a full data science workflow, including dataset loading, exploratory data analysis, preprocessing, model training, hyperparameter tuning, evaluation and interpretation.

## Research Question
How accurately can machine learning models classify breast cancer tumours as benign or malignant using diagnostic cell-feature measurements, and which model provides the best balance between predictive performance and interpretability?

## Dataset
The dataset used is the Breast Cancer Wisconsin Diagnostic Dataset, accessed through:

`sklearn.datasets.load_breast_cancer`

The dataset contains:
- 569 samples
- 30 numerical diagnostic features
- 2 target classes: malignant and benign

## Data Science Workflow
The notebook includes the following stages:

1. Project setup and library imports
2. Dataset loading
3. Exploratory Data Analysis
4. Missing values and duplicate checks
5. Feature distributions and correlation analysis
6. Train/test split and preprocessing
7. Model development
8. Hyperparameter tuning
9. Model evaluation
10. Model interpretation
11. Saved figures and tables for the report

## Models Used
The following supervised machine learning models were trained and compared:

- Logistic Regression
- Random Forest
- Support Vector Machine
- Multi-Layer Perceptron Neural Network
- Tuned Random Forest
- Tuned SVM

## Final Selected Model
The final selected model was **Tuned SVM**.

Key results for Tuned SVM:

| Metric | Score |
|---|---:|
| Accuracy | 0.9825 |
| Malignant Precision | 0.9762 |
| Malignant Recall | 0.9762 |
| Malignant F1-score | 0.9762 |
| ROC-AUC | 0.9977 |

The Tuned SVM was selected because it achieved the highest ROC-AUC while also matching the strongest models for malignant precision, recall and F1-score.

## Repository Contents

| File/Folder | Description |
|---|---|
| `CSC44112_Part2_Breast_Cancer_ML_Notebook.ipynb` | Main Jupyter notebook containing the full practical workflow |
| `final_submission/25032989_Part2.pdf` | Final technical report PDF |
| `report_outputs/figures` | Saved visual outputs used in the report |
| `report_outputs/tables` | Saved CSV tables generated from the notebook |
| `README.md` | Repository overview |

## Key Outputs
The `report_outputs/figures` folder includes:

- Class distribution chart
- Correlation heatmap
- Feature distribution plots
- Boxplots
- Confusion matrices
- ROC curve comparison
- Random Forest feature importance chart
- Logistic Regression coefficient chart

The `report_outputs/tables` folder includes:

- Dataset summary
- Missing values summary
- Class distribution table
- Train/test split summary
- Baseline model results
- Cross-validation results
- Tuned model results
- Final model comparison
- Feature importance tables

## Tools and Libraries
This project was completed using:

- Python
- Jupyter Notebook / VS Code
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Notes
The model is presented as a data science classification study and should be treated as decision-support analysis only. It is not intended to replace clinical judgement or professional medical diagnosis.
