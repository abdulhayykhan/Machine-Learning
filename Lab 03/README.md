# Lab # 03: Logistic Regression

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To understand the concept of Logistic Regression and implement Logistic Regression for binary classification.

## Abstract

Logistic Regression is one of the most widely used classification algorithms in machine learning. In this lab, it was applied to the Breast Cancer dataset from scikit-learn to classify tumors as malignant or benign. The dataset was explored through class distribution and feature distribution plots, the features were standardized using StandardScaler, and the data was split into training and testing sets while keeping the class ratio the same in both sets. The trained model achieved an accuracy of 98.25 percent on the test set, with only 2 wrong predictions out of 114 test samples. This shows that Logistic Regression works very well on this dataset when the features are properly scaled.

## Theoretical Background

### 1. Why Logistic Regression

Linear Regression is not ideal for classification because it produces continuous values that can go far beyond the class labels. Logistic Regression solves this problem by mapping predictions to probabilities between 0 and 1. It is commonly used for binary classification problems such as:

- **Medical Diagnosis**: Predicting if a patient has a disease based on symptoms.
- **Spam Detection**: Classifying emails as spam or not spam.
- **Credit Scoring**: Predicting if a customer will default on a loan.
- **Customer Churn Prediction**: Identifying customers who are likely to leave a service.

### 2. Sigmoid Function

The sigmoid function converts any real number into a probability between 0 and 1:

```text
sigmoid(z) = 1 / (1 + e^-z)
```

Here, z is the linear combination of the input features and their learned weights. A large positive value of z gives a probability close to 1, and a large negative value gives a probability close to 0.

### 3. Decision Rule

The predicted probability is converted into a class label using a threshold, usually 0.5. If the probability is greater than or equal to 0.5, the sample is predicted as the positive class, otherwise it is predicted as the negative class.

### 4. Feature Scaling

Logistic Regression is sensitive to the scale of the features because large valued features can dominate the learning process. Standardizing the features with StandardScaler, so that each feature has a mean of 0 and a standard deviation of 1, helps the model train faster and more reliably.

### 5. Evaluation Metrics

Classification models are evaluated using:

- **Accuracy**: The proportion of correct predictions out of all predictions.
- **Precision**: Out of all samples predicted as a class, how many actually belong to that class.
- **Recall**: Out of all actual samples of a class, how many were correctly identified.
- **F1 Score**: The harmonic mean of precision and recall, which balances both metrics.
- **Confusion Matrix**: A table that shows correct and wrong predictions for each class, making it easy to see where the model makes mistakes.

## Dataset

The Breast Cancer dataset from `sklearn.datasets` was used in this lab. It contains 569 samples with 30 numeric features computed from digitized images of breast mass cell nuclei, such as mean radius, mean texture, mean perimeter, and mean area. The target variable has two classes:

| Class | Label | Samples |
| --- | ---: | ---: |
| Malignant | 0 | 212 |
| Benign | 1 | 357 |

The dataset had no missing values.

## Lab Tasks

1. Imported the required libraries and loaded the Breast Cancer dataset.
2. Performed exploratory data analysis by displaying the first few rows, checking for missing values, plotting the class distribution, and plotting histograms of all 30 features.
3. Split the features and labels, and divided the data into training and testing sets using an 80/20 split with stratification, so that both sets keep the same malignant and benign ratio.
4. Standardized the features using StandardScaler, fitted on the training set and applied to both sets.
5. Trained a Logistic Regression model with `max_iter=1000` on the training data.
6. Predicted the classes for the test data.
7. Evaluated the model using accuracy, precision, recall, F1 score, and a confusion matrix.

## Results

The model was tested on 114 samples, 42 malignant and 72 benign, and achieved an accuracy of **98.25 percent**.

| Class | Precision | Recall | F1 Score | Support |
| --- | ---: | ---: | ---: | ---: |
| Malignant | 0.98 | 0.98 | 0.98 | 42 |
| Benign | 0.99 | 0.99 | 0.99 | 72 |

Confusion matrix:

```text
[[41,  1],
 [ 1, 71]]
```

Out of 114 test samples, 112 were classified correctly. Only 1 malignant tumor was predicted as benign and 1 benign tumor was predicted as malignant. In a medical setting, the malignant case predicted as benign is the more serious error, because a patient who needs treatment could be missed. This is why recall for the malignant class matters more than overall accuracy in such problems.

## Conclusion

In this lab, Logistic Regression was implemented for binary classification on the Breast Cancer dataset. After standardizing the features and splitting the data with stratification, the model achieved 98.25 percent accuracy with balanced precision, recall, and F1 scores for both classes. This shows that Logistic Regression is a strong and reliable baseline for binary classification problems, especially when the classes are well separated and the features are properly scaled.

## Lab Outcomes

- Understood the working of Logistic Regression and the role of the sigmoid function.
- Learned how to apply Logistic Regression for binary classification.
- Evaluated classification models using accuracy, precision, recall, and F1 score.
- Interpreted a confusion matrix and understood why some errors matter more than others.
- Gained hands-on experience in evaluating classification models.

## Files

- [lab03.ipynb](lab03.ipynb)
- [Lab03.pdf](Lab03.pdf)

## Technologies

Python, Pandas, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.
