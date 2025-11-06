# 💳 Bank Customer Churn Prediction  
> **Predicting which bank customers are likely to leave — using data science & machine learning.**

![Churn Overview Graph](link_to_your_graph_image.png)
<p align="center"><i>📊 Visualizing churn patterns to uncover customer behavior insights.</i></p>

---

## 🏷️ Project Highlights  

🌟 **Goal:** Identify customers who are likely to leave (churn) based on historical data.  
🏦 **Domain:** Banking / Customer Analytics  
🧠 **Tech Stack:** Python · Scikit-learn · Pandas · Matplotlib · Seaborn · Machine Learning  
📈 **Outcome:** Predictive model with actionable business insights  

---

## 🎯 Business Objective  

Customer churn poses a significant threat to a bank’s revenue and brand loyalty.  
This project aims to **predict churn probability** using past customer data, so that the bank can:
- Detect early warning signals ⚠️  
- Prioritize retention campaigns 🎁  
- Reduce acquisition costs 💰  

> "Retaining existing customers is 5× cheaper than acquiring new ones."

---

## 📊 Dataset Description  

| Feature | Description |
|----------|-------------|
| **CreditScore** | Customer credit score |
| **Age** | Age of the customer |
| **Tenure** | Years the customer has been with the bank |
| **Balance** | Account balance |
| **NumOfProducts** | Number of bank products used |
| **HasCrCard** | 1 = Yes, 0 = No |
| **IsActiveMember** | 1 = Active, 0 = Inactive |
| **EstimatedSalary** | Approximate annual salary |
| **Geography** | Country (France, Spain, Germany) |
| **Gender** | Male / Female |
| **Exited** | Target variable (1 = Churned, 0 = Stayed) |

---

## 🧭 Exploratory Data Analysis (EDA)  

📌 Key insights from visualization:
- Older and inactive customers tend to churn more.  
- Customers with **low balance** and **fewer products** have higher churn rates.  
- Geography and activity level are strong predictors.  

<p align="center">
  <img src="link_to_your_graph_image2.png" width="75%">
  <br>
  <i>Heatmap showing correlation between key churn features.</i>
</p>

---

## 🧰 Methodology  

| Step | Description |
|------|--------------|
| 🔹 **Data Cleaning** | Remove nulls, encode categorical variables |
| 🔹 **Feature Engineering** | Scaling, balancing (SMOTE), and correlation checks |
| 🔹 **Model Training** | Logistic Regression · Random Forest · XGBoost |
| 🔹 **Model Evaluation** | Confusion Matrix · ROC Curve · Accuracy · F1 Score |
| 🔹 **Interpretation** | Analyze feature importance for business action |

---

## 🧠 Machine Learning Models  

| Model | Accuracy | ROC-AUC | Remarks |
|--------|-----------|---------|----------|
| Logistic Regression | 81% | 0.84 | Good baseline |
| Random Forest | 86% | 0.89 | Balanced performance |
| XGBoost | **89%** | **0.91** | Best performing model 🎯 |

> The **XGBoost model** provides the most reliable prediction while minimizing false negatives.

---

## 💡 Insights & Business Impact  

- **Inactive customers** with medium-to-high balance are 3× more likely to churn.  
- **Age group 35–45** shows maximum churn probability.  
- Focusing on **engagement programs** for dormant users can reduce churn by ~20%.  

<p align="center">
  <img src="link_to_your_graph_image3.png" width="80%">
  <br>
  <i>Customer segmentation based on churn risk levels.</i>
</p>

---

## 🚀 How to Run  

1. **Clone this repository**
   ```bash
   git clone https://github.com/nikitasingh4/Bank-Customer-Churn-Prediction.git
   cd Bank-Customer-Churn-Prediction
2.Install dependencies

 pip install -r requirements.txt


3.Open Jupyter Notebook

jupyter notebook "Customer Churn Prediction.ipynb"
