## Purpose of the Lab

The purpose of this lab was to explore and compare two clustering algorithms, 
K-Means and K-Medoids, using the Wine dataset from scikit-learn. The goal 
was to analyze how each algorithm groups data points and to evaluate the 
quality of clustering using performance metrics such as the Silhouette Score 
and Adjusted Rand Index (ARI).

## Key Insights

Both algorithms successfully identified three clusters in the dataset. 
K-Means produced compact and well-separated clusters by minimizing 
within-cluster variance using centroids. K-Medoids, which selects actual 
data points as cluster centers, showed greater robustness to potential 
outliers.

Based on the Silhouette Score and ARI values, I observed that 
[K-Means / K-Medoids] achieved slightly better cluster definition. 
The visual comparison using PCA revealed differences in cluster 
shape and positioning, with K-Means forming more spherical clusters 
and K-Medoids showing slightly different boundaries due to medoid selection.

## Challenges and Decisions

One challenge encountered during the lab was ensuring proper feature 
scaling, since clustering algorithms are sensitive to differences in 
feature magnitude. I applied z-score normalization to standardize the 
dataset before clustering. Additionally, implementing K-Medoids required careful setup due to 
environment compatibility considerations. Once configured, both models 
were evaluated consistently using the same metrics to ensure fair comparison.
