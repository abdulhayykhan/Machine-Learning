# Lab # 05: Random Forest Classifier

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To understand the concept of ensemble learning and implement a Random Forest Classifier, and to compare its performance with a single Decision Tree.

## Abstract

A single decision tree can overfit the training data and give unstable predictions. Random Forest solves this problem by combining many decision trees and taking a majority vote, which usually gives more accurate and stable results. In this lab, a Random Forest Classifier with 100 trees was trained on the Breast Cancer dataset to classify tumors as malignant or benign. The data was split into 70 percent training and 30 percent testing sets with stratification. The Random Forest achieved 93.57 percent accuracy, compared with 91.81 percent for a single Decision Tree trained on the same split. This shows that ensemble learning improves performance over a single tree.

## Theoretical Background

### 1. Ensemble Learning

Ensemble learning combines multiple models to produce a better prediction than any single model alone. Instead of relying on one decision tree, which may overfit or make mistakes on certain samples, an ensemble averages the decisions of many models. The individual errors tend to cancel out, giving a more reliable final prediction.

### 2. Random Forest

Random Forest is an ensemble method made of many decision trees. Each tree is trained on a random bootstrap sample of the training data, meaning samples are drawn randomly with replacement. At each split, only a random subset of features is considered. These two sources of randomness make the trees different from each other, which is important because averaging similar trees gives little benefit.

For classification, the final prediction is decided by majority voting among all the trees. For regression, the predictions of the trees are averaged.

### 3. Key Parameters

- **n_estimators**: The number of trees in the forest. More trees generally give more stable predictions, at the cost of more computation. In this lab, 100 trees were used.
- **max_depth**: The maximum depth of each tree. Limiting the depth can reduce overfitting.
- **min_samples_split**: The minimum number of samples required to split a node.
- **max_features**: The number of features considered at each split.

### 4. Advantages and Limitations

Advantages:

- More accurate and stable than a single decision tree.
- Handles high dimensional data well.
- Does not require feature scaling.
- Provides feature importance scores.

Limitations:

- Less interpretable than a single decision tree, because the decision comes from many trees.
- Slower to train and predict when the number of trees is large.
- Uses more memory than a single tree.

## Dataset

The Breast Cancer dataset from `sklearn.datasets` was used in this lab. It contains 569 samples with 30 numeric features computed from digitized images of breast mass cell nuclei. The target variable has two classes:

| Class | Label | Samples |
| --- | ---: | ---: |
| Malignant | 0 | 212 |
| Benign | 1 | 357 |

The dataset had no missing values and no categorical columns, so no imputation or encoding was needed.

## Lab Tasks

1. Loaded the Breast Cancer dataset and prepared the features and target.
2. Applied data preprocessing by checking for missing values. None were found.
3. Split the dataset into training and testing sets using a 70/30 split with stratification, giving 398 training samples and 171 testing samples.
4. Trained a Random Forest Classifier with 100 trees on the training data.
5. Made predictions on the test set.
6. Evaluated performance using accuracy, precision, recall, and F1 score.
7. Visualized the confusion matrix as a heatmap.
8. Trained a single Decision Tree on the same split and compared its performance with the Random Forest.

## Results

| Metric | Single Decision Tree | Random Forest |
| --- | ---: | ---: |
| Accuracy | 0.9181 | 0.9357 |
| Precision | 0.9346 | 0.9444 |
| Recall | 0.9346 | 0.9533 |
| F1 Score | 0.9346 | 0.9488 |

The Random Forest confusion matrix on the 171 test samples was:

```text
[[ 58,   6],
 [  5, 102]]
```

Out of 64 malignant samples, 58 were correctly identified and 6 were predicted as benign. Out of 107 benign samples, 102 were correctly identified and 5 were predicted as malignant. The 6 malignant cases predicted as benign are the more serious errors in a medical setting, because those patients could miss timely treatment.

The Random Forest performed better than the single Decision Tree on every metric. This is expected, because averaging the votes of 100 trees trained on different bootstrap samples and feature subsets reduces the variance and overfitting that affect a single tree.

## Conclusion

In this lab, a Random Forest Classifier was implemented on the Breast Cancer dataset and compared with a single Decision Tree. The Random Forest achieved 93.57 percent accuracy and an F1 score of 0.9488, better than the single tree on all metrics. This confirms that ensemble learning through bagging and majority voting produces a more accurate and stable classifier than one decision tree alone.

## Lab Outcomes

- Understood the concept of ensemble learning and how Random Forest combines multiple decision trees.
- Learned the role of bootstrap sampling and random feature selection in building diverse trees.
- Implemented a Random Forest Classifier and evaluated it using accuracy, precision, recall, and F1 score.
- Visualized and interpreted a confusion matrix.
- Compared an ensemble model with a single Decision Tree on the same data split.

## Files

- [lab05.ipynb](lab05.ipynb)
- [Lab05.pdf](Lab05.pdf)

## Technologies

Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.
