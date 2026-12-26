# Project 02 — Mohs Hardness Prediction

A regression project for predicting mineral hardness from physical and chemical properties.

## Competition and data

- [Kaggle competition](https://www.kaggle.com/competitions/playground-series-s3e25)
- [Data](https://www.kaggle.com/competitions/playground-series-s3e25/data)
- [Rules](https://www.kaggle.com/competitions/playground-series-s3e25/rules)
- Dataset card license: CC BY 4.0; competition rules also apply.
- Training records: 10,407; competition test records: 6,939; predictors: 11.
- Target: `Hardness`; scoring metric: Median Absolute Error (MedAE), lower is better.

## Workflow

EDA, correlation analysis, an 80/20 holdout, nine regression models, StandardScaler pipelines for scale-sensitive models, model comparison by MedAE, full-training-set refit and submission generation.

## Results

Best evaluated model: Gradient Boosting Regressor.

| Metric | Value |
|---|---:|
| Validation R² | 0.447910 |
| Validation RMSE | 1.224998 |
| Validation MAE | 0.922465 |
| Validation MedAE | 0.696774 |
| Kaggle public MedAE | 0.69077 |
| Kaggle private MedAE | 0.70178 |

Scores are from the original run and the successfully evaluated late submission.

## Run the notebook

1. Download `train.csv` and `test.csv` from the competition after accepting its rules.
2. When running locally, place the files next to the notebook and install dependencies with `pip install -r requirements.txt`.
3. On Kaggle, attach the competition data as notebook input.
4. Open [Mohs_Hardness_Prediction_EN.ipynb](Mohs_Hardness_Prediction_EN.ipynb) and run all cells. The notebook generates `submission.csv`.

Notebook outputs are cleared in the distributed copy. Raw data, submissions and model weights are not included. The repository's MIT license applies to original code and documentation, not third-party data.
