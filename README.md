# 🏡 Airbnb Guest Satisfaction Prediction using Machine Learning

This project applies **machine learning regression models** to predict Airbnb guest satisfaction ratings based on listing features such as price, host behaviour, and property characteristics.

---

## 📌 Project Overview

The goal of this project is to analyse Airbnb listings and build models that can estimate **guest satisfaction (review_scores_rating)** before a booking occurs.

The dataset contains **45,000+ Airbnb listings in Los Angeles**, including:
- Host attributes  
- Property details  
- Pricing information  
- Review scores  

This is a **regression problem**, where the target variable is a continuous rating (0–5 scale).

---

## 🎯 Problem Statement

> Which listing features are most associated with higher guest satisfaction, and can a machine learning model reliably predict review scores?

---

## 🛠️ Tech Stack

- Python 🐍  
- Pandas & NumPy  
- Scikit-learn  
- Matplotlib  
- Google Colab  

---

## 📊 Data Preprocessing

Significant data cleaning and transformation steps were performed:

### ✔ Data Cleaning
- Removed irrelevant columns (ID, location, amenities)  
- Converted price from string to numeric  
- Converted percentage columns to proportions  
- Converted date columns to datetime  

### ✔ Handling Missing Values
- Median imputation for numerical features  
- Mode imputation for categorical features  
- Removed rows with missing target values  

### ✔ Feature Engineering
- `host_tenure_days` → host experience duration  
- `price_per_person` → value-for-money indicator  

### ✔ Encoding
- One-hot encoding applied to categorical variables  
- Final dataset contained **100+ features**

---

## 📈 Exploratory Insights

- 📊 Ratings are highly skewed (most between **4.5–5.0**)  
- 💸 Price has **no strong relationship** with ratings  
- 📉 Limited variation in target makes prediction challenging  

---

## 🤖 Models Used

### Baseline Models
- Linear Regression  
- Random Forest Regressor  

### Optimised Models
- Ridge Regression (tuned Linear model)  
- Random Forest (hyperparameter tuned using GridSearchCV)  

---

## 📉 Model Evaluation

Models were evaluated using:

- MAE (Mean Absolute Error)  
- MSE (Mean Squared Error)  
- RMSE  
- R² Score  
- MAPE (%)  

### 🏆 Best Model

👉 **Optimised Random Forest performed best**

- Lowest error (MAE, RMSE, MAPE)  
- Highest R² score  
- Captured non-linear relationships effectively  

---

## 📊 Key Findings

- 🎯 Guest satisfaction is influenced by **multiple interacting factors**  
- 📉 Price alone is NOT a strong predictor  
- 📊 Ratings are highly concentrated → difficult to predict precisely  
- 🌳 Tree-based models outperform linear models  

---

## 📁 Project Structure
project/
│
├── notebook/ # Jupyter Notebook (full analysis)
├── data/ # Dataset (if included)
├── report/ # Coursework report (PDF)

---

## 🚀 Future Improvements

- Apply advanced models (SVR, KNN, Neural Networks)  
- Improve feature selection  
- Handle skewed target distribution  
- Add location-based features  
- Use cross-validation for stability  

