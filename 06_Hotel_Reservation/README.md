# Project 06 — Hotel Reservation Cancellation Prediction

A binary classification project predicting hotel booking cancellations.

## Competition and data

- [Competition](https://www.kaggle.com/competitions/playground-series-s3e7)
- [Data](https://www.kaggle.com/competitions/playground-series-s3e7/data)
- [Rules](https://www.kaggle.com/competitions/playground-series-s3e7/rules)
- Dataset card license: CC BY 4.0; competition rules also apply.
- 42,100 labeled records, 28,068 competition test records, 30 encoded predictors.
- Target: `booking_status`; evaluation metric: ROC-AUC.

## Workflow

EDA, class distribution, one-hot encoding, correlation analysis, 80/20 stratified holdout, nine classifiers, scale-sensitive preprocessing pipelines, model selection, full-data refit and probability prediction.

## Results

Selected model: XGBoost.

| Metric | Value |
|---|---:|
| Validation accuracy | 0.821734 |
| Validation precision | 0.777094 |
| Validation recall | 0.764617 |
| Validation F1 | 0.770805 |
| Validation ROC-AUC | 0.896656 |
| Kaggle public ROC-AUC | 0.90596 |
| Kaggle private ROC-AUC | 0.89921 |

Scores are from the original notebook run and the successfully evaluated late submission.

## Run

1. Obtain `train.csv` and `test.csv` directly from Kaggle after accepting the rules.
2. Locally, put the CSV files next to the notebook and install dependencies with `pip install -r requirements.txt`. On Kaggle, attach the competition data.
3. Open [Hotel_Reservation_Cancellation_Prediction_EN.ipynb](Hotel_Reservation_Cancellation_Prediction_EN.ipynb) and run all cells.

Notebook outputs are cleared in the distributed copy. Raw data, submissions and model weights are not included. The repository MIT license applies to original code and documentation, not third-party data.
