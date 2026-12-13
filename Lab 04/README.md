# Lab # 04: Decision Tree Classifier

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To implement a Decision Tree Classifier on a dataset and evaluate its performance.

## Abstract

A Decision Tree is one of the simplest and most interpretable classification algorithms in machine learning. In this lab, a Decision Tree Classifier was trained on the Iris dataset to classify flowers into three species, setosa, versicolor, and virginica, using four measurements of the sepal and petal. The dataset was explored using a pair plot and a correlation heatmap, then split into 70 percent training and 30 percent testing sets. The decision tree achieved 100 percent accuracy on the test set. In the experimentation task, trees limited to a depth of 3 were compared using the gini and entropy criteria. Both reached 95.24 percent training accuracy, while the gini tree reached 100 percent test accuracy and the entropy tree reached 97.78 percent.

## Theoretical Background

### 1. Decision Tree

A Decision Tree is a supervised learning algorithm used for classification and regression. It works by splitting the data into smaller subsets based on feature values, forming a tree like structure of decisions:

- **Root Node**: The topmost decision point.
- **Internal Nodes**: Represent feature tests, such as petal length less than 2.45.
- **Branches**: Represent the outcomes of the tests.
- **Leaf Nodes**: Represent the final class labels.

To make a prediction, a sample starts at the root node, follows the branches based on its feature values, and reaches a leaf node that gives the predicted class. Because the decisions can be read as simple if-else rules, decision trees are easy to interpret.

### 2. Splitting Criteria

At each node, the tree chooses the feature and threshold that best separate the classes. Two common criteria are used to measure how mixed a node is:

- **Gini Impurity**: Measures the probability of wrongly classifying a randomly chosen sample. A value of 0 means the node is pure, containing samples of only one class.
- **Entropy**: Measures the disorder or randomness in a node. A value of 0 means the node is pure, and higher values mean the classes are more mixed.

Both criteria usually give similar results. Gini is slightly faster to compute, while entropy is based on information gain.

### 3. Overfitting and Underfitting

Decision trees can grow very deep and memorize the training data, which is called overfitting. Such a tree performs well on training data but poorly on unseen data. On the other hand, a tree that is too shallow may not capture the patterns in the data, which is called underfitting.

Parameters such as `max_depth` and `min_samples_split` control the size of the tree and help balance overfitting and underfitting.

### 4. Advantages and Limitations

Advantages:

- Easy to interpret and visualize.
- Handles both numerical and categorical data.
- Requires little data preprocessing, and feature scaling is not needed.

Limitations:

- Prone to overfitting if the tree grows too deep.
- Small changes in the data can produce a very different tree.
- Less accurate than ensemble methods such as Random Forest on complex data.

## Dataset

The Iris dataset from `sklearn.datasets` was used in this lab. It contains 150 samples of iris flowers, 50 samples of each species, with four numeric features:

| Feature | Description |
| --- | --- |
| sepal length (cm) | Length of the sepal |
| sepal width (cm) | Width of the sepal |
| petal length (cm) | Length of the petal |
| petal width (cm) | Width of the petal |

The target variable is the species, with three classes: setosa, versicolor, and virginica. The dataset had no missing values.

## Lab Tasks

### Task 1: Load Dataset

1. Loaded the Iris dataset from scikit-learn and converted it into a DataFrame with feature names, target labels, and species names.

### Task 2: Exploratory Data Analysis

1. Displayed the dataset shape, information, and statistical summary.
2. Plotted a pair plot of the features, colored by species, to see how the species separate.
3. Plotted a correlation heatmap of the four features.

### Task 3: Data Preprocessing

1. Split the dataset into training and testing sets using a 70/30 split.

### Task 4: Build Decision Tree Classifier

1. Trained a Decision Tree Classifier with the gini criterion on the training set.

### Task 5: Model Evaluation

1. Made predictions on the test data.
2. Evaluated the model using accuracy, a confusion matrix, and a classification report.

### Task 6: Experimentation

1. Trained decision trees with `max_depth=3` using the entropy and gini criteria.
2. Compared the training and testing accuracy of both trees to observe the effect of limiting the depth.

## Results

The decision tree classified all 45 test samples correctly, achieving **100 percent accuracy**.

| Class | Precision | Recall | F1 Score | Support |
| --- | ---: | ---: | ---: | ---: |
| setosa | 1.00 | 1.00 | 1.00 | 19 |
| versicolor | 1.00 | 1.00 | 1.00 | 13 |
| virginica | 1.00 | 1.00 | 1.00 | 13 |

Experimentation with trees limited to a depth of 3:

| Model | Training Accuracy | Testing Accuracy |
| --- | ---: | ---: |
| Decision Tree (Entropy, max_depth=3) | 95.24% | 97.78% |
| Decision Tree (Gini, max_depth=3) | 95.24% | 100.00% |

The Iris species are well separated by petal measurements, especially setosa, which is why even a shallow tree performs almost perfectly. Limiting the depth to 3 kept the tree simple without losing test accuracy in the gini case, showing that a smaller tree can generalize just as well on this dataset. On larger and noisier datasets, depth control becomes more important to avoid overfitting.

## Conclusion

In this lab, a Decision Tree Classifier was implemented on the Iris dataset and evaluated using accuracy, a confusion matrix, and a classification report. The model achieved 100 percent test accuracy, and the experimentation showed that both gini and entropy criteria perform similarly, with gini slightly ahead on this split. This lab shows that decision trees are simple, interpretable, and effective classifiers, while parameters like max_depth help control overfitting.

## Lab Outcomes

- Implemented a Decision Tree Classifier on a real dataset.
- Understood the structure of a decision tree, including root, internal, and leaf nodes.
- Compared the gini and entropy splitting criteria.
- Observed the effect of max_depth on training and testing accuracy.
- Evaluated a classifier using accuracy, a confusion matrix, and a classification report.

## Files

- [lab04.ipynb](lab04.ipynb)
- [Lab04.pdf](Lab04.pdf)

## Technologies

Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.
