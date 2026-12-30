# Employee Attrition Prediction

Educational binary classification project comparing deep learning and classical machine learning on an imbalanced tabular dataset.

## Dataset and workflow

[Kaggle Playground Series S3E3](https://www.kaggle.com/competitions/playground-series-s3e3/data)

- 1,677 labeled records; 1,119 test records; 200 positive training labels (11.93%).
- Constant-feature removal, one-hot encoding, stratified 80/20 split and training-only scaling.
- Class weighting, two ANN architectures with dropout and early stopping, logistic regression and CatBoost.
- ROC curves, confusion matrix and CatBoost feature importance.

## Results

| Model | Validation accuracy | Validation ROC-AUC | Precision (1) | Recall (1) | F1 (1) |
|---|---:|---:|---:|---:|---:|
| ANN 1 | 0.7530 | 0.7416 | 0.26 | 0.60 | 0.37 |
| ANN 2 | 0.7411 | 0.7369 | 0.24 | 0.55 | 0.34 |
| Logistic Regression | 0.7411 | 0.7711 | 0.26 | 0.65 | 0.37 |
| CatBoost | 0.7679 | 0.7924 | 0.28 | 0.60 | 0.38 |

### Kaggle submission (late submission)

- Public ROC-AUC: **0.87643**
- Private ROC-AUC: **0.86035**

CatBoost achieved the highest validation ROC-AUC, improving on the first ANN by 0.0508 (5.08 percentage points). Logistic regression achieved the highest minority-class recall. The most important CatBoost features included StockOptionLevel, MonthlyIncome, JobLevel, Age and OverTime_No. Feature importance does not establish causality.

### Limitations

The validation set contains only 336 records, including 40 positive cases, and was reused for model selection. Minority-class precision remains low. Class weighting was not independently ablated, and weighted-model scores are not necessarily calibrated probabilities. The models were not validated for real employment decisions; fairness and external generalization would require further assessment. ANN results may vary between runs.

## Run locally

Install dependencies with `pip install -r requirements.txt`. Download `train.csv` and `test.csv` from Kaggle into this folder and run `Employee_Attrition_Prediction.ipynb` in Jupyter. The notebook exports `submission.csv`.

Competition data and model weights are not included. The repository MIT license applies to original code and documentation only.
