# Digit Recognizer – CNN

## Overview
Multiclass classification of handwritten digits using a Convolutional Neural Network (CNN).

## Dataset
[Kaggle – Digit Recognizer](https://www.kaggle.com/competitions/digit-recognizer)

- Training images: 42,000
- Competition test images: 28,000
- Image size: 28 × 28 grayscale pixels
- Classes: 10 (digits 0–9)

## Methodology
- Pixel normalization to [0, 1] and reshaping into image tensors
- Stratified 80/20 train-validation split
- Two convolutional layers (32 and 64 filters), max pooling, flattening, a 128-unit dense layer, dropout and a 10-unit softmax output
- Adam optimizer, sparse categorical crossentropy and early stopping
- Confusion matrix and misclassified image analysis

## Results
| Metric | Value |
|---|---:|
| Validation accuracy | 0.98976 |
| Validation loss | 0.03671 |
| Correct predictions | 8,314 / 8,400 |
| Incorrect predictions | 86 |
| Kaggle score | Unverified |

The validation set was also used for early stopping; it is not an independent test set. Results may vary when retraining.

## Usage
Install dependencies with `pip install -r requirements.txt`, download the competition data from Kaggle, place `train.csv` and `test.csv` alongside the notebook, and run the notebook. It generates a submission with `ImageId` and `Label` columns.

## Data and licensing
Raw competition data, submission files and model weights are not distributed. Follow the competition rules. The repository MIT license applies to original code and documentation only.

Educational use only.
