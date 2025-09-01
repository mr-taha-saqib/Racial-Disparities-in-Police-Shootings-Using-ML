# Predicting Racial Disparities in Police Shootings Using Machine Learning

## 📌 Project Overview
This project applies machine learning to analyze police shooting incidents in the United States, focusing on racial disparities.  
We trained two models — **Logistic Regression** and **Random Forest** — to predict whether a person involved in a police shooting was **Black**.  

The target variable:
- `is_black` → 1 = Black, 0 = non-Black  

Independent variables used for prediction include:
- Threat type  
- Flee status  
- Armed status  
- Mental illness involvement  
- Body camera usage  
- State  
- Gender  
- Age  

---

## ⚖️ Handling Class Imbalance
The dataset was **imbalanced**:
- 27.13% cases → Black  
- 72.86% cases → non-Black  

To address this, we applied **SMOTE (Synthetic Minority Over-sampling Technique)** to balance the dataset and ensure fair model learning.  

---

## 🤖 Models and Performance

### Logistic Regression
- Accuracy: **75.47%**  
- Precision: **75.42%**  
- Recall: **75.56%**  
- F1 Score: **75.49%**  

### Random Forest
- Accuracy: **78.58%**  
- Precision: **78.89%**  
- Recall: **78.04%**  
- F1 Score: **78.46%**  

✅ The **Random Forest model** outperformed Logistic Regression, showing higher accuracy and predictive power.  

---

## 🔎 Insights
Our analysis of model predictions highlighted patterns based on:
- Threat type  
- Flee status  
- Armed status  
- Mental illness involvement  
- Body camera usage  

These insights help identify **factors contributing to fatal police shootings** and highlight racial disparities in law enforcement outcomes.  

---

## 🚀 Conclusion
- Random Forest proved to be more effective than Logistic Regression.  
- SMOTE improved fairness by addressing dataset imbalance.  
- The study provides **data-driven insights** into the role of race and contextual factors in fatal police shootings.  

---
