# Climate Change Impact on Agriculture – Crop Yield Prediction

## Project Overview

This machine learning project explores the relationship between climate change indicators, soil health, farming practices and agricultural productivity.

The primary objective is to predict crop yield in metric tons per hectare (MT/ha) using historical agricultural data. Multiple regression models are developed and evaluated to identify the best-performing model for crop yield prediction.

## Project Objectives

- Analyze the relationship between climate and agricultural indicators and crop yield.
- Perform exploratory data analysis to identify patterns and trends.
- Develop and compare multiple machine learning regression models.
- Evaluate model performance using historical and more recent data.
- Save the best-performing model for future predictions.

## Dataset Description

- **Total records:** 10,000
- **Total columns:** 15
- **Input features:** 13
- **Data period:** 1990–2024
- **Target variable:** Crop_Yield_MT_per_HA
- **Machine learning type:** Supervised Learning – Regression

### Key Features

- Average Temperature
- Total Precipitation
- CO₂ Emissions
- Extreme Weather Events
- Irrigation Access
- Soil Health Index
- Pesticide Usage
- Fertilizer Usage
- Country and Region
- Crop Type
- Adaptation Strategies
- Year

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Workflow

1. Data Collection and Understanding
2. Data Cleaning and Validation
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Chronological Train-Test Split
6. Data Preprocessing using Pipelines
7. Machine Learning Model Training
8. Model Evaluation and Comparison
9. Residual Analysis
10. Crop-wise Prediction Error Analysis
11. Best Model Selection and Export

## Machine Learning Models

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- Median Baseline (Dummy Regressor)

## Train-Test Split

A chronological train-test split was implemented instead of a random split to evaluate the model's ability to predict crop yield for later years.

| Dataset | Period | Records |
|---|---|---:|
| Training | 1990–2019 | 8,567 |
| Testing | 2020–2024 | 1,433 |

## Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| **Gradient Boosting** | **0.7064** | **0.8350** | **0.2873** |
| Random Forest | 0.7117 | 0.8437 | 0.2724 |
| Linear Regression | 0.7933 | 0.9665 | 0.0451 |
| Median Baseline | 0.8094 | 0.9902 | -0.0022 |

## Key Findings

- Gradient Boosting outperformed all other evaluated models.
- The selected model achieved an average absolute prediction error of approximately 0.71 metric tons per hectare.
- Ensemble learning models performed better than Linear Regression, suggesting that nonlinear relationships may contribute to crop yield prediction.
- Crop-wise error analysis showed that barley had the lowest prediction error, while fruits had the highest prediction error.
- The moderate R² score indicates that additional relevant features and model improvements are required to achieve better predictive performance.

## Potential Applications

- Agricultural production planning
- Crop yield estimation
- Agricultural risk assessment
- Climate-related agricultural analysis
- Data-driven farming strategies

## Conclusion

Gradient Boosting was selected as the best-performing regression model, achieving an MAE of 0.7064, RMSE of 0.8350 and R² score of 0.2873 on the 2020–2024 test dataset.

The project demonstrates the application of machine learning in analyzing climate and agricultural indicators for crop yield prediction. However, further analysis and independent validation are required to understand the individual impact of climate variables and improve prediction reliability.

## Future Enhancements

- Hyperparameter tuning to improve model performance.
- Feature importance analysis to identify influential climate and agricultural variables.
- Incorporation of additional environmental and agricultural data.
- Time-based cross-validation.
- Development of a web application for crop yield prediction.
