# AgriWeatherAnalysis  
### Rainfall Prediction Using Machine Learning for Smarter Farming Decisions

---

## Project Overview

AgriWeatherAnalysis is a machine learning project designed to predict daily precipitation (rainfall) using historical weather data from the Global Surface Summary of the Day (GSOD) dataset.  
By analyzing meteorological variables such as temperature, dew point, air pressure, wind speed, and visibility, the project builds a predictive model that helps farmers make informed decisions regarding irrigation, crop planning, and weather-risk management.

The final model acts as a decision-support tool to improve farming efficiency and reduce climate-related uncertainties.

---

## Dataset Information

- Dataset Source:  
  U.S. National Centers for Environmental Information (NCEI – GSOD)  
  [https://www.ncei.noaa.gov/data/global-summary-of-the-day/](https://www.ncei.noaa.gov/data/global-summary-of-the-day/access/2022/)

- Station ID: 01001099999 (Jan Mayen, Norway)  
- Time Period Covered: 1 January 2022 – 31 December 2022  
- Rows: 365  
- Columns: 28  
- File Format: CSV  
- Type of Data:  
  - Secondary  
  - Structured  
  - Time-series  
  - Cross-sectional  

### Key Variables
TEMP, DEWP, SLP, STP, VISIB, WDSP, PRCP (target), MAX, MIN, SNDP, FRSHTT, and more.

---
## How This Project Helps Farmers

This project predicts daily rainfall using historical weather data and machine learning models.  
Accurate rainfall prediction is extremely important for agricultural planning, and this system provides farmers with actionable insights that support better decision-making.

### 1. Optimized Irrigation Planning
Farmers can use the predicted rainfall values to decide whether irrigation is required on a particular day.  
This helps reduce water usage, prevents over-irrigation, saves electricity, and lowers operational cost.

### 2. Improved Crop Sowing Decisions
Sowing seeds at the right time is crucial for proper germination.  
By knowing future rainfall patterns, farmers can schedule sowing on days when soil moisture will be ideal and avoid seed loss due to unexpected rain.

### 3. Protection From Weather-Related Risks
Heavy or unexpected rainfall can damage crops.  
The model enables farmers to take preventive measures such as covering crops, improving drainage, delaying pesticide application, or adjusting field activities.

### 4. Better Yield and Crop Quality
Rainfall-aware planning ensures that crops receive water at the correct time.  
This reduces stress on plants, promotes healthy growth, and improves both yield and crop quality.

### 5. Cost and Resource Efficiency
With accurate prediction, farmers can make informed decisions about:
- Labor scheduling  
- Field preparation  
- Fertilizer and pesticide application  
- Water and electricity usage  
This reduces unnecessary expenditures and increases overall efficiency.

### 6. Support for Sustainable Agriculture
By using data-based predictions, farmers reduce water wastage and improve long-term soil and resource management, contributing to more sustainable farming practices.

### Summary
The system developed in this project transforms raw weather data into meaningful insights for farmers.  
By predicting rainfall with machine learning, it supports smarter agricultural decisions, minimizes risk, saves resources, and ultimately improves productivity. This makes weather-aware farming accessible, reliable, and data-driven.

---
## Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Descriptive statistics  
- Univariate and bivariate analysis  
- Distribution plots and boxplots  
- Heatmap correlation matrix  
- Weather pattern interpretation  

### 2. Preprocessing
- Handling missing values  
- Encoding categorical variables  
- Scaling numerical features  
- Removing unnecessary columns  
- Splitting into train/test sets  

### 3. Machine Learning Models Implemented
1. Linear Regression  
2. Ridge Regression  
3. Lasso Regression  
4. ElasticNet  
5. Decision Tree Regressor  
6. Random Forest Regressor  
7. Gradient Boosting Regressor  
8. AdaBoost Regressor  
9. K-Nearest Neighbors (KNN)  
10. Support Vector Regressor (SVR)

### 4. Evaluation Metrics
- RMSE  
- MAE  
- MAPE  
- sMAPE  
- Adjusted R²  
- Actual vs Predicted Graphs  
- Residual Analysis  

---

## Best Model

### Random Forest Regressor
- Provided the most accurate and stable predictions  
- Achieved the lowest error values among all models  
- Identified key features influencing rainfall:
  - Dew Point  
  - Temperature  
  - Air Pressure  
  - Visibility  
  - Wind Speed  

---

## Summary of Results

- Linear models performed very well due to clear variable relationships  
- Tree-based models captured complex non-linear patterns  
- Random Forest showed the best overall balance of accuracy and robustness  
- Dew Point, Temperature, and Pressure emerged as the most influential predictors of rainfall  

---

## Agricultural Use-Case

The model helps farmers by:

- Predicting next-day rainfall  
- Reducing unnecessary irrigation  
- Planning sowing schedules  
- Preparing for heavy-rainfall events  
- Improving yield through weather-aware decision-making  

This contributes to more sustainable and efficient agricultural practices.

---

## Technologies Used

- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-Learn  
- Jupyter Notebook  

---

## How to Run

```bash
git clone https://github.com/architakulkarni10/AgriWeatherAnalysis.git
cd AgriWeatherAnalysis
pip install -r requirements.txt
jupyter notebook
