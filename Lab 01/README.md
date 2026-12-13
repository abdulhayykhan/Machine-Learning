# Lab # 01: Data Preprocessing

### Cleaning, Encoding, and Feature Scaling

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To understand and implement data preprocessing in preparing real-world datasets for machine learning, including dataset cleaning, categorical encoding, feature scaling, and train-test splitting.

## Abstract

Real-world datasets are rarely ready for machine learning models in their raw form. They contain missing values, categorical text columns, and features measured on very different scales. In this lab, the Titanic dataset was cleaned and prepared step by step. Missing values in the Age column were filled with the mean age, rows with a missing Embarked value were removed, the Sex column was converted into numeric form, and the Embarked column was one-hot encoded. Four features, Age, Fare, Sex, and Pclass, were then standardized with StandardScaler and split into training and testing sets. The final result is a clean, numeric, and scaled dataset that a classification model can use directly.

## Theoretical Background

### 1. Dataset Cleaning

Raw datasets often contain missing, duplicate, or inconsistent values, which can mislead a model. The Titanic dataset, for example, has missing values in columns like Age, Cabin, and Embarked.

Missing data can be handled in different ways:

- **Detection**: Identify missing values using methods like `isnull()` or `info()`.
- **Imputation**: Replace missing numeric values, such as Age, with a statistical measure. The mean is useful for normally distributed data, the median is less sensitive to outliers, and the mode is used for categorical variables.
- **Dropping**: If a feature has too many missing values, or only a few rows are affected, the rows or the feature can be dropped entirely.

Proper handling of missing data ensures that the dataset remains representative and the model learns from valid patterns.

### 2. Encoding Categorical Data

Machine learning models work with numerical data, so categorical text data must be converted into numbers.

**Label Encoding** converts categories into integers. In this lab, Sex was converted as Male = 0 and Female = 1. This is suitable for a binary column because there are only two categories and no order is implied between them.

**One-Hot Encoding** creates separate binary columns for each category. In this lab, Embarked with values C, Q, and S was converted into binary columns, with the first category dropped to avoid the dummy variable trap. One-hot encoding prevents the model from assuming an order or hierarchy among categories.

### 3. Feature Scaling

Different features can have values in different ranges. For example, Fare may range from 0 to 500, while Age ranges from 0 to 80. Algorithms that depend on distance metrics, such as Logistic Regression, SVM, and KNN, perform poorly if features are not scaled.

Standardization, also called z-score normalization, rescales features so that they have a mean of 0 and a standard deviation of 1:

```text
z = (x - mean) / standard deviation
```

This ensures that all features contribute equally to the learning process of the model.

### 4. Splitting the Dataset

To evaluate model performance, the dataset is divided into a training set, used to train the model, and a testing set, used to evaluate accuracy on unseen data. A common split is 80 percent training and 20 percent testing. This prevents overfitting and helps assess how well the model generalizes to new data.

## Dataset

The Titanic dataset (`train.csv`) was used in this lab. It contains passenger records with columns such as PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, and Embarked. The target variable is Survived, which shows whether a passenger survived or not.

Missing values found in the dataset before cleaning:

| Column | Missing Values |
| --- | ---: |
| Age | 177 |
| Cabin | 687 |
| Embarked | 2 |
| All other columns | 0 |

## Lab Tasks

### Task 1: Dataset Cleaning

1. Loaded the Titanic dataset and displayed the first 10 rows.
2. Checked for missing values in each column.
3. Filled the missing values in the Age column with the mean age.
4. Dropped the rows where the Embarked column was missing.
5. Verified the changes by checking the missing values again.

### Task 2: Encoding Categorical Data

1. Converted the Sex column into numeric form, where 0 = Male and 1 = Female.
2. Applied one-hot encoding on the Embarked column using `pd.get_dummies()` with `drop_first=True`, which created the binary columns Embarked_Q and Embarked_S.

### Task 3: Feature Scaling and Splitting

1. Selected the features Age, Fare, Sex, and Pclass, with Survived as the target variable.
2. Applied StandardScaler to standardize the selected features.
3. Split the data into 80 percent training and 20 percent testing sets with a fixed random state for reproducibility.

## Results

After cleaning, the Age and Embarked columns had no missing values left. The Cabin column still had 687 missing values, but it was not among the selected features, so it did not affect the final dataset.

The cleaned and encoded data was split as follows:

| Set | Samples | Features |
| --- | ---: | ---: |
| Training set | 711 | 4 |
| Testing set | 178 | 4 |

The final dataset is fully numeric and standardized, with each selected feature having a mean of 0 and a standard deviation of 1, ready to be used by a classification model.

## Conclusion

In this lab, the complete data preprocessing pipeline was implemented on the Titanic dataset. Missing values were handled through mean imputation and row dropping, categorical columns were converted into numeric form through label encoding and one-hot encoding, and the selected features were standardized using StandardScaler before splitting the data into training and testing sets. This lab shows that data preprocessing is a necessary first step in machine learning, because the quality and format of the input data directly affect how well a model can learn from it.

## Lab Outcomes

- Understood the importance of data preprocessing in preparing real-world datasets for machine learning.
- Identified and handled missing values using imputation and row removal techniques.
- Encoded categorical features into a numeric form suitable for algorithms.
- Normalized numerical features using feature scaling to ensure equal contribution of all variables.
- Split the dataset into training and testing sets for model evaluation and validation.

## Files

- [lab01.ipynb](lab01.ipynb)
- [Lab01.pdf](Lab01.pdf)

## Technologies

Python, Pandas, Scikit-learn, Jupyter Notebook.
