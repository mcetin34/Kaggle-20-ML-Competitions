# Software Defect Pattern Clustering

Project 08 of Kaggle-20-ML-Competitions.

## Objective

Discover groups of software modules using 21 code metrics without defect labels, then compare the clusters with observed defect rates. A separate binary classification experiment targets the official Kaggle competition.

Data: [Binary Classification with a Software Defects Dataset](https://www.kaggle.com/competitions/playground-series-s3e23/data). The dataset and competition are credited to Kaggle and their original data providers; consult the official competition rules before use.

## Clustering results

K-Means was fitted to 101,763 records after standardization. The three-cluster solution achieved the best sampled silhouette score among candidates 3–5 (0.5542; 5,000 records). PCA was used for visualization (68.28% explained variance in two components).

| Cluster | Records | Mean LOC | Mean branch count | Mean complexity | Observed defect rate |
|---|---:|---:|---:|---:|---:|
| 0 | 88,321 | 25.76 | 6.95 | 4.00 | 17.29% |
| 1 | 12,728 | 97.99 | 25.80 | 13.59 | 57.06% |
| 2 | 714 | 389.10 | 83.25 | 45.68 | 73.81% |

Associations are descriptive, not causal or independently validated risk estimates.

## Classification results

| Classifier | Validation ROC-AUC |
|---|---:|
| Gradient Boosting | 0.792415 |
| AdaBoost | 0.787781 |
| XGBoost | 0.784308 |
| Logistic Regression | 0.780551 |
| Random Forest | 0.773945 |
| Naive Bayes | 0.771556 |
| Extra Trees | 0.766873 |
| KNN | 0.723846 |
| Decision Tree | 0.609638 |

Gradient Boosting: accuracy 0.8139, precision 0.6523, recall 0.3835, F1 0.4830. A stratified 80/20 split was used; scores are local validation results, not confirmed Kaggle scores. The final model was refitted and predicted positive-class probabilities for all 67,842 competition test records.

## Reproduce

1. Download the data from the official competition page after accepting its rules.
2. Place train.csv, test.csv and sample_submission.csv alongside the notebook when running locally; standard Kaggle input paths are also supported.
3. Install dependencies: `pip install -r requirements.txt`.
4. Run the English notebook from top to bottom to regenerate charts, metrics and submission.csv.

The package does not distribute raw data, submissions, or model weights. The repository license covers original code and documentation, not third-party data.
