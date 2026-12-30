# Obesity Risk Classification | ANN

Project 15 of the 20 Kaggle Competitions portfolio.

## Objective
Multiclass classification of seven weight-status categories using a tabular artificial neural network.

## Workflow
- Exploratory data analysis
- Stratified 80/20 train-validation split
- Label encoding, one-hot encoding and standard scaling
- ANN: 64 and 32 hidden units, ReLU, dropout, seven-unit softmax output
- Adam, sparse categorical crossentropy and early stopping
- Classification report, confusion matrix and submission generation

## Validation results
| Metric | Value |
|---|---:|
| Accuracy | 88.44% |
| Loss | 0.3326 |
| Macro F1 | 0.87 |
| Weighted F1 | 0.88 |

## Run locally
Install dependencies with `pip install -r requirements.txt`. Obtain `train.csv` and `test.csv` directly from Kaggle, place them beside the notebook and run the cells in order.

## Source and usage
[Kaggle Playground Series S4E2](https://www.kaggle.com/competitions/playground-series-s4e2) · [Data](https://www.kaggle.com/competitions/playground-series-s4e2/data) · [Rules](https://www.kaggle.com/competitions/playground-series-s4e2/rules).
Competition data is not redistributed here. Dataset rights are separate from any repository code license. No model weights or submission files are included. Educational use only; not a medical diagnostic tool.
