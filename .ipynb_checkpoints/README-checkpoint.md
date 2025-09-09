# Customer Churn Prediction

##  Project Overview
This project predicts customer churn using the **Telco Customer Churn dataset**.  
The goal is to identify customers likely to leave the service so that businesses can take proactive retention actions.

Three machine learning models were built and evaluated:
- Logistic Regression
- Decision Tree
- Random Forest (Tuned)

---

##  Project Structure
```
├── EDA.ipynb              # Exploratory Data Analysis    # Data preprocessing & feature engineering
├── Modelling.ipynb        # Model training and evaluation
├── Customer_Churn_Report.pdf # Project report with results & recommendations
└── README.md                 # Project documentation
```

---

## 🛠️ Tech Stack
- Python (Pandas, NumPy, Scikit-learn, Matplotlib/Seaborn)
- Jupyter Notebook
- ReportLab (for PDF generation)

---

##  Results Summary
| Model                  | Accuracy | F1 Score | MSE   | MAE   | R²    |
|-------------------------|----------|----------|-------|-------|-------|
| Logistic Regression     | 0.797    | 0.589    | 0.203 | 0.203 | -0.041|
| Decision Tree           | 0.730    | 0.505    | 0.270 | 0.270 | -0.383|
| Random Forest (Tuned)   | 0.798    | 0.574    | 0.202 | 0.202 | -0.034|

- Logistic Regression provided a strong baseline (~80% accuracy).  
- Decision Tree was weaker, likely due to overfitting.  
- Random Forest improved slightly but F1 score stayed close to Logistic Regression.  

---

##  Recommendations
- Use **Logistic Regression** or **Random Forest** for initial deployment.  
- Explore **XGBoost/LightGBM** and advanced feature engineering for improved results.  
- Focus on **F1 score** to better capture churn cases, as accuracy alone may be misleading.

---

##  Dataset
Telco Customer Churn dataset (available on Kaggle and IBM Sample Data).

---

##  Author
Project by **Samwel Nyangena**  
Data Analyst & AI/ML Developer (Nairobi, Kenya)

---
