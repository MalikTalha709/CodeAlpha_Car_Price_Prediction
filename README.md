 🚗 Car Price Prediction using Machine Learning

This project aims to build a machine learning model that accurately predicts the **selling price of a car** based on various features such as model year, mileage, fuel type, transmission, and seller type.  
It was completed as part of a **Data Science Internship Project**.

---

## 📘 Project Overview

Predicting the selling price of a used car is an important business problem in the automobile industry.  
With accurate predictions, companies and sellers can set fair prices and buyers can make better purchasing decisions.

The goal of this project is to use **supervised machine learning regression models** to estimate car prices based on available data.

---

## 📂 Dataset

- **Name:** Car Price Dataset  
- **Source:** Provided by internship organization / Kaggle equivalent  
- **Target Variable:** `Selling_Price`
- **Features:**
  - `Car_Name` — name of the car  
  - `Year` — manufacturing year  
  - `Present_Price` — current ex-showroom price  
  - `Driven_kms` — kilometers driven  
  - `Fuel_Type` — Petrol / Diesel / CNG  
  - `Seller_Type` — Dealer / Individual  
  - `Transmission` — Manual / Automatic  
  - `Owner` — number of previous owners  

---

## 🧹 Data Preprocessing

Steps performed:
1. **Data Cleaning:** Removed duplicates and handled missing values  
2. **Feature Encoding:** Converted categorical variables using Label Encoding  
3. **Feature Scaling:** Used `StandardScaler` to normalize numeric columns  
4. **Train-Test Split:** 80% training, 20% testing  

---

## 📊 Exploratory Data Analysis (EDA)

Performed extensive EDA to understand relationships between features and car price:

- Correlation heatmap to find key influencing factors  
- Price distribution plot  
- Boxplots showing how `Fuel_Type`, `Transmission`, and `Seller_Type` affect price  
- Pairplots to visualize multi-variable relationships  

**Insights:**
- Newer cars generally have higher prices  
- Diesel cars are often more expensive than petrol ones  
- Dealer-sold cars tend to be priced higher  

---

## 🤖 Machine Learning Models Used

| Model | Type | R² Score |
|--------|------|----------|
| Linear Regression | Baseline |
| Random Forest Regressor | Ensemble |
| Gradient Boosting Regressor | Ensemble |
| XGBoost Regressor | Ensemble |

> The **SVR model** achieved the best performance with an R² score of **0.85** and the lowest MAE.

---

## 📈 Model Evaluation

Metrics used:
- **R² Score** — Measures how much variance in price is explained by model  
- **MAE (Mean Absolute Error)** — Average absolute error  
- **RMSE (Root Mean Squared Error)** — Penalizes large errors  

Visualization:
- Scatter Plot: Actual vs Predicted Prices  
- Residual Distribution Plot  

---

## 💾 Model Saving

The best-performing model was saved using `pickle` for future use:
```python
import pickle
pickle.dump(best_model, "car_price_model.pkl")
⚙️ Technologies Used
Python 🐍

Pandas, NumPy

Scikit-learn

Matplotlib, Seaborn

XGBoost

Jupyter Notebook

🚀 How to Run the Project
Clone or download the repository

Install dependencies:

bash
Copy code
pip install -r requirements.txt
Open the notebook:

bash
Copy code
jupyter notebook Car_price_prediction.ipynb
Run all cells sequentially

View model evaluation results and graphs

🧠 Future Improvements
Add feature importance visualization

Deploy the model using Streamlit or Flask

Integrate real-time car data APIs

👨‍💻 Author
Malik Talha
Data Science Intern | Machine Learning
📧 Email: [maliktalha1515@gmail.com]
📍 Location: Pakistan

🏁 Conclusion
This project demonstrates how machine learning regression techniques can be used to accurately predict car prices based on key factors.
It also highlights the importance of EDA, feature preprocessing, and model evaluation in building a robust prediction system.

