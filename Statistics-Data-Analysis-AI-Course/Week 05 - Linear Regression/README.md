# What Sets a Home's Price? Linear Regression and Least Squares on Taipei Real Estate

AIT 530 assignment — linear models and the least squares method: building, fitting, evaluating, and improving linear regression models.

Uses the UCI Real Estate Valuation dataset (414 home sales in New Taipei City, 2012–2013) to predict price per unit area. Least squares is coded from the closed-form formulas and the normal equations and matches scikit-learn and statsmodels. A simple regression on distance to the nearest MRT station (price = 46.24 − 7.41 × km) reaches test R² = 0.539 (MSE 77.3), and a six-feature multiple regression reaches test R² = 0.681 (MSE 53.5). Repeated 5-fold cross-validation gives R² = 0.444 and 0.570. Residual plots show a curved distance effect, and an improved model with log distance and a squared age term raises cross-validated R² to 0.658 (MSE down about 20%, better on 49 of 50 folds), close to a random forest's 0.70. The notebook also reviews a Kaggle notebook on the same data (and its target leakage), checks the regression assumptions and prediction-interval coverage, and discusses ethics and bias in valuation models.

- [`Real_Estate_Linear_Regression.ipynb`](./Real_Estate_Linear_Regression.ipynb) — the full notebook, built on the 15-section Jupyter Notebook Template: Kaggle review, least squares math and code, simple and multiple regression, assumption checks, deployment function, MSE/R², cross-validation, ethics, error estimation, the improved model, and references.
- [`realestate_data/`](./realestate_data) — the UCI Real Estate Valuation dataset (`Real estate valuation data set.xlsx`, CC BY 4.0).
- `Assignment.docx` — original assignment instructions (not tracked in git).
- `script.md` — narration script for the video presentation (not tracked in git).
