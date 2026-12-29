# Store Item Demand Forecasting

Forecast daily sales for 50 items across 10 stores using LightGBM.

## Dataset

[Kaggle competition](https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data)

- Training: 913,000 rows (2013–2017)
- Test: 45,000 rows (January–March 2018)
- Target: `sales`

## Methodology

- Exploratory analysis of sales trends and seasonality.
- Calendar features, 364-day sales lag and seven-day rolling mean of lagged sales, grouped by store and item.
- Remove initial rows without historical features (728,000 usable training rows).
- Chronological validation: October–December 2017.
- LightGBM with native categorical features for store and item.
- Refit on all usable training data and export test predictions.

## Validation results

| Metric | Value |
|---|---:|
| SMAPE | 12.72% |
| MAE | 6.04 |
| RMSE | 7.84 |
| R² | 0.9243 |

Item identity and the two historical sales features were the most frequently used split features. Kaggle leaderboard score is unverified.

## Run locally

1. Download `train.csv` and `test.csv` from the competition and place them beside the notebook.
2. Install dependencies: `pip install -r requirements.txt`.
3. Open `Store_Item_Demand_Forecasting.ipynb` in Jupyter and run all cells.

Competition data and submission files are not included. The repository MIT license applies to original code and documentation only.
