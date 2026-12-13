# Lab # 08: K-Nearest Neighbors (KNN) Classifier

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To understand the K-Nearest Neighbors algorithm and implement a KNN classifier, and to study how the value of K affects classification performance.

## Abstract

K-Nearest Neighbors is a simple classification algorithm based on the idea that similar data points belong to the same class. In this lab, a KNN classifier was trained on the Breast Cancer dataset to classify tumors as malignant or benign. The features were standardized, which is essential for a distance based algorithm, and the data was split into 80 percent training and 20 percent testing sets with stratification. The classifier was tested with K values of 3, 5, and 7. K = 3 performed best with 98.25 percent accuracy and an F1 score of 0.9863, correctly identifying all 72 benign samples in the test set. This shows that KNN works very well on this dataset when features are properly scaled, and that the choice of K noticeably affects the results.

## Theoretical Background

### 1. K-Nearest Neighbors Algorithm

K-Nearest Neighbors, or KNN, classifies a new data point by looking at the K closest points in the training data and assigning the class that appears most often among those neighbors. It is called a lazy learning algorithm because it does not build an explicit model during training. It simply stores the training data, and all computation happens at prediction time when distances to the stored points are calculated.

### 2. Distance Metrics

Closeness between points is measured using a distance metric. The most common is Euclidean distance, the straight line distance between two points:

```text
distance = sqrt((x1 - x2)^2 + (y1 - y2)^2 + ...)
```

Other metrics include Manhattan distance, which sums the absolute differences along each dimension, and Minkowski distance, which generalizes both. This lab used the default Euclidean distance.

### 3. Choosing the Value of K

The value of K controls how many neighbors vote on the prediction:

- **Small K**, such as K = 1 or K = 3, makes the decision boundary follow the local structure of the data closely. This can capture fine patterns but is sensitive to noise and outliers, which can lead to overfitting.
- **Large K** smooths the decision boundary by considering more neighbors. This reduces the effect of noise but can miss local patterns and lead to underfitting, especially near class boundaries.

Odd values of K are often preferred in binary classification to avoid tied votes. In practice, K is selected by testing several values and comparing performance, as done in this lab.

### 4. Importance of Feature Scaling

KNN is based entirely on distances, so features with large values dominate the distance calculation. In the Breast Cancer dataset, mean area is measured in hundreds while mean smoothness is below 1. Without scaling, the area feature would almost completely decide the neighbors. Standardizing all features with StandardScaler gives every feature equal weight in the distance calculation, which is essential for KNN to work correctly.

### 5. Advantages and Limitations

Advantages:

- Simple to understand and implement.
- No training phase, and it naturally handles multi-class problems.
- Makes no assumptions about the shape of the decision boundary.

Limitations:

- Slow at prediction time on large datasets, because distances to all training points must be computed.
- Sensitive to irrelevant features and to the choice of K.
- Requires feature scaling, and performance drops in high dimensional spaces, a problem known as the curse of dimensionality.

## Dataset

The Breast Cancer dataset from `sklearn.datasets` was used in this lab. It contains 569 samples with 30 numeric features computed from digitized images of breast mass cell nuclei. The target variable has two classes:

| Class | Label | Samples |
| --- | ---: | ---: |
| Malignant | 0 | 212 |
| Benign | 1 | 357 |

The dataset had no missing values.

## Lab Tasks

### Task 1: Import Libraries and Load the Dataset

1. Loaded the Breast Cancer dataset and explored its shape, missing values, and target classes.

### Task 2: Preprocess the Dataset

1. Checked for missing values. None were found, and mean imputation was applied as a safeguard.

### Task 3: Split the Dataset and Standardize Features

1. Split the data into training and testing sets using an 80/20 split with stratification, giving 455 training samples and 114 testing samples.
2. Standardized the features using StandardScaler fitted on the training set.

### Task 4: Train KNN with Different Values of K

1. Trained KNN classifiers with K = 3, K = 5, and K = 7.
2. Evaluated each value of K using accuracy, precision, recall, and F1 score.

### Task 5: Make Predictions and Evaluate Performance

1. Selected the best K value based on accuracy and retrained the model.
2. Made predictions on the test set and compared actual and predicted values.

### Task 6: Visualize the Confusion Matrix

1. Plotted the confusion matrix for the best K value.

### Task 7: Compare Accuracy for Different K Values

1. Plotted accuracy against the value of K to visualize how performance changes.

## Results

| K | Accuracy | Precision | Recall | F1 Score |
| ---: | ---: | ---: | ---: | ---: |
| 3 | 0.9825 | 0.9730 | 1.0000 | 0.9863 |
| 5 | 0.9561 | 0.9589 | 0.9722 | 0.9655 |
| 7 | 0.9737 | 0.9600 | 1.0000 | 0.9796 |

The best value was **K = 3**, with 98.25 percent accuracy. Its confusion matrix on the 114 test samples was:

```text
[[40,  2],
 [ 0, 72]]
```

All 72 benign samples were correctly identified, and 40 of the 42 malignant samples were correctly identified. The 2 errors were malignant tumors predicted as benign, which is the more serious error in a medical setting. Increasing K to 5 reduced accuracy to 95.61 percent, while K = 7 recovered to 97.37 percent but still stayed below K = 3. This shows that on this dataset, a smaller neighborhood captures the local class structure better, and that K should be tuned rather than assumed.

## Conclusion

In this lab, a K-Nearest Neighbors classifier was implemented on the Breast Cancer dataset after standardizing the features. Testing K values of 3, 5, and 7 showed that K = 3 gave the best performance with 98.25 percent accuracy and an F1 score of 0.9863. This lab shows that KNN is a simple yet effective classifier, that feature scaling is essential for distance based algorithms, and that the choice of K has a direct effect on accuracy.

## Lab Outcomes

- Understood the working of the K-Nearest Neighbors algorithm and majority voting.
- Learned how distance metrics are used to find the nearest neighbors.
- Studied the effect of the value of K on overfitting, underfitting, and accuracy.
- Applied feature standardization and understood why it is essential for KNN.
- Evaluated the classifier using accuracy, precision, recall, F1 score, and a confusion matrix.

## Files

- [lab08.ipynb](lab08.ipynb)
- [Lab08.pdf](Lab08.pdf)

## Technologies

Python, Pandas, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.
