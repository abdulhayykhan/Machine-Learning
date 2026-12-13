# Lab # 10: K-Means Clustering

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To understand unsupervised learning and implement K-Means clustering for customer segmentation, using the elbow method to determine the optimal number of clusters.

## Abstract

Clustering is an unsupervised learning technique that groups similar data points together without using labeled data. In this lab, K-Means clustering was applied to the Mall Customer Segmentation dataset to group 200 customers based on their annual income and spending score. The features were standardized, and the elbow method was used to select the number of clusters, giving K = 5. The resulting segments clearly separate customers into groups such as high income high spending, high income low spending, low income high spending, low income low spending, and average customers. The clustering achieved a silhouette score of 0.5547, showing reasonably well separated clusters. K-Means was also applied to the labeled Iris dataset as an extra evaluation, where it recovered the three species with an Adjusted Rand Index of 0.6201, perfectly isolating setosa.

## Theoretical Background

### 1. Unsupervised Learning and Clustering

In unsupervised learning, the data has no labels, and the algorithm must find hidden structure on its own. Clustering groups data points so that points within a cluster are similar to each other and different from points in other clusters. Common applications include customer segmentation, document grouping, image compression, and anomaly detection.

### 2. K-Means Algorithm

K-Means divides the data into K clusters, where K is chosen in advance. The algorithm works in repeating steps:

1. Initialize K cluster centers, called centroids, usually at random data points.
2. Assign each data point to the nearest centroid, based on Euclidean distance.
3. Recalculate each centroid as the mean of the points assigned to it.
4. Repeat the assignment and update steps until the centroids stop moving or a maximum number of iterations is reached.

The final clusters minimize the total squared distance between points and their centroids. Because the result depends on the initial centroids, the algorithm is usually run several times with different initializations and the best result is kept. In this lab, `n_init=10` was used, meaning 10 runs with different starting points.

### 3. Choosing K with the Elbow Method

The value of K strongly affects the result. The elbow method plots the inertia, which is the sum of squared distances from points to their centroids, against different values of K. Inertia always decreases as K increases, but after a certain point the improvement becomes small. The point where the curve bends like an elbow is chosen as a good value of K. In this lab, inertia was calculated for K from 1 to 10, and the elbow indicated K = 5.

### 4. Evaluating Clusters

Since there are no true labels in clustering, special metrics are used:

- **Inertia**: The sum of squared distances from points to their centroids. Lower means tighter clusters, but it always improves with more clusters, so it cannot be used alone to compare different K.
- **Silhouette Score**: Measures how similar a point is to its own cluster compared with other clusters. It ranges from -1 to 1. Values close to 1 mean well separated clusters, values near 0 mean overlapping clusters.
- **Adjusted Rand Index (ARI)**: Used when true labels are available, as in the Iris dataset. It measures agreement between clusters and true classes, adjusted for chance. A value of 1 means perfect agreement.

### 5. Feature Scaling

K-Means is based on Euclidean distance, so features with larger values dominate the clustering. Annual income in this dataset ranges up to about 137 while spending score ranges from 1 to 100, so the features were standardized with StandardScaler to give both equal weight.

## Dataset

The Mall Customer Segmentation dataset was used in this lab. It contains 200 customers with the following columns:

| Column | Description |
| --- | --- |
| CustomerID | Unique customer identifier |
| Gender | Male or Female |
| Age | Age of the customer |
| Annual Income (k$) | Annual income in thousands of dollars |
| Spending Score (1-100) | Score assigned by the mall based on spending behavior |

The two features selected for clustering were Annual Income and Spending Score, because they directly describe customer value and behavior. The dataset had no missing values.

## Lab Tasks

### Task 1: Load the Dataset

1. Loaded the Mall Customer Segmentation dataset and explored its shape, columns, and missing values.

### Task 2: Data Preprocessing

1. Selected Annual Income and Spending Score as the clustering features.
2. Standardized the features using StandardScaler.

### Task 3: Determine the Optimal Number of Clusters

1. Calculated inertia for K values from 1 to 10.
2. Plotted the elbow curve and selected K = 5.

### Task 4: Implement K-Means Clustering

1. Trained K-Means with K = 5 and assigned each customer to a cluster.
2. Counted the number of customers in each cluster.

### Task 5: Visualize the Clusters

1. Plotted the clusters in 2D with standardized income and spending score, marking the centroids.

### Task 6: Evaluate the Clustering

1. Calculated inertia and silhouette score for the mall customer clusters.
2. Applied K-Means with K = 3 to the labeled Iris dataset and compared the clusters with the true species using the Adjusted Rand Index and a cross-tabulation.

### Task 7: Analyze Customer Segments

1. Calculated the average annual income and spending score of each cluster to interpret the segments.

## Results

The 200 customers were divided into 5 clusters:

| Cluster | Customers | Avg Annual Income (k$) | Avg Spending Score | Segment |
| --- | ---: | ---: | ---: | --- |
| 0 | 81 | 55.30 | 49.52 | Average income, average spending |
| 1 | 39 | 86.54 | 82.13 | High income, high spending |
| 2 | 22 | 25.73 | 79.36 | Low income, high spending |
| 3 | 35 | 88.20 | 17.11 | High income, low spending |
| 4 | 23 | 26.30 | 20.91 | Low income, low spending |

Clustering quality:

| Metric | Value |
| --- | ---: |
| Number of Clusters | 5 |
| Inertia | 65.5684 |
| Silhouette Score | 0.5547 |

A silhouette score of 0.5547 indicates reasonably well separated clusters. The largest segment is the average customer group with 81 customers. The high income high spending segment, cluster 1, is the most valuable group for the mall, while the high income low spending segment, cluster 3, is the group that marketing efforts should target to increase spending.

Extra evaluation on the Iris dataset with K = 3 gave an Adjusted Rand Index of 0.6201. All 50 setosa flowers were placed in a single cluster, while versicolor and virginica overlapped, with 39 versicolor and 14 virginica in one cluster and 11 versicolor and 36 virginica in another. This matches the known structure of the Iris dataset, where setosa is clearly separated and the other two species overlap.

## Conclusion

In this lab, K-Means clustering was implemented for mall customer segmentation. The elbow method selected K = 5, and the resulting clusters formed five clear and interpretable customer segments based on income and spending behavior, with a silhouette score of 0.5547. The extra Iris experiment showed that K-Means can recover natural groups in data even without labels, perfectly isolating setosa. This lab shows that clustering is a practical tool for customer segmentation and market analysis, where businesses can design different strategies for each segment.

## Lab Outcomes

- Understood unsupervised learning and the difference between clustering and classification.
- Implemented the K-Means algorithm and understood centroid initialization, assignment, and update steps.
- Used the elbow method to determine the optimal number of clusters.
- Evaluated clustering using inertia and silhouette score.
- Interpreted customer segments and compared clusters with true labels using the Adjusted Rand Index.

## Files

- [lab10.ipynb](lab10.ipynb)
- [Lab10.pdf](Lab10.pdf)

## Technologies

Python, Pandas, Matplotlib, Scikit-learn, Jupyter Notebook.
