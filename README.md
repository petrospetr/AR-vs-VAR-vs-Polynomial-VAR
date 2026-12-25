# AR-vs-VAR-vs-Polynomial-VAR
# Recursive Forecasting AR, VAR and Polynomial VAR

This project compares the multi-step forecasting performance of three autoregressive models on a **coupled Hénon map system**:

- **AR:** Linear autoregressive models fitted separately to each variable.
- **VAR:** Linear models using lagged values of all variables.
- **PolVAR:** Polynomial VAR models with terms up to degree 2.

## Experimental Setup

- **Variables:** 20
- **Training samples:** 512
- **Maximum lag:** 5
- **Forecast horizon:** 1–10 steps
- **Independent runs:** 5
- **Estimation:** Ordinary Least Squares (OLS)

Forecasts are generated recursively, using previous predictions as inputs. Performance is evaluated using **Normalized Root Mean Squared Error (NRMSE)**.

The code plots the mean NRMSE and standard deviation across runs for selected variables. NRMSE values above 3 are excluded from the plotted averages.

## Requirements

Python, NumPy, Matplotlib, SciPy and scikit-learn.


