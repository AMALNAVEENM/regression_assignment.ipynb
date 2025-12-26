# regression_assignment.ipynb
# California Housing Price Prediction – Regression Assignment

This repository contains a Jupyter Notebook implementation of a supervised regression task using the **California Housing dataset** from `scikit-learn`. The goal is to predict median house values based on socio-economic and geographic features, while comparing the performance of five regression algorithms.

## 📌 Assignment Requirements Covered

- **Loading & Preprocessing**: Dataset loading, missing value check, feature scaling  
- **Model Implementation**:  
  - Linear Regression  
  - Decision Tree Regressor  
  - Random Forest Regressor  
  - Gradient Boosting Regressor  
  - Support Vector Regressor (SVR)  
- **Model Evaluation**: MSE, MAE, and R² metrics for all models  
-  **Model Comparison**: Justification of best/worst performing algorithms  
- **Well-documented Jupyter Notebook** with clear explanations
Model
MSE
MAE
R²
Gradient Boosting
0.285
0.396
0.765
Random Forest
0.320
0.427
0.737
Linear Regression
0.543
0.573
0.553
Decision Tree
0.619
0.598
0.491
SVR
0.872
0.722
0.278
Best Model: Gradient Boosting Regressor (highest R², lowest error)
Worst Model: SVR (struggles with scale and complexity of the dataset)
