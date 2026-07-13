# Bike Sharing Demand Prediction using Linear Regression

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-blue?logo=pandas)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikit-learn)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## Project Overview
This project aims to predict the daily demand for shared bikes using historical data and environmental factors such as weather conditions, season, temperature, humidity, and working days.

The project follows a complete Machine Learning workflow, including data understanding, exploratory data analysis (EDA), data preparation, feature engineering, Linear Regression model building, model evaluation, multicollinearity analysis using VIF, statistical analysis using OLS, feature selection using RFE, and business insights.

The objective is not only to build an accurate prediction model but also to identify the key factors that significantly influence bike rental demand.

## Problem Statement
BoomBikes, a US-based bike-sharing service provider, experienced a significant decline in revenue during the COVID-19 pandemic. As the market begins to recover, the company aims to understand the key factors that influence the daily demand for shared bikes.

The objective of this project is to develop a Linear Regression model that predicts daily bike rental demand based on environmental, seasonal, and calendar-related variables. The analysis also focuses on identifying the most significant factors affecting bike demand and evaluating how well these variables explain the variation in daily rentals.

The insights generated from this analysis can help the company make data-driven decisions for fleet planning, resource allocation, and business growth.

## Project Objectives
- Understand the structure and characteristics of the dataset.
- Perform Exploratory Data Analysis (EDA) to identify patterns and relationships.
- Clean and prepare the data for machine learning.
- Apply feature engineering techniques to improve model performance.
- Build a Linear Regression model to predict bike rental demand.
- Evaluate the model using appropriate performance metrics.
- Identify the most significant variables affecting bike demand.
- Provide business insights based on the model results.

##  Dataset Information

| Attribute | Details |
|----------|---------|
| Dataset Name | Bike_Sharing_Dataset |    
| Dataset File | `day.csv` |
| Source | Kaggle(BoomBikes) |
| Total Records | 730 |
| Total Columns | 16  |
| Target Variable | `cnt` (Total Daily Bike Rentals) |

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Linear Regression
- Jupyter Notebook
- VS Code
- Git & GitHub

## Project Workflow

### 1. Data Understanding
- Loaded the bike sharing dataset and studied its structure.
- Analyzed features, data types, and target variable (`cnt`) to understand the problem.

### 2. Exploratory Data Analysis (EDA)
- Performed univariate and bivariate analysis to understand feature distributions and relationships.
- Used visualizations to identify patterns affecting bike demand.

### 3. Data Cleaning & Preparation
- Checked missing values and handled data inconsistencies.
- Converted categorical variables into numerical format using encoding techniques.

### 4. Feature Engineering
- Created dummy variables for categorical features.
- Selected and transformed features to make them suitable for model training.

### 5. Train-Test Split
- Split the dataset into training and testing sets.
- Used training data for model learning and testing data for performance evaluation.

### 6. Baseline Linear Regression Model
- Built an initial Linear Regression model using selected features.
- Established a baseline performance before optimization.

### 7. Model Evaluation
- Evaluated model performance using metrics such as:
  - R² Score
  - Adjusted R² Score
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)

### 8. Residual Analysis
- Analyzed residual distribution and residual vs predicted values.
- Checked whether assumptions of linear regression were satisfied.

### 9. VIF Analysis (Multicollinearity Check)
- Calculated Variance Inflation Factor (VIF) to identify highly correlated features.
- Removed features causing multicollinearity issues.

### 10. Final Linear Regression Model
- Built the optimized Linear Regression model after feature refinement.
- Compared performance with the baseline model.

### 11. OLS Statistical Analysis
- Used Ordinary Least Squares (OLS) summary to analyze:
  - Feature significance
  - p-values
  - Model statistics

### 12. RFE Feature Selection
- Applied Recursive Feature Elimination (RFE) to select the most important features.
- Improved model interpretability by reducing unnecessary variables.

### 13. Business Conclusions
- Identified important factors influencing bike demand.
- Derived insights that can help businesses improve demand forecasting and resource planning.


## Project Visualizations

### Correlation Heatmap

The correlation heatmap was used during Exploratory Data Analysis (EDA) to understand the relationships between numerical variables and identify highly correlated features.

![Correlation Heatmap](images/heatmap.png)

---

### Actual vs Predicted Values

This plot compares the actual bike rental demand with the values predicted by the Linear Regression model. The closer the points are to the reference line, the better the model's predictions.

![Actual vs Predicted](images/Actual_vs_predicted_values_plot.png)

---

### Residual Distribution

The residual distribution plot shows that the residuals are approximately normally distributed, indicating that the Linear Regression assumptions are reasonably satisfied.

![Residual Distribution](images/Residual_distribution_plot.png)

---

### Residuals vs Predicted Values

This plot is used to check for homoscedasticity. The residuals are randomly scattered around zero, suggesting that the model does not exhibit any major systematic pattern.

![Residuals vs Predicted](images/Residual_vs_predicted_values_plot.png)



## Model Performance

The final Linear Regression model was evaluated using different performance metrics:

| Metric | Score |
|--------|-------|
| R² Score | 0.862 |
| Adjusted R² Score | 0.829 |
| MAE | 524.49 |
| RMSE | 687.39 |

### Performance Interpretation

- The model explains approximately **86.2% of the variance** in bike demand.
- The Adjusted R² score of **82.9%** indicates that the model performs well even after considering the number of features.
- The MAE of **524.49** means that, on average, the model's predictions differ from actual bike demand by around 524 bikes.
- The RMSE of **687.39** represents the prediction error while giving higher importance to larger errors.


Variance Inflation Factor (VIF) was used to detect multicollinearity among independent variables. The highly correlated feature atemp was removed, which significantly reduced the VIF of temp and improved model stability.
### Key Changes After VIF Analysis

| Feature | Before VIF | After VIF |
|---------|------------|-----------|
| temp    |    214.87  |      7.05 |
| atemp   |    198.08  | Removed due to high correlation with temp|


## OLS Statistical Analysis

Ordinary Least Squares (OLS) analysis was performed to understand the statistical significance of independent variables and their impact on bike demand.

### Model Statistics

| Metric | Value |
|--------|-------|
| R-squared | 0.843 |
| Adjusted R-squared | 0.836 |
| F-statistic | 110.9 |
| Prob (F-statistic) | 4.62e-204 |

### Significant Features

Based on p-values (p < 0.05), the following features were statistically significant:

- `yr` → Bike demand increased over the years.
- `temp` → Higher temperature positively affects bike demand.
- `hum` → Higher humidity negatively affects demand.
- `windspeed` → Higher windspeed reduces bike usage.
- `season_Spring` → Shows a negative impact compared to the reference season.
- `season_Winter` → Positively influences demand.
- `weathersit_Light Rain/Snow` → Significantly decreases bike demand.
- `weathersit_Mist/Cloudy` → Reduces demand.
- `mnth_September` → Has a positive influence on demand.

### Interpretation

The OLS model confirms that weather conditions, temperature, seasonal variations, and yearly trends are important factors affecting bike demand.



## RFE Feature Selection

Recursive Feature Elimination (RFE) was applied to identify the most important features for predicting bike demand.

- RFE ranked features based on their contribution to the Linear Regression model.
- Features with **Rank 1** were considered the most important predictors.
- This helped improve model interpretability by identifying the variables that have the strongest influence on bike demand.

### Top Selected Features

The most important features identified by RFE were:

- `yr`
- `workingday`
- Seasonal features (`season_Spring`, `season_Winter`)
- Monthly features (`January`, `February`, `June`, `July`, `September`, `December`)
- Weather conditions (`weathersit_Light Rain/Snow`, `weathersit_Mist/Cloudy`)
- `weekday_Monday`


### Key Insight

RFE shows that bike demand is strongly influenced by:
- Yearly growth trends
- Working patterns
- Seasonal changes
- Monthly variations
- Weather conditions



## Business Conclusions
### Answers to Business Questions

### 1. Which variables are significant in predicting the demand for shared bikes?

Based on the Linear Regression model, OLS analysis, and feature selection techniques, the following insights were obtained:
### Factors Increasing Bike Demand

- **Year (`yr`)** has the strongest positive impact, indicating that bike demand has increased over time.
- **Temperature (`temp`)** positively affects bike rentals, as favorable weather encourages users to use shared bikes.
- Seasonal and monthly patterns influence demand, with features like `season_Winter`, `mnth_September`, `mnth_March`, and `mnth_May` showing positive contributions.

### Factors Decreasing Bike Demand

- **Bad weather conditions** (`weathersit_Light Rain/Snow`, `weathersit_Mist/Cloudy`) reduce bike demand significantly.
- **Humidity (`hum`)** negatively affects rentals as uncomfortable weather conditions discourage usage.
- **Windspeed (`windspeed`)** reduces demand due to lower riding comfort.
- Certain months such as `December`, `November`, and `July` show lower demand patterns.
- `season_Spring` shows a negative impact compared to the reference season.


### 2. How well do these variables describe the bike demands?
- **R² Score:** 0.862  
- **Adjusted R² Score:** 0.829  
- **RMSE:** 687.39  

The model explains approximately **86% of the variation in bike demand**, indicating that the selected features effectively capture important factors influencing rental demand.


### Business Recommendations

- The company can use demand predictions to optimize bike availability and resource allocation.
- Inventory and operational planning can be improved by considering seasonal trends and weather conditions.
- Additional bikes can be made available during periods with higher predicted demand.
- Weather-based demand forecasting can help reduce operational inefficiencies.


## Project Structure

```text
Bike-Sharing-Demand-Prediction/
│
├── Bike_Sharing_Dataset/
│   └── day.csv
│
├── images/
│   ├── Actual_vs_predicted_values_plot.png
│   ├── heatmap.png
│   ├── Residual_distribution_plot.png
│   └── Residual_vs_predicted_values_plot.png
│
├── notebook/
│   └── Bike_Sharing_Demand_Prediction.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

## How to Run the Project

1. Download the project files.
2. Open the project in **Visual Studio Code**.
3. Install the required libraries using:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook (`Bike_Sharing_Demand_Prediction.ipynb`).
5. Run all the notebook cells to reproduce the analysis and model.



## Author

**Ritu Singh**

Github: http://github.com/ritu20-bot






