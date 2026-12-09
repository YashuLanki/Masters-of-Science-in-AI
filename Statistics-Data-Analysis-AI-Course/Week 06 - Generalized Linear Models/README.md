# Week 06 — Generalized Linear Models

AIT 530 assignment — generalized linear models (GLMs) in AI: logistic regression for classification and Poisson regression for count data, evaluated and compared, with a reflection on their business value in competitive markets.

Uses two UCI datasets. Logistic regression (Binomial family, logit link) predicts telecom churn: complaints (odds ratio 47), inactivity, and call failures drive it, with test ROC AUC 0.925 and accuracy 0.90 (precision 0.81, recall 0.47; recall rises to 0.76 at a threshold of 0.25). Poisson regression (log link) predicts hourly Seoul bike rentals with test D² 0.80 and MAE 202 bikes, 25% better than linear regression, which predicts impossible negative counts. The Poisson variance assumption fails badly (dispersion 118, 90% intervals cover only 18% of hours). An hour × weekend interaction plus a squared temperature term cuts MAE by 24%, and a negative binomial model brings interval coverage to 94%. A retention-campaign analysis shows targeting by churn probability turns a loss into a profit.

- [`Churn_and_Bike_Demand_GLMs.ipynb`](./Churn_and_Bike_Demand_GLMs.ipynb) — the full notebook, built on the 15-section Jupyter Notebook Template: GLM theory, why linear regression fails, logistic and Poisson models (checked against scikit-learn), assumption checks, deployment functions, confusion matrix/ROC/calibration, residual plots, cross-validation, bootstrap error estimates, model improvement (threshold tuning, negative binomial), free-market analysis, and references.
- [`glm_data/`](./glm_data) — the two UCI datasets (CC BY 4.0):
  - `Customer Churn.csv` — [Iranian Churn](https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset) (3,150 telecom customers; binary churn target for logistic regression).
  - `SeoulBikeData.csv` — [Seoul Bike Sharing Demand](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand) (8,760 hourly rental counts for Poisson regression; Latin-1 encoded).
- `Assignment.docx` — original assignment instructions and rubric (not tracked in git).
