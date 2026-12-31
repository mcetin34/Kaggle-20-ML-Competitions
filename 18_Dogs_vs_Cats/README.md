# Dogs vs Cats – CNN

## Overview
Binary image classification using a convolutional neural network (CNN).

## Dataset
[Kaggle – Dogs vs Cats](https://www.kaggle.com/competitions/dogs-vs-cats)

- Labeled images: 25,000 (20,000 training, 5,000 validation)
- Competition test images: 12,500
- Input: 128 × 128 RGB images
- Classes: Cat (0), Dog (1)

## Methodology
- Stratified 80/20 split
- Batch loading, resizing and normalization using ImageDataGenerator
- Three convolutional blocks (32, 64, 128 filters), max pooling, flattening, dense layer and dropout
- Sigmoid output, Adam optimizer and binary crossentropy
- Early stopping based on validation loss
- Classification report and confusion matrix

## Results
| Metric | Value |
|---|---:|
| Validation accuracy | 84.92% |
| Validation loss | 0.3635 |
| Macro F1-score | 0.85 |
| Correct predictions | 4,246 / 5,000 |
| Incorrect predictions | 754 |
| Kaggle score | Unverified |

The validation set was also used for early stopping and is not an independent test set. Results may vary on retraining.

## Usage
Install dependencies with `pip install -r requirements.txt`. Download `train.zip` and `test1.zip` from Kaggle, place them alongside the notebook and run the cells. GPU acceleration is recommended. The notebook generates `submission.csv` with `id` and `label` columns.

## Data and licensing
Raw competition data, submission files and model weights are not distributed. Follow the competition rules. The repository MIT license applies to original code and documentation only.

Educational use only.
