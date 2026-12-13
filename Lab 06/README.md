# Lab # 06: Support Vector Machine (SVM) Classifier

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To understand the concept of the Support Vector Machine and implement an SVM classifier, using grid search to find the optimal parameters.

## Abstract

The Support Vector Machine is a powerful classification algorithm that separates classes by finding the boundary with the maximum margin between them. In this lab, an SVM classifier was trained on the Breast Cancer dataset to classify tumors as malignant or benign. The features were standardized inside a pipeline, and GridSearchCV with 5-fold cross-validation was used to search over the regularization parameter C, the kernel type, and gamma. The best parameters found were a linear kernel with C = 0.1, giving a cross-validation accuracy of 97.80 percent. On the test set, the model achieved 98.25 percent accuracy with only 2 wrong predictions out of 114 samples.

## Theoretical Background

### 1. Support Vector Machine

A Support Vector Machine finds the hyperplane that best separates the classes in the feature space. Among all possible separating hyperplanes, SVM chooses the one with the maximum margin, where the margin is the distance between the hyperplane and the nearest data points of each class. A larger margin generally means better generalization to unseen data.

The data points closest to the hyperplane, which define the margin, are called support vectors. Only these points influence the position of the boundary, which makes SVM efficient even on large datasets.

### 2. Kernels

When classes cannot be separated by a straight line in the original feature space, SVM uses a kernel function to map the data into a higher dimensional space where separation becomes easier. Common kernels are:

- **Linear**: A straight hyperplane in the original space. Works well when the data is already nearly linearly separable, as in this dataset.
- **RBF (Radial Basis Function)**: Creates curved boundaries and can handle complex, non-linear patterns.
- **Polynomial**: Uses polynomial combinations of features.
- **Sigmoid**: Similar to the activation function used in neural networks.

### 3. Key Parameters

- **C (Regularization Parameter)**: Controls the tradeoff between a wide margin and correct classification of training points. A small C allows more violations for a wider margin, while a large C penalizes errors heavily and can overfit.
- **Gamma**: Used with the RBF kernel. It controls how far the influence of a single training sample reaches. A large gamma makes the boundary follow individual points closely, while a small gamma gives a smoother boundary.

### 4. Feature Scaling

SVM is based on distances and margins, so it is very sensitive to feature scale. Features with large values would dominate the margin calculation. Standardizing the features with StandardScaler is therefore an essential preprocessing step. In this lab, scaling was placed inside a pipeline so that the scaler is fitted only on training data during cross-validation, which prevents data leakage.

### 5. Grid Search and Cross-Validation

GridSearchCV tries every combination of parameters in a given grid and evaluates each combination using cross-validation. In 5-fold cross-validation, the training data is divided into 5 parts. The model is trained on 4 parts and validated on the remaining part, repeating 5 times so that every part is used for validation once. The parameter combination with the best average validation score is selected. This gives a more reliable estimate than a single train-validation split.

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
3. Split the dataset into training and testing sets using an 80/20 split with stratification, giving 455 training samples and 114 testing samples.
4. Built a pipeline combining StandardScaler with an SVC classifier.
5. Applied GridSearchCV with 5-fold cross-validation to search over C values of 0.1, 1, 10, and 100, linear and RBF kernels, and gamma values of scale and auto.
6. Used the best parameters found by grid search to make predictions on the test set.
7. Evaluated performance using accuracy, precision, recall, and F1 score.
8. Visualized the confusion matrix.

## Results

Best parameters found by grid search:

| Parameter | Best Value |
| --- | --- |
| Kernel | linear |
| C | 0.1 |
| Gamma | scale |

Best cross-validation accuracy: **97.80 percent**.

Test set performance on 114 samples:

| Metric | Value |
| --- | ---: |
| Accuracy | 0.9825 |
| Precision | 0.9861 |
| Recall | 0.9861 |
| F1 Score | 0.9861 |

Confusion matrix:

```text
[[41,  1],
 [ 1, 71]]
```

Out of 114 test samples, 112 were classified correctly. Only 1 malignant tumor was predicted as benign and 1 benign tumor was predicted as malignant. The grid search selecting a linear kernel with a small C shows that the two classes in this dataset are nearly linearly separable after scaling, and a wide margin boundary generalizes well without needing a complex non-linear kernel.

## Conclusion

In this lab, a Support Vector Machine classifier was implemented on the Breast Cancer dataset, with feature scaling inside a pipeline and hyperparameters tuned through GridSearchCV with 5-fold cross-validation. The best model, a linear SVM with C = 0.1, achieved 98.25 percent test accuracy. This shows that SVM is a strong classifier for high dimensional data, and that proper scaling and parameter tuning are essential for getting the best performance from it.

## Lab Outcomes

- Understood the working of SVM, including the hyperplane, margin, and support vectors.
- Learned the role of kernels and the parameters C and gamma.
- Applied feature scaling inside a pipeline to prevent data leakage.
- Used GridSearchCV with cross-validation to find optimal hyperparameters.
- Evaluated the classifier using accuracy, precision, recall, F1 score, and a confusion matrix.

## Files

- [lab06.ipynb](lab06.ipynb)
- [Lab06.pdf](Lab06.pdf)

## Technologies

Python, Pandas, Matplotlib, Scikit-learn, Jupyter Notebook.
