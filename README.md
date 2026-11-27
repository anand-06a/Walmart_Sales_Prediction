# Walmart Weekly Sales Forecasting Using Machine Learning

## Project Overview
This project predicts Walmart's weekly sales using historical sales data from 45 stores over 143 weeks, containing 6,435 records.

The objective is to analyze sales patterns, understand the impact of different factors, and forecast future weekly sales using Machine Learning and Time Series Analysis.

## Problem Statement
Retail businesses need accurate sales forecasts to manage inventory, staffing, and business planning. This project uses historical data to predict future weekly sales and support better business decisions.

## Dataset Information
- Total records: 6,435
- Number of stores: 45
- Time period: February 2010 – October 2012
- Features: 8 original columns

### Dataset Features
| Feature | Description |
|---|---|
| Store | Store identification |
| Date | Weekly sales date |
| Weekly_Sales | Target variable |
| Holiday_Flag | Holiday indicator |
| Temperature | Temperature |
| Fuel_Price | Fuel price |
| CPI | Consumer Price Index |
| Unemployment | Unemployment rate |

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Statsmodels
- Jupyter Notebook

## Project Workflow
1. Data Collection and Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering (Year, Month, Week)
5. Time-Based Train-Test Split
6. Machine Learning Model Building
7. Model Evaluation and Comparison
8. Time Series Forecasting using ARIMA

## Machine Learning Algorithms
1. Linear Regression
2. Random Forest Regressor
3. XGBoost Regressor
4. ARIMA (Time Series Forecasting)

## Model Performance

| Model | R² Score | MAPE |
|---|---:|---:|
| XGBoost | 0.961 | 8.57% |
| Random Forest | 0.949 | 8.71% |
| Linear Regression | 0.947 | 10.61% |

*These results are for the overall test set. ARIMA was evaluated separately for Store 1.*

### ARIMA Results
- Best ARIMA order: (1, 1, 3)
- Store 1 R²: -1.772
- Store 1 MAPE: 7.47%

## Key Findings
- XGBoost achieved the highest overall R² score.
- Store information plays an important role in sales prediction.
- Holiday periods and seasonal patterns influence weekly sales.
- Time-based splitting helps prevent future-data leakage.
- Model performance can vary between individual stores and the overall dataset.

## Future Improvements
- Add previous-week sales (lag features).
- Implement SARIMA to capture yearly seasonality.
- Perform hyperparameter tuning.
- Improve individual store-level forecasting.
- Develop an interactive sales forecasting dashboard.

## How to Run the Project

1. Clone this repository:
   `git clone YOUR_GITHUB_REPOSITORY_URL`

2. Install the required libraries:
   `pip install numpy pandas matplotlib scikit-learn xgboost statsmodels`

3. Download the Walmart dataset and update its CSV file path in the notebook.

4. Open Jupyter Notebook:
   `jupyter notebook`

5. Run `Walmart_Sales_Prediction.ipynb`.

## Conclusion
This project demonstrates how Machine Learning and Time Series Analysis can be used to identify historical sales patterns and forecast future retail sales.

**Developed using Python and Machine Learning.**
