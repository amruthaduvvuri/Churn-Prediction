# 📊 Customer Churn Prediction 

## 🚀 Overview
This project focuses on predicting customer churn using machine learning techniques. The goal is to identify customers likely to leave the service and enable proactive retention strategies.

---

## 📁 Dataset
- Customer demographic and behavioral data
- Features include:
  - Tenure
  - Monthly Charges
  - Contract Type
  - Payment Method
  - Usage patterns

---

## ⚙️ Feature Engineering
Engineered domain-specific features to improve model performance:
- Tenure segmentation (New / Mid-term / Long-term)
- Usage intensity (TotalCharges / tenure)
- Interaction features (MonthlyCharges × tenure)
- Payment method encoding
- Handling class imbalance

---

## 🤖 Models Implemented
- Logistic Regression  
- Random Forest  
- Gradient Boosting (optional if you add later)

---

## 📊 Model Performance

### 🔹 Logistic Regression
- Accuracy: **79%**
- Recall (Churned users): **45%**
- F1-score (Churned users): **0.54**

### 🔹 Random Forest
- Accuracy: **82%**
- Recall (Churned users): **56%**
- F1-score (Churned users): **0.62**

---

## 📈 Key Insights
- Ensemble models (Random Forest) significantly improved churn detection compared to Logistic Regression  
- Recall for churned users improved from **45% → 56%**, enabling better identification of at-risk customers  
- Feature engineering (tenure + usage interactions) helped capture behavioral patterns driving churn  

---

## 🧠 Business Impact
- Improved identification of high-risk customers  
- Enables targeted retention strategies  
- Helps reduce customer acquisition costs by focusing on retention  

---

## 🛠️ Tech Stack
- Python (Pandas, NumPy)
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook

---

## 🚀 Future Improvements
- Implement XGBoost / LightGBM for higher performance  
- Hyperparameter tuning  
- Deploy model using Streamlit for real-time predictions  

---

## 📌 Conclusion
This project demonstrates how machine learning and feature engineering can be leveraged to solve real-world business problems like customer churn, with a strong focus on model evaluation and business impact.
