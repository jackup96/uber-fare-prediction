# uber-fare-prediction
Predicting Uber fares using regression models in Python
# Uber Fare Prediction

Predicting Uber ride fares in New York (2009-2015) using regression.

## Steps
Data cleaning, feature engineering (Haversine distance, date and time),
model training, evaluation and business recommendations.

## Results (test data)
| Model             | R²    | MAE  | RMSE |
|-------------------|-------|------|------|
| Linear Regression | 0.803 | 2.16 | 4.15 |
| Decision Tree     | 0.831 | 1.93 | 3.84 |
| Random Forest     | 0.860 | 1.77 | 3.49 |

## How to run
1. Install: `pip install pandas numpy matplotlib seaborn scikit-learn notebook`
2. Put `uber.csv` in the same folder as the notebook.
3. Open the notebook and run all cells.
