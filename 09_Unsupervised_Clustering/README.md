# Unsupervised Clustering | K-Means & PCA

Project 09 of Kaggle-20-ML-Competitions.

A machine learning project exploring unlabeled tabular data from the Kaggle Tabular Playground Series – July 2022.

## Workflow
- Exploratory data analysis and standardization
- Elbow Method and Silhouette Score (k=2–10 for silhouette)
- Final K-Means model and cluster distribution
- Two-dimensional PCA visualization
- Kaggle submission generation

## Results
| Metric | Result |
|---|---:|
| Observations | 98,000 |
| Features | 29 |
| Selected clusters | 2 |
| Silhouette Score (5,000-sample evaluation) | 0.0411 |
| Cluster 0 | 38,397 |
| Cluster 1 | 59,603 |

The low silhouette score indicates weak cluster separation. The initial submission contained only placeholder zero labels and scored 0.00000. The notebook now maps cluster labels by ID before export; the corrected submission score is not yet verified.

## Run locally
1. Download `data.csv` and `sample_submission.csv` from the [competition](https://www.kaggle.com/competitions/tabular-playground-series-jul-2022/data) and place them beside the notebook.
2. Install dependencies: `pip install -r requirements.txt`.
3. Open `Unsupervised_Clustering.ipynb` in Jupyter and run all cells to generate `submission.csv`.

The package does not distribute raw data, submissions, or model weights. The repository license covers original code and documentation, not third-party data. Follow the official competition rules.
