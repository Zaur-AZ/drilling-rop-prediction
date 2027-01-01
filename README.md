# Predicting drilling rate of penetration

**Zaur Musaev** · [Open the analysis notebook](Well_drill.ipynb)

How accurately can operating measurements estimate the rate at which a drill bit advances? In this single-well study, a random forest had the lowest test error of seven regression models. Its mean absolute error was **1.50 m/h**, compared with **3.08 m/h** for linear regression.

## Data and method

The source contains 608,676 records and 36 columns. The notebook replaces the missing-value marker `-999.25`, converts depth and rate of penetration to metric units, and filters out records inconsistent with active drilling. After cleaning, the model uses 42,036 records and 14 features.

The analysis uses a random 70/30 split with 29,425 training rows and 12,611 test rows. The scaler is fitted on the training data. The test results describe held-out measurements from the same well. Performance on future drilling intervals or other wells remains untested.

## Model comparison

These are the rounded values from the original notebook, ordered by root mean squared error.

| Model | RMSE (m/h) | MAE (m/h) | MAPE (%) | R² |
| --- | ---: | ---: | ---: | ---: |
| **Random Forest** | **2.37** | **1.50** | **14.46** | **0.87** |
| KNN Regressor | 2.57 | 1.67 | 15.96 | 0.85 |
| Gradient Boosting | 2.72 | 1.85 | 18.61 | 0.83 |
| Decision Tree | 3.07 | 2.06 | 20.69 | 0.79 |
| Linear Regression | 4.11 | 3.08 | 32.01 | 0.62 |
| Ridge | 4.11 | 3.09 | 32.01 | 0.62 |
| Lasso | 4.17 | 3.14 | 32.75 | 0.61 |

Top drive torque has the largest feature importance score in the fitted forest (0.480), followed by MWD azimuth (0.100) and measured depth (0.073). The scores describe how the model uses these variables. They do not establish cause and effect.

## Reading the figures

The original plots retain their saved labels. The following guide lists the charts in notebook order. Cell numbers count all cells from 1, including text cells.

| Cells | Figures | What to look for |
| --- | --- | --- |
| 19, 23 | Spearman correlation heatmaps | Compare the initial data with the reduced feature set. |
| 27, 30, 31 | Box plots and distributions | Inspect extreme values and the distributions after cleaning. The frequency axis counts records. |
| 35, 36 | Final correlations | Compare relationships among predictors and their correlations with rate of penetration. |
| 43 | Actual vs. predicted penetration rate | Both axes use m/h. The horizontal axis shows actual values. |
| 44 | Penetration rate by depth | The horizontal axis shows depth in meters. The first series is actual ROP and the second is predicted ROP. |
| 47 | Feature importance | Longer bars indicate greater importance to the fitted model. |

## Running the notebook

Use Python with Jupyter, NumPy, pandas, Matplotlib, seaborn and scikit-learn. Place the original `Drilling Data for Well 16A.csv` alongside the notebook and run the cells in order. The raw CSV is separate. The notebook already contains the original results and can be read without the CSV.
