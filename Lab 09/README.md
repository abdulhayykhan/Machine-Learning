# Lab # 09: Naive Bayes Classifier

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To understand Bayes theorem and implement a Naive Bayes classifier for classification, using Gaussian Naive Bayes for continuous features.

## Abstract

Naive Bayes is a probabilistic classification algorithm based on Bayes theorem, with the simplifying assumption that all features are independent of each other given the class. In this lab, a Gaussian Naive Bayes classifier was trained on the Iris dataset to classify flowers into three species, setosa, versicolor, and virginica, using four sepal and petal measurements. The data was split into 80 percent training and 20 percent testing sets with stratification. The model achieved 96.67 percent accuracy on the test set, with only 1 wrong prediction out of 30 samples, where a versicolor flower was predicted as virginica. The trained model was also tested on a new unseen sample and correctly predicted it as setosa. This shows that Naive Bayes is fast, simple, and surprisingly effective even though its independence assumption is rarely true in real data.

## Theoretical Background

### 1. Bayes Theorem

Bayes theorem describes how to update the probability of a hypothesis after observing evidence:

```text
P(Class | Features) = P(Features | Class) * P(Class) / P(Features)
```

Here, P(Class) is the prior probability of the class, P(Features | Class) is the likelihood of observing the features given the class, and P(Class | Features) is the posterior probability that we want to compute. The class with the highest posterior probability is chosen as the prediction.

### 2. The Naive Assumption

Computing the likelihood of all features together is difficult, so Naive Bayes makes the simplifying, or naive, assumption that features are conditionally independent of each other given the class. The likelihood then becomes the product of the individual feature likelihoods:

```text
P(Features | Class) = P(x1 | Class) * P(x2 | Class) * ... * P(xn | Class)
```

In reality, features are usually correlated. For example, petal length and petal width in the Iris dataset are strongly related. Despite this, Naive Bayes often performs well in practice because it only needs the correct class to have the highest probability, not perfectly accurate probability values.

### 3. Types of Naive Bayes

- **Gaussian Naive Bayes**: Assumes continuous features follow a normal, or Gaussian, distribution within each class. It estimates the mean and variance of each feature per class. This variant was used in this lab because the Iris features are continuous measurements.
- **Multinomial Naive Bayes**: Used for count data, such as word counts in text classification and spam detection.
- **Bernoulli Naive Bayes**: Used for binary features, such as whether a word is present or absent in a document.

### 4. Advantages and Limitations

Advantages:

- Very fast to train and predict, and works well with small datasets.
- Handles multi-class problems naturally.
- Performs well in text classification, spam filtering, and sentiment analysis.
- Does not require feature scaling.

Limitations:

- The independence assumption is rarely true, which can affect probability estimates.
- Can be outperformed by more complex models when features are strongly correlated.
- A feature value never seen in training can give a zero probability, which is handled through smoothing.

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

### Task 1: Load Iris Dataset

1. Loaded the Iris dataset and explored its shape, target distribution, and class names.

### Task 2: Data Preprocessing

1. Checked for missing values. None were found, and mean imputation was applied as a safeguard.

### Task 3: Split the Dataset

1. Split the data into training and testing sets using an 80/20 split with stratification, giving 120 training samples and 30 testing samples, with 10 samples of each species in the test set.

### Task 4: Train the Naive Bayes Model

1. Trained a Gaussian Naive Bayes model, since the features are continuous.

### Task 5: Make Predictions

1. Predicted the species for the test set and compared actual and predicted values.

### Task 6: Evaluate Performance

1. Evaluated the model using accuracy, weighted precision, recall, and F1 score.
2. Generated a classification report and visualized the confusion matrix.

### Task 7: Test on New Input

1. Tested the trained model on a new unseen sample with measurements 5.1, 3.5, 1.4, and 0.2, and predicted its species.

## Results

| Metric | Value |
| --- | ---: |
| Accuracy | 0.9667 |
| Precision (weighted) | 0.9697 |
| Recall (weighted) | 0.9667 |
| F1 Score (weighted) | 0.9666 |

Per class results on the 30 test samples:

| Class | Precision | Recall | F1 Score | Support |
| --- | ---: | ---: | ---: | ---: |
| setosa | 1.00 | 1.00 | 1.00 | 10 |
| versicolor | 1.00 | 0.90 | 0.95 | 10 |
| virginica | 0.91 | 1.00 | 0.95 | 10 |

Confusion matrix:

```text
[[10,  0,  0],
 [ 0,  9,  1],
 [ 0,  0, 10]]
```

Only 1 sample was misclassified, a versicolor flower predicted as virginica. These two species overlap in their measurements, so this is the expected confusion. Setosa was classified perfectly because it is clearly separated from the other two species by petal size. The new unseen sample with measurements 5.1, 3.5, 1.4, and 0.2 was correctly predicted as setosa.

## Conclusion

In this lab, a Gaussian Naive Bayes classifier was implemented on the Iris dataset and achieved 96.67 percent accuracy with only one misclassification. The lab shows how Bayes theorem is applied to classification, how the naive independence assumption simplifies the computation, and why Gaussian Naive Bayes is the right variant for continuous features. Despite its simple assumptions, Naive Bayes is a fast and effective classifier, especially for small datasets and text classification problems.

## Lab Outcomes

- Understood Bayes theorem and its role in probabilistic classification.
- Learned the naive independence assumption and its effect on the model.
- Implemented Gaussian Naive Bayes for continuous features.
- Evaluated a multi-class classifier using accuracy, precision, recall, F1 score, and a confusion matrix.
- Tested the trained model on new unseen input data.

## Files

- [lab09.ipynb](lab09.ipynb)
- [Lab09.pdf](Lab09.pdf)

## Technologies

Python, Pandas, Matplotlib, Scikit-learn, Jupyter Notebook.
