# Wine Quality Prediction

Project 07 of the Kaggle-20-ML-Competitions portfolio.

## Overview

Predict wine quality ratings (3–8) from physicochemical measurements using multiclass classification with an ordinal target. The competition evaluates Quadratic Weighted Kappa (QWK).

- Training data: 2,056 records
- Competition test data: 1,372 records
- 11 physicochemical attributes
- Nine classifiers, stratified 80/20 validation, label encoding and inverse transformation

## Original validation results

| Model | QWK |
|---|---:|
| Naive Bayes | 0.540763 |
| Logistic Regression | 0.494206 |
| Extra Trees | 0.490376 |
| Gradient Boosting | 0.486875 |
| Random Forest | 0.485570 |
| XGBoost | 0.469885 |
| AdaBoost | 0.453760 |
| KNN | 0.401792 |
| Decision Tree | 0.382383 |

Naive Bayes achieved accuracy 0.6092, weighted F1 0.5967 and weighted OvR ROC-AUC 0.7652. These are the original local validation scores, not verified Kaggle scores. The initial model included the identifier `Id`; an ID-free rerun is recommended and its results have not yet been measured.

## Reproduce

1. Download the competition data from [Kaggle](https://www.kaggle.com/competitions/playground-series-s3e5/data), subject to its rules.
2. Place `train.csv`, `test.csv`, and `sample_submission.csv` next to the notebook when running locally.
3. Install dependencies: `pip install -r requirements.txt`.
4. Run `Wine_Quality_Prediction_EN.ipynb` from top to bottom. It also supports the standard Kaggle input paths.
5. A `submission.csv` with `Id` and `quality` is generated locally.

Raw data and submission files are intentionally excluded. The repository license applies to original code and documentation, not third-party competition data.
