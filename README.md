# Flight Price Prediction using XGBoost

## Project Overview
This project predicts flight ticket prices using Machine Learning. It includes data preprocessing, feature engineering, outlier handling, hyperparameter tuning, and model evaluation using the XGBoost Regressor.

---

## Dataset
The dataset contains **300,153 flight records** with the following features:

- Airline
- Source City
- Departure Time
- Stops
- Arrival Time
- Destination City
- Class
- Duration
- Days Left
- Price (Target)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

---

## Project Workflow

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Correlation Analysis
5. Train-Test Split
6. Outlier Detection using Z-Score
7. Skewness Analysis
8. One-Hot Encoding
9. Feature Scaling
10. Hyperparameter Tuning using RandomizedSearchCV
11. Model Training with XGBoost
12. Model Evaluation
13. Feature Importance Analysis

---

## Model Performance

- **Training Score (R²):** 0.9983
- **Testing Score (R²):** 0.9881

The model achieves excellent prediction accuracy while maintaining good generalization.

---

## Key Insights

- Business class is the most influential feature for predicting ticket prices.
- Flight duration also contributes significantly.
- Outlier removal and preprocessing improved model performance.

## 📧 Author

**Karthi Obli**

If you found this project useful, feel free to ⭐ the repository.
