# Bank Transaction Clustering

Unsupervised clustering of bank transactions using PCA and DBSCAN, to find groups of similar transactions and surface unusual ones.

**Notebook:** [`bank-transactions-clustering.ipynb`](dbscan_bank_transaction.ipynb) (renders directly on GitHub, with all outputs saved)

## Summary

- **Question:** do bank transactions fall into natural behavioural groups, and which transactions sit outside them?
- **Method:** standardise the features, reduce them with PCA, cluster with DBSCAN, then profile each cluster on the original features.
- **Result:**

    - There is a main population and a small high-login-attempts group, plus a few outliers.
    - Age and balance exhibits a bimodality but no clean separation. Otherwise, age, balance, amount and duration show no cluster structure.
    - There may be some trends in the high-login-attempts data. Apply Isolation Forest and compare its results with DBSCAN results.

## Dataset

[`bank_transactions_data.csv`](bank_transactions_data.csv): Synthetic bank transactions consisting of 2,512 records. The features used:

| Feature | Description                              |
|---|------------------------------------------|
| `TransactionAmount` | Value of the transaction                 |
| `CustomerAge` | Age of the customer                      |
| `TransactionDuration` | Time taken by the transaction in seconds |
| `LoginAttempts` | Number of login attempts                 |
| `AccountBalance` | Account balance                          |
| `TransactionType` | Transaction type                         |
| `Channel` | Where the transaction was done on        |

## Approach

1. **Prepare the data.** One-hot encode the categorical fields and standardise the continuous features so no feature dominates through its scale.
2. **Reduce with PCA.** A first pass projected the data onto 2 principal components, which allows the structure to be plotted.
3. **Cluster with DBSCAN.** DBSCAN needs no preset number of clusters and labels points that fit no cluster as noise (label `-1`). Parameters: `eps = [value]`, `min_samples = [value]` chosen using a k-distance plot.
4. **Repeat without the channel indicators**, using enough principal components for 85% variance. DBSCAN then produced clusters `-1`, `0` and `1`.
5. **Profile the clusters** on the original scaled features and inspect pairplots coloured by cluster.

## Results

| Cluster | Size | What characterises it |
|---|---:|---|
| `-1` (noise / outliers) | 8 | unusually high login-attempts |
| `0` | 2090 | Main population, possible two distinct groups: age, balance but no clear separation |
| `1` | 114 | High login-attempts |

[`PCA Pair Plot`](images/pca_pair_plot_cont_feat.jpg)

## Limitations

- The data has no labels, so the clusters are descriptive. Nothing here shows that the outliers are fraudulent, and unusual does not mean suspicious.
- DBSCAN results depend strongly on `eps` and `min_samples`, and different choices can change the number of clusters.
- Results are specific to this dataset and its feature set, and were not validated on other data.

## Possible next steps

- Quantify cluster quality (for example the silhouette score) and test how stable the clusters are across parameter choices.
- Compare with other methods, such as Isolation Forest or Local Outlier Factor, for outlier detection.

## Running it

The notebook is readable on GitHub without installing anything. To run it yourself:

```bash
pip install -r requirements.txt
jupyter notebook dbscan_bank_transaction.ipynb
```

Or open it in Google Colab: `https://colab.research.google.com/github/gitonthecloud/bank-transactions-clustering/blob/main/dbscan_bank_transaction.ipynb`

## Repository contents

```
bank-transactions-clustering/
├── bank_transactions_data.csv      # dataset
├── dbscan_bank_transaction.ipynb   # analysis, with outputs saved
├── images/                         # plots used in this README
├── README.md
└── requirements.txt
```

This project was developed with AI assistance. I reviewed the analysis and can explain each step.

## Licence

© 2026 Swee Hing Lee (All rights reserved)

This repository is publicly viewable for portfolio and evaluation purposes only; it is not open source.