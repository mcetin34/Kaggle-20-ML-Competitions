# Crab Age Prediction

Project 13 of the Kaggle applied machine learning portfolio. Predict crab age from physical measurements using an ANN.

## Data and workflow

- 74,051 labeled records; 49,368 test records; 10 encoded features.
- One-hot encoding, 80/20 split and StandardScaler fitted on training data only.
- Dense layers: 64 and 32 ReLU neurons, linear output; 2,817 trainable parameters.
- Adam, MAE loss, 50 epochs, batch size 64.

## Validation results

| Metric | Value |
|---|---:|
| MAE | 1.3861 |
| RMSE | 2.1020 |
| R² | 0.5665 |

Predictions tend toward the center of the age distribution. Kaggle leaderboard score is unverified. The model was not refitted on the full labeled dataset.

## Run

Install dependencies with `pip install -r requirements.txt`. Download `train.csv` and `test.csv` from the [Kaggle competition](https://www.kaggle.com/competitions/playground-series-s3e16/data), place them beside the notebook, and run the notebook in order. It generates `submission.csv`.

Raw data, submissions and weights are not included. MIT applies to original code and documentation only; competition data remain subject to Kaggle rules.
