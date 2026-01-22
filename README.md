# 🚗 Car Price Prediction – Machine Learning Project

## 📌 Project Overview
This project demonstrates the **end-to-end Machine Learning workflow** by building and evaluating predictive models to estimate **car prices** based on various features such as year, mileage, engine size, fuel type, transmission, and ownership details.

The project was completed as part of a **Machine Learning – Model Building & Evaluation** assignment and focuses on **data preprocessing, exploratory data analysis (EDA), model training, and performance comparison**.

---

## 🎯 Objective
- Apply fundamental machine learning concepts
- Perform data preprocessing and EDA
- Build multiple regression models
- Evaluate and compare model performance
- Identify the best-performing model

---

## 📂 Dataset
- **Source:** Kaggle (Public Dataset)
- **Type:** Regression
- **Target Variable:** `Price`
- **Features Include:**
  - Year
  - Mileage
  - Engine Size
  - Fuel Type
  - Transmission
  - Number of Doors
  - Owner Count

✔ The dataset contains **no missing values**.

---

## ⚙️ Technologies & Libraries Used
- **Python**
- **Pandas** – Data handling
- **NumPy** – Numerical operations
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Model building & evaluation

---

## 🧹 Data Preprocessing
- Verified data quality (no missing values)
- Encoded categorical variables using **LabelEncoder**
- Scaled numerical features using **StandardScaler**
- Performed outlier detection using boxplots

---

## 📊 Exploratory Data Analysis (EDA)
- Histograms for numerical feature distribution
- Count plots for categorical features
- Boxplots for outlier detection
- Correlation heatmap to understand feature relationships

**Key Insights:**
- Car price increases with newer manufacturing years
- Mileage shows a strong negative correlation with price
- Engine size has a moderate positive influence on price

---

## 🤖 Models Implemented
The following regression models were trained and evaluated:

1. **Linear Regression**
2. **Decision Tree Regressor**
3. **Random Forest Regressor**

Dataset split:
- **80% Training**
- **20% Testing**
- `random_state = 42` used for reproducibility

---

## 📈 Model Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### 🔍 Results Summary

| Model | Performance |
|------|------------|
| Linear Regression | Baseline |
| Decision Tree Regressor | Improved |
| Random Forest Regressor | **Best Performance** |

✅ **Random Forest Regressor achieved the highest R² score and lowest error values**, making it the most effective model for this dataset.

---

## 🏆 Conclusion
- The project successfully demonstrates a complete machine learning pipeline.
- Ensemble models outperform simpler models for complex, non-linear data.
- Proper preprocessing and EDA significantly improve model performance.

---
 ## 💡 Author ##

👤  Aron C Sebastian   
📧 aroncharanghat@gmail.com    
🔗 [LinkedIn](https://www.linkedin.com/in/aroncsebastian)    

