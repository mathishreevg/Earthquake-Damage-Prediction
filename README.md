# Earthquake Damage Prediction

## Project Overview
A Machine Learning project that analyzes building characteristics and predicts the level of building damage caused by earthquakes.

## Problem Statement
To develop a predictive model that classifies earthquake-induced building damage into three categories based on geographical and structural building information.

## Objectives
- Perform Exploratory Data Analysis (EDA).
- Identify important building and geographical features.
- Develop and evaluate Machine Learning classification models.
- Predict building damage grades.
- Provide recommendations for reducing severe building damage.

## Dataset
- Training records: 260,601
- Original feature columns: 39
- Target variable: `damage_grade`

**Damage categories:**
- Grade 1: Low damage
- Grade 2: Medium damage
- Grade 3: Almost complete destruction

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Models
1. Decision Tree Classifier
2. Random Forest Classifier
3. Random Forest with GridSearchCV

## Model Performance

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Decision Tree | 65.90% | 0.6100 |
| Random Forest | **71.70%** | **0.6584** |
| Tuned Random Forest | 70.04% | 0.6209 |

**Best performing model:** Random Forest Baseline

**ROC-AUC:** 0.8435 (Macro OvR)

## Key Findings
- Geographical features showed high predictive importance.
- Building age and construction materials contributed to predictions.
- Random Forest performed better than Decision Tree.
- Grade 1 and Grade 3 predictions require further improvement.

## Project Structure
- `EquakeDamagePred_proj_completed.ipynb`: Complete project notebook.

## Model Evaluation

### Model Performance Comparison

![Model Performance](model_performance_comparison.png) 

### Confusion Matrix

![Confusion Matrix](random_forest_confusion_matrix.png)
## Conclusion
The Random Forest model achieved 71.70% test accuracy and a macro ROC-AUC score of 0.8435. The project demonstrates how Machine Learning can support building damage assessment and earthquake risk analysis.
**Note:** Model predictions are intended to support risk assessment and should not replace professional structural engineering inspections.
