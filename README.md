# Predicting House Prices with Linear Regression

## Project Objective
The goal of this project is to build a predictive model using **linear regression** to estimate house prices based on various features. This project provides hands-on experience in implementing, evaluating, and interpreting a predictive model.

## Dataset
The dataset contains house features and their corresponding prices.  
**Source:** [Kaggle Housing Price Dataset](https://www.kaggle.com/code/ashydv/housing-price-prediction-linear-regression/input)  

**Columns:**
- `price` (target)
- `area`, `bedrooms`, `bathrooms`, `stories`, `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `parking`, `prefarea`, `furnishingstatus`


## Steps Performed

1. **Data Loading & Exploration**
   - Loaded CSV dataset in Google Colab
   - Checked for missing values, data types, and basic statistics

2. **Data Cleaning & Preprocessing**
   - Converted binary `yes/no` columns to 1/0
   - One-hot encoded `furnishingstatus`
   - Ensured all columns were numerical for linear regression

3. **Feature Selection & Data Splitting**
   - Features (`X`) = all columns except `price`
   - Target (`y`) = `price`
   - Split data into training (80%) and testing (20%) sets

4. **Model Training & Evaluation**
   - Trained a **Linear Regression** model using Scikit-Learn
   - Evaluated performance using **Mean Squared Error (MSE)** and **R-squared**
   - Visualized **predicted vs actual prices**

5. **Feature Analysis**
   - Checked model coefficients to determine the most influential features


## Insights

- **High Impact Features:** `area`, `bedrooms`, `bathrooms`, `stories`, `furnishingstatus`
- **Moderate/Low Impact Features:** `guestroom`, `hotwaterheating`, `airconditioning`
- Most predictions were close to actual prices; some outliers exist due to extreme values.


## Recommendations

- **Data Improvements:** Include `location`, `year_built`, or proximity to amenities. Remove outliers or apply log transformation for skewed prices.  
- **Model Enhancements:** Try Ridge/Lasso regression or non-linear models like Random Forest for better accuracy.  
- **Business Insights:** Increasing area, bathrooms/bedrooms, or offering fully furnished homes can boost property value.


## Tools Used
- **Programming Language:** Python  
- **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib  
- **Platform:** Google Colab  


## Outcome
A linear regression model that predicts house prices reasonably well based on input features, provides insights into influential factors affecting pricing, and offers actionable recommendations for property valuation.

