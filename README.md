#...Medical Insurance Cost Prediction and Risk Analysis...#

This project analyzes a medical insurance dataset to understand how different factors like age, BMI, smoking status, gender, and region affect insurance charges.
A machine learning model is built to predict insurance costs based on these factors.

1.Objectives:
To analyze the impact of age, BMI, smoking, and region on insurance charges
To detect high-risk individuals
To build a supervised regression model to predict medical insurance costs
To evaluate model performance using accuracy metrics

2.Dataset Information:
The dataset contains the following features:
Age
Gender
BMI
Number of Children
Smoking Status
Region
Insurance Charges

The dataset contains 1338 records.

3.Technologies Used:
Python
Pandas
NumPy
Matplotlib
Scikit-learn

4.Data Preprocessing Steps:

Checked for missing values
Checked for duplicate records
Validated BMI range (15.96 – 53.13)
Converted categorical variables into numerical format
Normalized numerical features
Created BMI categories

5.Exploratory Data Analysis:

Key findings:

Smokers pay significantly higher insurance charges than non-smokers
Higher BMI increases insurance cost
Older individuals incur higher medical expenses
Region has a smaller impact compared to smoking

6.Model Building:

Supervised Learning Model: Linear Regression
Target Variable: Charges
Train-Test Split: 80% – 20%

7.Model Performance:

R² Score: 0.744995337299484
RMSE:0.09985970023696508
The model shows good predictive performance.

High-Risk Profile
High-risk individuals are:
Age above 50
BMI above 30
Smokers

These individuals incur the highest medical costs.

8.Business & Healthcare Insights:

Smoking is the biggest factor affecting insurance charges
Insurance companies can adjust premiums based on risk factors
Healthcare programs should promote smoking cessation and weight management

Conclusion

This project successfully analyzes medical insurance data and builds a predictive model.
The study shows that smoking, age, and BMI are the most important factors influencing insurance costs.
The model can help insurance companies improve pricing strategies and risk assessment.
