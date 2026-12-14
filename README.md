# Customer Segmentation with DBSCAN

Can density-based clustering find meaningful customer groups without using the existing labels? This project applies DBSCAN to 8,068 customer profiles and checks whether it recovers the four segments (A–D) that the dataset already provides.

## Tools

Python · pandas · scikit-learn (StandardScaler, PCA, NearestNeighbors, DBSCAN) · kneed · matplotlib · seaborn

## Data

[Customer Segmentation – Kaggle](https://www.kaggle.com/datasets/kaushiksuresh147/customer-segmentation) (`Train.csv`): 8,068 customers, 9 features after dropping `ID` and the `Segmentation` label (gender, marital status, age, graduation, profession, work experience, spending score, family size, `Var_1`). The data is not stored in this repo.

## Approach

1. Imputed missing values: mode for categorical columns, median for numeric ones.
2. Encoded categories (label encoding; manual ordinal mapping for `Spending_Score` and `Var_1`) and standardized all features.
3. Ran PCA (7 components ≈ 90% variance) and clustered on the first 3 components.
4. Chose `eps` with a nearest-neighbour distance plot and the knee point (`kneed`); set `minPts = 2 × dimensions`.

## Results

| Parameter / output | Value |
|---|---|
| eps | 0.44 |
| minPts | 14 |
| Clusters found | 3 |
| Noise points | 352 (4.4%) |

**Main finding:** DBSCAN did not reproduce the four A–D segments. One cluster holds roughly 7,500 customers (about 93%, read from the count plots). The other two are small (about 100 customers each): married, non-graduate, mostly lawyers, separated by spending score (low vs. high).

## Known limitations

- `Profession` (9 nominal categories) was label-encoded, which imposes an order that does not exist. The notebook text says one-hot encoding, but the code uses `LabelEncoder`. `Var_1` is an anonymised category and was also treated as ordinal.
- Clustering used only 3 principal components (about 53% of variance), although 7 were kept. `minPts = 14` and `k = 13` were computed from 7 dimensions, not the 3 actually clustered.
- `eps` was read from the distance to the 1st nearest neighbour (`distances[:, 1]`), not the k-th, so it is not the standard k-distance plot.
- Most features are categorical, so the data forms dense pockets of identical category combinations. DBSCAN mainly separated those pockets rather than finding broad customer segments.
- No validation metric (e.g. silhouette, DBCV) and no comparison with the A–D labels (e.g. Adjusted Rand Index).
- The cluster descriptions in the notebook's conclusion do not fully match the count plots (the Cluster 1 description fits Cluster 0). The summary above follows the plots.
- The notebook loads data from a Google Drive link. If the link stops working, download `Train.csv` from Kaggle and change the path in the first cell.

## Project structure

```
customer-segmentation-dbscan/
├── README.md
├── .gitignore
└── notebooks/
    └── customer_segmentation_dbscan.ipynb
```

## Course info

Data Mining Project, Universitas Airlangga. Group project (6 members).
**My part:** helped find the dataset and contributed to the notebook and the report.