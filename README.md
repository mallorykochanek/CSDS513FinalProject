# README: K-Means Clustering Initialization Analysis

This project compares the performance of the K-means clustering algorithm on a standardized two-dimensional subspace (`flavanoids` vs. `proline`) of the Wine dataset under different centroid initialization schemes (`k-means++` vs. `random`).

### 1. Dependencies
This notebook is self-contained and runs on standard Google Colab runtimes. It requires the following Python packages:
- `numpy`
- `pandas`
- `scikit-learn` (for dataset loading, preprocessing, and K-means models)
- `matplotlib` (for static plotting)
- `seaborn` (for pairwise scatter visualization)

### 2. Data Access
The analysis uses the classic **Wine Dataset**, which is loaded programmatically directly from Scikit-Learn's built-in datasets repository (`sklearn.datasets.load_wine`). No external downloads are required.

### 3. How to Reproduce Results
For the k-means++ and random initialization methods, we used random_state=21 and random_state=65, respectively.
