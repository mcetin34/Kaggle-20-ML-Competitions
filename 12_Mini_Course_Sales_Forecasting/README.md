# Mini-Course Sales Forecasting

## Overview
Forecast daily course sales for 2022 using five years of historical data. This project uses CatBoost with native categorical features, calendar features, a 371-day lag and a seven-day rolling mean of lagged sales.

## Dataset
[Kaggle Playground Series S3E19](https://www.kaggle.com/competitions/playground-series-s3e19/data)

- Original training rows: 136,950
- Usable training rows: 108,675
- Validation: 2021 (27,375 rows)
- Test: 2022 (27,375 rows)
- Target: `num_sold`

## Validation results

| Metric | Result |
|---|---:|
| SMAPE | 33.22% |
| MAE | 43.60 |
| RMSE | 73.80 |
| R² | 0.8618 |

The percentage error leaves room for improvement. No baseline comparison or tuning was performed. Kaggle score is unverified.

## Run
Install dependencies with `pip install -r requirements.txt`, obtain `train.csv` and `test.csv` from Kaggle, place them beside the notebook and run the notebook in Jupyter or Colab. The notebook generates `submission.csv`.

## Licensing
Original code and documentation follow the repository MIT license. Competition data is not included and remains subject to Kaggle rules.
