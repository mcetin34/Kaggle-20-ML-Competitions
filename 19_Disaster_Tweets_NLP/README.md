# Disaster Tweets – NLP Classification

Project 19 | [Kaggle-20-ML-Competitions](../README.md)

[View notebook on Kaggle](https://www.kaggle.com/code/muratcet/disaster-tweets-nlp)

## Overview
This educational project classifies tweets as disaster-related (1) or non-disaster-related (0) using TF-IDF and Logistic Regression.

## Workflow
- Exploratory data analysis and target distribution
- Removal of duplicate texts and conflicting labels
- Basic text preprocessing
- Stratified 80/20 train-validation split
- TF-IDF vectorization (unigrams and bigrams)
- Logistic Regression classification
- Accuracy, F1 score, classification report and confusion matrix
- Kaggle submission generation

## Baseline results
| Metric | Original baseline experiment |
|---|---:|
| Accuracy | 79.16% |
| F1 score | 0.7234 |

These are historical validation results from the original baseline experiment. The simplified notebook has not been rerun here; its results may differ. No Kaggle score is claimed for this Logistic Regression submission.

## Dataset
Download `train.csv` and `test.csv` from the [Kaggle Disaster Tweets competition](https://www.kaggle.com/competitions/nlp-getting-started/data) and place them beside the notebook. Competition data is not redistributed in this repository.

## Getting started
```bash
pip install -r requirements.txt
jupyter notebook Disaster_Tweets_NLP_Basic.ipynb
```
Alternatively, open the notebook in Google Colab, upload the CSV files and run all cells. A CPU is sufficient. The final cell generates `submission.csv`.

## Technologies
Python, Pandas, scikit-learn, Matplotlib, Seaborn, Jupyter Notebook.

## Limitations
This is an educational baseline, not a validated emergency monitoring system. Exact duplicate texts are removed before splitting; similar or normalized duplicate texts may still occur across splits.
