# Movie Review Sentiment Analysis – NLP

Project 20 of the Kaggle-20-ML-Competitions portfolio.

## Objective
Classify movie reviews as positive or negative using TF-IDF and Logistic Regression.

## Dataset
[Bag of Words Meets Bags of Popcorn](https://www.kaggle.com/competitions/word2vec-nlp-tutorial)

25,000 labeled reviews, equally divided between positive and negative classes.

## Workflow
- Exploratory data analysis and text cleaning
- Stratified 80/20 train-validation split
- TF-IDF with unigrams and bigrams (20,000 maximum features)
- Logistic Regression and confusion matrix
- Generate predictions for the competition test set

## Validation results
| Metric | Value |
|---|---:|
| Accuracy | 88.86% |
| Macro F1 | 0.89 |
| Correct predictions | 4,443 / 5,000 |

These are validation results, not Kaggle leaderboard scores.

## Run locally
Install dependencies with `pip install -r requirements.txt`. Download `labeledTrainData.tsv.zip` and `testData.tsv.zip` from the competition data page and place them beside the notebook. Open the notebook in Jupyter and run all cells. The notebook creates `submission.csv`.

Educational project. Competition data is not included; see the repository license and Kaggle competition rules.
