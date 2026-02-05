# Eco Driving Behavior Prediction 🚗🌱

This project analyzes driving behavior data to predict an **Eco Driving Score** using machine learning models. The goal is to understand which driving factors contribute most to eco-friendly driving and to build regression models that can accurately predict the eco score.

---

## 📌 Dataset

- **Source**: Kaggle  
- **Dataset**: `eco-driving-behavior-dataset`  
- **Author**: sonalshinde123  
- **File Used**: `eco_driving_score.csv`

The dataset contains several driving behavior features and a target variable `eco_score` that represents the eco-friendliness of a driver's behavior.

---

## ⚙️ Technologies & Libraries

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- KaggleHub

---

## 📊 Exploratory Data Analysis (EDA)

EDA steps include:
- Checking data structure, statistics, and missing values
- Correlation heatmap between features
- Distribution analysis of `eco_score`
- Scatter plots to analyze relationships between features and eco score

---

## 🤖 Machine Learning Models

Two regression models are implemented and compared:

### 1. Linear Regression
- Features are standardized using `StandardScaler`
- Used as a baseline model

### 2. Random Forest Regressor
- Ensemble-based model
- Captures non-linear relationships
- Feature importance analysis is performed

---

## 📈 Evaluation Metrics

Model performance is evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

A comparison table is created to compare model performance based on R² score.

---

## 🔍 Feature Importance

Random Forest feature importance is visualized to identify:
- Which driving behaviors have the strongest impact on eco driving score
- Insights for eco-driving recommendations

---

## ▶️ How to Run

1. Clone the repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
