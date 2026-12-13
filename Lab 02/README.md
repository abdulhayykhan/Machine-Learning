# Lab # 02: Simple and Multiple Linear Regression

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To understand and implement Simple Linear Regression and Multiple Linear Regression for predicting a numerical target variable, and to evaluate and compare both models using regression metrics.

## Abstract

Linear regression is one of the most fundamental algorithms in machine learning and is used to predict numerical values from one or more independent variables. In this lab, the Diabetes dataset from scikit-learn was used to predict disease progression. First, a Simple Linear Regression model was trained using only the BMI feature. Then, a Multiple Linear Regression model was trained using all 10 features of the dataset. Both models were evaluated using Mean Squared Error, Root Mean Squared Error, and the R-squared score. The multiple regression model performed better, with the R-squared score improving from 0.2334 to 0.4526, showing that disease progression depends on several factors and not on BMI alone.

## Theoretical Background

### 1. Simple Linear Regression

Simple Linear Regression models the relationship between a dependent variable Y and a single independent variable X. It fits a straight line through the data:

```text
Y = b0 + b1 * X
```

Here, b0 is the intercept and b1 is the coefficient, which shows how much Y changes when X increases by one unit. The line is fitted by minimizing the sum of squared differences between the actual and predicted values.

### 2. Multiple Linear Regression

Multiple Linear Regression generalizes simple linear regression to multiple features:

```text
Y = b0 + b1 * X1 + b2 * X2 + ... + bn * Xn
```

Here, b0 is the intercept and b1, b2, up to bn are the coefficients for the features X1, X2, up to Xn. Each coefficient shows the contribution of its feature while the other features are held constant. Using more relevant features generally helps the model explain more of the variation in the target.

### 3. Model Evaluation

Regression models are evaluated using error and goodness of fit metrics:

- **Mean Squared Error (MSE)**: The average of the squared differences between actual and predicted values. Lower is better.
- **Root Mean Squared Error (RMSE)**: The square root of MSE. It is in the same unit as the target variable, so it is easier to interpret. Lower is better.
- **R-squared Score (R2)**: The proportion of the variation in the target variable that the model explains. It ranges up to 1, and higher is better. An R2 of 0.45 means the model explains about 45 percent of the variation in the target.

### 4. Correlation

Correlation measures the strength and direction of the linear relationship between two variables. A value close to 1 shows a strong positive relationship, a value close to -1 shows a strong negative relationship, and a value close to 0 shows a weak linear relationship.

## Dataset

The Diabetes dataset from `sklearn.datasets` was used in this lab. It contains records of 442 patients with 10 baseline features: age, sex, bmi, bp, and six blood serum measurements, s1 to s6. The target variable is a quantitative measure of disease progression one year after the baseline.

## Lab Tasks

### Task 1: Simple Linear Regression

1. Loaded the Diabetes dataset and selected BMI as the single predictor feature.
2. Performed exploratory data analysis by checking the correlation between BMI and disease progression and plotting a scatter plot.
3. Split the data into training and testing sets.
4. Trained a Simple Linear Regression model and predicted disease progression on the test set.
5. Evaluated the model using MSE, RMSE, and R2, and plotted the regression line on the scatter plot.

### Task 2: Multiple Linear Regression

1. Used all 10 features of the Diabetes dataset to predict disease progression.
2. Performed exploratory data analysis using a correlation heatmap and pair plots for selected features.
3. Split the data into training and testing sets.
4. Trained a Multiple Linear Regression model and predicted disease progression on the test set.
5. Compared actual and predicted values using a predicted vs. actual scatter plot and a residual plot.
6. Evaluated the model using MSE, RMSE, and R2, and analyzed the feature coefficients to find the most influential variable.

### Task 3: Experimentation and Model Comparison

1. Compared the performance of Simple Linear Regression and Multiple Linear Regression using MSE, RMSE, R2, and variance explained.

## Results

The correlation between BMI and disease progression was 0.5865, which shows a moderate positive relationship. As BMI increases, disease progression tends to increase, but BMI alone does not explain most of the variation.

| Model | MSE | RMSE | R2 | Variance Explained |
| --- | ---: | ---: | ---: | ---: |
| Simple Linear Regression (BMI only) | 4061.83 | 63.73 | 0.2334 | 23.34% |
| Multiple Linear Regression (All 10 Features) | 2900.19 | 53.85 | 0.4526 | 45.26% |

Based on the absolute regression coefficients, s1 had the largest contribution in the multiple regression model, followed by s5 and bmi. The smallest contributions came from age and s6.

Using all 10 features reduced the RMSE from 63.73 to 53.85 and increased the R2 score from 0.2334 to 0.4526. This shows that the additional features carry useful information about disease progression beyond BMI alone, although more than half of the variation still remains unexplained by a linear model.

## Conclusion

In this lab, Simple Linear Regression and Multiple Linear Regression were implemented on the Diabetes dataset to predict disease progression. The simple model using only BMI explained 23.34 percent of the variation in the target, while the multiple regression model using all 10 features explained 45.26 percent. This shows that multiple linear regression gives better predictions when the target depends on several factors, and that the R2 score is a useful measure for judging how much of the target variation a model actually explains.

## Lab Outcomes

- Implemented Simple Linear Regression and Multiple Linear Regression.
- Applied data preprocessing to prepare datasets for regression models.
- Evaluated model performance using MSE, RMSE, and the R-squared score.
- Compared a single feature model with a multiple feature model and interpreted the difference in performance.
- Analyzed regression coefficients to identify the most influential independent variable.

## Files

- [lab02.ipynb](lab02.ipynb)
- [Lab02.pdf](Lab02.pdf)

## Technologies

Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.
