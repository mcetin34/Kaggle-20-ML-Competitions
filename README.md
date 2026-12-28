# Project 03 — Gemstone Price Prediction

Predict gemstone prices from physical and quality characteristics using regression.

## Competition and data

- [Competition](https://www.kaggle.com/competitions/playground-series-s3e8)
- [Data](https://www.kaggle.com/competitions/playground-series-s3e8/data)
- [Rules](https://www.kaggle.com/competitions/playground-series-s3e8/rules)
- Dataset card license: CC BY 4.0; competition rules also apply.
- Training rows: 193,573; competition test rows: 129,050; predictors: 9.
- Target: `price`; primary metric: RMSE.

## Workflow

EDA, ordinal encoding, correlation analysis, 80/20 holdout, nine regression models with scaling pipelines where appropriate, final model refit and submission generation.

## Results

| Metric | XGBoost Regressor |
|---|---:|
| Validation R² | 0.978801 |
| Validation RMSE | 585.293863 |
| Validation MAE | 297.476807 |

Results are from the original notebook run. A submission file has been prepared; Kaggle scores are not yet available.

## Run

1. Obtain `train.csv` and `test.csv` directly from Kaggle after accepting the competition rules.
2. Locally, place the CSV files next to the notebook and install dependencies with `pip install -r requirements.txt`. On Kaggle, attach the competition data as input.
3. Open [Gemstone_Price_Prediction_EN.ipynb](Gemstone_Price_Prediction_EN.ipynb) and run all cells.

Raw datasets, submission files and model weights are not distributed. Outputs are cleared in the public notebook copy. The repository MIT license applies to original code and documentation, not third-party data.
