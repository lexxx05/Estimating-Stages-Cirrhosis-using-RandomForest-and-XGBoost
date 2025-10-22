# Estimating Cirrhosis Stages Through RandomForest and XGBoost

## Project Description
This project focuses on comparing Random Forest and XGBoost models to estimate the stages of cirrhosis disease based on clinical and biochemical attributes. Through a structured Exploratory Data Analysis (EDA) and model evaluation, the project identifies which algorithm performs better for this medical classification task.

---

## Objective
- Identify correlations between input variables and cirrhosis stages using EDA.  
- Build predictive models using **Random Forest** and **XGBoost**.  
- Compare model performances based on accuracy metrics and interpretability.

---

## Dataset Information
- Total observations: **418**  
- Total features: **17 columns** (16 independent variables and 1 target variable: *Stage*)  
- Unique identifier: **ID**  
- Data types: combination of numerical (integer, float) and categorical (object).  
- Missing values detected in both numerical and categorical variables.  
- One highly incomplete feature (*Cholesterol*, 80.86% missing) removed to improve data quality.  
- Six missing target values (Stage) excluded from training.

---

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Inspected dataset structure and variable composition.  
- Identified columns with missing values and outliers.  
- Detected 6 numerical and 3 categorical variables containing missing data.  
- Dropped *Cholesterol* due to excessive missing percentage (>80%).  
- Conducted distribution and correlation analysis between predictors and cirrhosis stages.

### 2. Preprocessing
- Imputed missing values appropriately based on variable types.  
- Encoded categorical variables for model compatibility.  
- Split dataset into **training** and **testing** sets.  
- Standardized or normalized numeric features to support tree-based model fairness.  

### 3. Modeling
**Model 1 – Random Forest:**  
- Ensemble-based classifier using bootstrap aggregation (bagging).  
- Optimized with key hyperparameters such as `n_estimators`, `max_depth`, and `min_samples_split`.

**Model 2 – XGBoost:**  
- Gradient boosting model with optimized decision trees.  
- Tuned using parameters like `learning_rate`, `n_estimators`, and `max_depth` for better generalization.

Both models were trained and evaluated using accuracy scores to measure classification performance.

### 4. Model Comparison
- Evaluated both models on the same test dataset.  
- Compared overall accuracy and examined confusion matrix patterns.  
- Analyzed feature importance to understand which predictors most influenced stage classification.

---

## Results and Findings
- Both models achieved competitive accuracy, but **XGBoost** showed slightly better performance and generalization.  
- Random Forest provided more stable but less sharply tuned results.  
- Feature importance analysis revealed that **bilirubin, prothrombin, albumin,** and **SGOT** were among the strongest predictors.  
- The removal of highly incomplete features (like *Cholesterol*) improved overall model reliability.

---

## Conclusion
This project demonstrates how ensemble learning methods, particularly Random Forest and XGBoost, can effectively classify medical data such as cirrhosis stages. The comparison highlights that while both models perform well, XGBoost achieves superior accuracy due to its gradient boosting mechanism and fine-tuned learning process.
