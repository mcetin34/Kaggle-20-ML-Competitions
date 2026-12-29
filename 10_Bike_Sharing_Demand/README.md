# Bike Sharing Demand Prediction

Project 10 of Kaggle-20-ML-Competitions.

## Objective

Predict hourly bicycle rental demand using calendar and weather features.

Data: [Bike Sharing Demand](https://www.kaggle.com/competitions/bike-sharing-demand/data). Consult the official competition rules before use.

## Results

The dataset contains 10,886 training and 6,493 test observations. Calendar features were extracted from timestamps, and casual and registered counts were excluded to prevent target leakage. The target was log-transformed and models were evaluated on a chronological 80/20 split.

| Model | Validation RMSLE |
|---|---:|
| Linear Regression | 1.0084 |
| Random Forest | 0.3789 |
| XGBoost | 0.3274 |

XGBoost achieved the lowest validation RMSLE. Hour and working-day status were the most important features according to the model. The selected model was refitted on all training records to generate test predictions. The chronological holdout does not exactly reproduce the competition's within-month split; the Kaggle score has not been verified.

## Reproduce

1. Download train.csv and test.csv from Kaggle and place them alongside the notebook.
2. Install dependencies: `pip install -r requirements.txt`.
3. Run the notebook from top to bottom to regenerate metrics, charts and submission.csv.

Raw competition data, submissions and model weights are not distributed. The repository license covers original code and documentation only.
