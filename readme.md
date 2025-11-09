#  Rainfall Prediction Project

### Module 13: Linear Regression – Predicting Rainfall in Austin, Texas

## Objective
This project predicts daily rainfall (precipitation levels) using weather parameters like temperature, humidity, wind speed, and visibility. Linear Regression is used to model precipitation levels and visualize their relationships with weather attributes.

## Dataset
- **File:** austin_weather.csv  
- **Description:** Historical weather data for Austin, Texas.
- **Target Variable:** `PrecipitationSumInches`

## Tools and Libraries
- pandas, numpy, matplotlib, seaborn
- scikit-learn (Linear Regression)
- Jupyter Notebook

## Project Workflow
1. **Data Loading:** Read and inspect dataset.
2. **Cleaning:** Replace ‘T’ and ‘–’ with 0 and handle missing values.
3. **Feature Selection:** Use relevant features like temperature, humidity, wind speed, etc.
4. **Modeling:** Train a Linear Regression model using scikit-learn.
5. **Evaluation:** Measure model accuracy with R² score and MSE.
6. **Visualization:** Plot trends of rainfall over time and correlations.

## Visuals
- Scatter plots: Temperature vs Rainfall, Humidity vs Rainfall  
- Heatmap: Correlation between weather parameters  
- Line chart: Rainfall trend over time

## Results
- Established relationships between weather features and rainfall.
- Built a regression model capable of predicting precipitation with good accuracy.

## Submission
Include:
- `rainfall_prediction.ipynb`
- `austin_weather.csv`
- `README.md`

## Author
*Shaik Sabeel*
