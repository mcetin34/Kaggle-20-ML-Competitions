# Project 04 — Abalone Age Prediction

Predict abalone shell ring count, a proxy for age, from physical characteristics.

## Competition and data

- [Competition](https://www.kaggle.com/competitions/playground-series-s4e4)
- [Data](https://www.kaggle.com/competitions/playground-series-s4e4/data)
- [Rules](https://www.kaggle.com/competitions/playground-series-s4e4/rules)
- Dataset card license: CC BY 4.0; competition rules also apply.
- Training records: 90,615; competition test records: 60,411.
- Target: `Rings`; primary metric: RMSLE (lower is better).

## Workflow

EDA, one-hot encoding, correlation analysis, 80/20 holdout, nine regression models with appropriate scaling pipelines, model selection by RMSLE, full-data refit and submission generation.

## Results

Best model: XGBoost Regressor.

| Metric | Value |
|---|---:|
| Validation R² | 0.657468 |
| Validation RMSE | 1.875797 |
| Validation MAE | 1.259245 |
| Validation RMSLE | 0.152803 |
| Kaggle Public RMSLE | 0.14969 |
| Kaggle Private RMSLE | 0.14920 |

Scores are from the original run and successfully evaluated late submission.

## Run

1. Download `train.csv` and `test.csv` directly from Kaggle after accepting the rules.
2. Locally, place the files next to the notebook and install dependencies with `pip install -r requirements.txt`. On Kaggle, attach the competition data as input.
3. Open [Abalone_Age_Prediction_EN.ipynb](Abalone_Age_Prediction_EN.ipynb) and run all cells.

Notebook outputs are cleared in the distributed copy. Raw datasets, submissions and model weights are not included. The repository MIT license applies to original code and documentation, not third-party data.
