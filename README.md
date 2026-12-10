# Data-Preprocessing-Cleaning
I worked on cleaning and preparing the Titanic dataset using Python
The main aim of this task was to understand how raw data can be converted into clean and organized data that can be used for Machine Learning.First, I loaded the Titanic dataset using Pandas and explored the data to understand its columns, data types, and missing values.
Steps:
1-Data Exploration: Checked the dataset, number of rows and columns, data types, and missing values.
2-Handling Missing Values: Filled missing Age values using the median and missing Embarked values using the most frequently occurring value. I removed the Cabin column because it contained many missing values.
3-Categorical Encoding: Converted text-based categories such as Gender and Embarked into numerical values using One-Hot Encoding.
4-Outlier Detection: Used boxplots to identify unusual values in numerical columns and applied the IQR method to handle extreme Fare values.
5-Feature Scaling: Used StandardScaler to bring numerical features like Age and Fare onto a comparable scale.
6-Final Dataset: Checked the processed data and exported it into a new CSV file named cleaned_titanic.csv.
