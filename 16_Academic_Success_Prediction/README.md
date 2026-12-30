# Academic Success Prediction

## Overview
Multiclass classification of student academic outcomes using an Artificial Neural Network (ANN).

## Dataset
[Kaggle – Classification with an Academic Success Dataset](https://www.kaggle.com/competitions/playground-series-s4e6)

- Training rows: 76,518
- Test rows: 51,012
- Input features before encoding: 36
- Target: Dropout, Enrolled, Graduate

## Methodology
- Stratified 80/20 train-validation split
- One-hot encoding of nominal features, standardization of numerical features, and unchanged binary features
- ANN with 128 and 64 hidden units, ReLU, dropout and a three-unit softmax output
- Adam optimizer, sparse categorical crossentropy and early stopping

## Results
| Metric | Value |
|---|---:|
| Validation accuracy | 0.8274 |
| Validation loss | 0.4455 |
| Macro F1 | 0.79 |
| Weighted F1 | 0.82 |
| Kaggle score | Unverified |

The Enrolled class had the lowest recall (0.58). The validation set was also used for early stopping; it is not an independent test set.

## Usage
Install dependencies with `pip install -r requirements.txt`, download the competition data from Kaggle, place `train.csv` and `test.csv` alongside the notebook, and run the notebook.

## Data and licensing
Raw competition data, submission files and model weights are not distributed. Follow the competition rules. The repository MIT license applies to original code and documentation only.

Educational use only; not validated for real academic decisions.
