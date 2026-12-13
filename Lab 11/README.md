# Lab # 11: Hierarchical Agglomerative Clustering

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To understand hierarchical clustering and implement Agglomerative Clustering, visualize the cluster hierarchy using a dendrogram, and evaluate the clusters against true labels.

## Abstract

Hierarchical clustering builds a tree of clusters by repeatedly merging the closest groups of data points, without needing the number of clusters to be fixed in advance. In this lab, Agglomerative Clustering with Ward linkage was applied to the Iris dataset after standardizing the features. A dendrogram was created to visualize how the 150 flowers merge step by step, and the data was then divided into 3 clusters of 71, 49, and 30 samples. Comparing the clusters with the true species gave an Adjusted Rand Index of 0.6153, showing that the algorithm recovered much of the natural species structure without using any labels. This is very close to the K-Means result on the same dataset in the previous lab.

## Theoretical Background

### 1. Hierarchical Clustering

Hierarchical clustering creates a hierarchy of clusters instead of a single flat grouping. There are two approaches:

- **Agglomerative (Bottom-Up)**: Starts with each data point as its own cluster, then repeatedly merges the two closest clusters until only one cluster remains. This is the approach used in this lab.
- **Divisive (Top-Down)**: Starts with all points in one cluster and repeatedly splits clusters until each point is separate.

Because the full merging history is recorded, the number of clusters can be chosen afterward by cutting the hierarchy at a suitable level.

### 2. Linkage Methods

When clusters contain multiple points, distance between clusters must be defined. This is done through a linkage method:

- **Single Linkage**: Distance between the two closest points of the clusters. Can produce long, chain like clusters.
- **Complete Linkage**: Distance between the two farthest points. Produces compact clusters.
- **Average Linkage**: Average distance between all pairs of points across the clusters.
- **Ward Linkage**: Merges the pair of clusters that causes the smallest increase in total within-cluster variance. It tends to produce compact, balanced clusters and was used in this lab.

### 3. Dendrogram

A dendrogram is a tree diagram that shows the order in which clusters were merged and the distance at which each merge happened. The height of a merge shows how different the merged clusters were. Large vertical gaps in the dendrogram suggest natural divisions in the data, and cutting the tree at a chosen height gives the final clusters. The dendrogram makes hierarchical clustering easy to interpret, because the whole cluster structure can be seen in one diagram.

### 4. Hierarchical Clustering vs. K-Means

K-Means requires the number of clusters K to be chosen before running, depends on random initialization, and assigns points to the nearest centroid. Hierarchical clustering is deterministic for a given linkage, does not require K in advance because the dendrogram shows the structure at every level, and can capture clusters of different shapes. However, it is slower and uses more memory on large datasets, because distances between all pairs of points are involved.

### 5. Feature Scaling

Hierarchical clustering is based on distances between points, so features with larger values would dominate the merging decisions. The Iris features were standardized with StandardScaler so that sepal and petal measurements contribute equally.

## Dataset

The Iris dataset from `sklearn.datasets` was used in this lab. It contains 150 samples of iris flowers, 50 samples of each species, with four numeric features:

| Feature | Description |
| --- | --- |
| sepal length (cm) | Length of the sepal |
| sepal width (cm) | Width of the sepal |
| petal length (cm) | Length of the petal |
| petal width (cm) | Width of the petal |

The true species labels, setosa, versicolor, and virginica, were not used during clustering. They were only used afterward to evaluate how well the clusters match the real species. The dataset had no missing values.

## Lab Tasks

### Task 1: Load and Explore Data

1. Loaded the Iris dataset and explored its shape, feature names, target classes, and missing values.

### Task 2: Data Preprocessing

1. Standardized the features using StandardScaler.

### Task 3: Create Dendrogram

1. Performed hierarchical linkage on the standardized data using Ward linkage.
2. Plotted the dendrogram to visualize the merging hierarchy.

### Task 4: Apply Agglomerative Clustering

1. Applied Agglomerative Clustering with 3 clusters and Ward linkage.
2. Added the cluster labels to the dataset and counted the samples in each cluster.

### Task 5: Visualize Clusters

1. Plotted the clusters using the first two standardized features, sepal length and sepal width.

### Task 6: Evaluation

1. Compared the clusters with the true species labels using the Adjusted Rand Index.

## Results

The 150 flowers were divided into 3 clusters:

| Cluster | Samples |
| --- | ---: |
| 0 | 71 |
| 1 | 49 |
| 2 | 30 |

Adjusted Rand Index against the true species: **0.6153**.

An ARI of 0.6153 shows a strong agreement between the clusters and the real species, well above the value of 0 expected from random clustering. The cluster of 49 samples corresponds closely to setosa, which is clearly separated from the other species by its small petals. Versicolor and virginica overlap in their measurements, so they are partly mixed across the remaining clusters, which is the same pattern seen with K-Means on this dataset in Lab 10, where the ARI was 0.6201. The two algorithms therefore recovered almost the same structure, with K-Means marginally ahead on this measure.

## Conclusion

In this lab, Hierarchical Agglomerative Clustering with Ward linkage was implemented on the Iris dataset. The dendrogram visualized the complete merging hierarchy, and cutting it into 3 clusters gave groups of 71, 49, and 30 samples with an Adjusted Rand Index of 0.6153 against the true species. This shows that hierarchical clustering can discover natural groups in data without labels, and that the dendrogram is a powerful tool for understanding cluster structure and choosing the number of clusters.

## Lab Outcomes

- Understood agglomerative and divisive hierarchical clustering.
- Learned linkage methods, especially Ward linkage, and how cluster distance is defined.
- Created and interpreted a dendrogram.
- Applied Agglomerative Clustering and visualized the resulting clusters.
- Evaluated clusters against true labels using the Adjusted Rand Index and compared the result with K-Means.

## Files

- [lab11.ipynb](lab11.ipynb)
- [Lab11.pdf](Lab11.pdf)

## Technologies

Python, NumPy, Pandas, Matplotlib, SciPy, Scikit-learn, Jupyter Notebook.
