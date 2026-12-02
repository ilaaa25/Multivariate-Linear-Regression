# Implementation of Multivariate Linear Regression
## Aim
To write a python program to implement multivariate linear regression and predict the output.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1
Import the necessary Python libraries such as `pandas`, `numpy`, and `LinearRegression` from `sklearn.linear_model` (along with `train_test_split` from `sklearn.model_selection`).
### Step2
Load the dataset into a DataFrame and separate it into independent feature variables ($X$) and the dependent target variable ($y$).
### Step3
Split the dataset into training and testing sets using `train_test_split()`.
### Step4
Create an instance of the `LinearRegression` model and train (fit) it using the training data (`model.fit(X_train, y_train)`).
### Step5
Use the trained model to predict output values on the test data (`model.predict(X_test)`) and evaluate the model's performance using metrics like Mean Squared Error (MSE) or $R^2$ score.

## Program:
```
# Dataset Setup - Run this cell before starting the experiment

import pandas as pd

url = "https://raw.githubusercontent.com/arunpradeep-sec/Linear-Algebra-Lab/main/carsemission.csv"

df = pd.read_csv(url)
df.to_csv("carsemission.csv", index=False)

print("Dataset loaded successfully.")

import pandas as pd
from sklearn import linear_model
df = pd.read_csv("carsemission.csv")
X = df[['Weight', 'Volume']]
y = df['CO2']
regr = linear_model.LinearRegression()
regr.fit(X, y)
print('Coefficients:', regr.coef_)
print('Intercept:', regr.intercept_)
input_data = pd.DataFrame({'Weight': [3300], 'Volume': [1300]})
predictedCO2 = regr.predict(input_data)
print('Predicted CO2 for the corresponding weight and volume:', predictedCO2)

```
## Output:

### Insert your output

Coefficients: [0.00755095 0.00780526]
Intercept: 79.69471929115939
Predicted CO2 for the corresponding weight and volume: [114.75968007]

## Result
Thus the multivariate linear regression is implemented and predicted the output using python program.
