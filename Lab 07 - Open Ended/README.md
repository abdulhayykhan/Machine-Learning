# Lab # 07: Open Ended

### Project: Employee Attrition Analyzer

- **Course**: Machine Learning (Practical) [AI-3202]
- **Name**: [Abdul Hayy Khan](https://abdulhayykhan.dev)
- **Roll No**: 24F-AI-051
- **Instructor**: Engr. Hamza Farooqui
- **Department**: Artificial Intelligence, Dawood University of Engineering and Technology, Karachi

## Objective

To analyze a dataset of employee records and predict whether an employee is likely to leave the company, by cleaning and preprocessing categorical and numerical data, training and comparing Logistic Regression, Decision Tree, and Random Forest models, and evaluating the results using confusion matrix, F1 score, and feature importance visualization.

## Abstract

Employee attrition, where employees leave an organization, is costly for companies because hiring and training replacements takes time and money. If a company can predict which employees are likely to leave, it can take steps to retain them. In this open ended lab, the IBM HR Analytics Employee Attrition dataset was analyzed to predict employee attrition. The data was cleaned, unnecessary columns were removed, categorical variables were one-hot encoded, and the features were standardized for Logistic Regression. Three models, Logistic Regression, Decision Tree, and Random Forest, were trained and compared on the same test set. Logistic Regression performed best with an F1 score of 0.4384 and 86.05 percent accuracy. The results also show the effect of class imbalance, because only 16.12 percent of employees left, so accuracy alone is misleading and the F1 score is a better measure for this problem.

## Theoretical Background

### 1. Employee Attrition Prediction

Attrition prediction is a binary classification problem. Each employee record is labeled as leaving the company or staying, and the model learns patterns from features such as age, monthly income, overtime, job satisfaction, distance from home, and years at the company. Human resource teams can use such predictions to identify at-risk employees and improve retention policies.

### 2. Class Imbalance

In this dataset, 1,233 employees stayed and only 237 left. This means the classes are imbalanced, with the leaving class making up only about 16 percent of the data. A model that predicts "stays" for everyone would already get about 84 percent accuracy while being completely useless. For this reason, precision, recall, and especially the F1 score for the minority class are more meaningful evaluation metrics than accuracy in attrition prediction. Stratified splitting was also used so that the training and testing sets keep the same class ratio.

### 3. Data Preprocessing

Real HR data contains both numerical and categorical columns. Categorical columns such as Department, Job Role, Marital Status, and Over Time were converted into numeric form using one-hot encoding. Columns that carry no predictive information, such as Employee Count, Employee Number, Over 18, and Standard Hours, which are constant or just identifiers, were removed. Features were standardized with StandardScaler for Logistic Regression, which is sensitive to feature scale, while the tree based models were trained on the unscaled data because they do not require scaling.

### 4. Models Compared

- **Logistic Regression**: A linear model that predicts the probability of an employee leaving using the sigmoid function. It is simple, fast, and its coefficients can be interpreted.
- **Decision Tree**: A tree of if-else rules based on feature values. In this lab, the depth was limited to 5 to reduce overfitting. It is easy to interpret but can be unstable.
- **Random Forest**: An ensemble of 100 decision trees trained on bootstrap samples with random feature subsets, combined through majority voting. It also provides feature importance scores.

### 5. Feature Importance

Random Forest can measure how much each feature contributes to reducing impurity across all trees. Ranking features by importance shows which factors are most associated with attrition, which is valuable information for HR decision making beyond pure prediction.

## Dataset

The IBM HR Analytics Employee Attrition and Performance dataset from Kaggle was used in this lab. It contains 1,470 employee records with 35 columns covering demographics, job information, satisfaction levels, and work history. The target variable is Attrition, showing whether an employee left the company.

| Class | Label | Employees | Share |
| --- | ---: | ---: | ---: |
| Stayed | 0 | 1,233 | 83.88% |
| Left | 1 | 237 | 16.12% |

After removing constant and identifier columns and one-hot encoding the categorical variables, the final dataset had 44 features. The dataset had no missing values and no duplicate rows.

## Lab Tasks

1. Loaded the IBM HR Analytics Employee Attrition dataset and explored its shape, information, and missing values.
2. Removed duplicate rows and dropped the unnecessary columns EmployeeCount, EmployeeNumber, Over18, and StandardHours.
3. Encoded the target variable Attrition as 1 for Yes and 0 for No.
4. One-hot encoded all categorical variables using `pd.get_dummies()` with `drop_first=True`.
5. Split the data into training and testing sets using an 80/20 split with stratification, giving 1,176 training samples and 294 testing samples.
6. Standardized the features using StandardScaler for Logistic Regression.
7. Trained three models: Logistic Regression, a Decision Tree with `max_depth=5`, and a Random Forest with 100 trees.
8. Evaluated all three models using accuracy, precision, recall, F1 score, confusion matrices, and classification reports.
9. Compared the models in a table and plotted the F1 score comparison.
10. Extracted and visualized the top 15 feature importances from the Random Forest.
11. Plotted the attrition distribution and identified the best model by F1 score.

## Results

| Model | Accuracy | Precision | Recall | F1 Score |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.8605 | 0.6154 | 0.3404 | 0.4384 |
| Decision Tree | 0.8333 | 0.4444 | 0.1702 | 0.2462 |
| Random Forest | 0.8333 | 0.4167 | 0.1064 | 0.1695 |

Confusion matrices on the 294 test samples, with 247 employees who stayed and 47 who left:

```text
Logistic Regression:  [[237, 10], [31, 16]]
Decision Tree:        [[237, 10], [39,  8]]
Random Forest:        [[240,  7], [42,  5]]
```

Logistic Regression correctly identified 16 of the 47 employees who left, while the Decision Tree identified 8 and the Random Forest only 5. All three models found the minority class difficult, which is a direct effect of class imbalance. The Random Forest reached the same accuracy as the Decision Tree by predicting "stays" more often, but its recall for the leaving class was the lowest, showing again why accuracy is misleading on imbalanced data.

Top features by Random Forest importance:

| Feature | Importance |
| --- | ---: |
| MonthlyIncome | 0.0723 |
| Age | 0.0723 |
| TotalWorkingYears | 0.0536 |
| DailyRate | 0.0517 |
| HourlyRate | 0.0479 |
| DistanceFromHome | 0.0478 |
| MonthlyRate | 0.0472 |
| YearsAtCompany | 0.0441 |
| OverTime_Yes | 0.0378 |
| YearsWithCurrManager | 0.0355 |

Monthly income and age were the most important features, followed by total working years and pay related rates. Overtime also appeared in the top 10, which matches the common observation that employees who regularly work overtime are more likely to leave.

## Conclusion

In this open ended lab, an Employee Attrition Analyzer was built using the IBM HR Analytics dataset. After cleaning, encoding, and scaling, three classification models were trained and compared. Logistic Regression was the best model with an F1 score of 0.4384 and 86.05 percent accuracy, ahead of the Decision Tree and Random Forest. The lab shows that on imbalanced data, a simpler linear model can outperform tree based models, that the F1 score and recall of the minority class matter more than accuracy, and that feature importance analysis gives useful insight into the factors behind attrition, with monthly income, age, and overtime among the strongest signals.

## Lab Outcomes

- Applied a complete machine learning pipeline to a real world HR dataset, from cleaning and encoding to model comparison.
- Understood class imbalance and why accuracy is misleading on imbalanced data.
- Compared Logistic Regression, Decision Tree, and Random Forest on the same data split.
- Evaluated models using precision, recall, F1 score, and confusion matrices.
- Interpreted feature importances to identify the factors most associated with employee attrition.

## Files

- [lab07-OpenEnded.ipynb](lab07-OpenEnded.ipynb)
- [Lab07-OpenEnded.pdf](Lab07-OpenEnded.pdf)
- [Lab 7 - Open Ended.pdf](Lab%207%20-%20Open%20Ended.pdf)
- [WA_Fn-UseC_-HR-Employee-Attrition.csv](WA_Fn-UseC_-HR-Employee-Attrition.csv)

## Technologies

Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.
