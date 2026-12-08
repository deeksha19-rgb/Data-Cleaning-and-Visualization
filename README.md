# Data-Cleaning-and-Visualization

## Project Overview
This project focuses on cleaning, processing, and visualizing a raw employee dataset using Python. The main objective is to handle missing values, remove duplicate records, detect and handle outliers, and create visualizations to understand useful insights from the data.

## Tools and Technologies
- Python
- Google Colab / Jupyter Notebook
- Pandas
- Matplotlib

## Dataset
The project uses an employee dataset containing information such as:
- Name
- Age
- Salary
- Join Date
- Department

## Project Workflow

### 1. Load the Dataset
Load the raw CSV dataset using Pandas.

### 2. Identify Missing Values
Check the dataset for missing values using `isnull().sum()`.

### 3. Handle Missing Values
- Replace missing Age values with the median.
- Replace missing Salary values with the mean.

### 4. Remove Duplicates
- Remove extra spaces from text values.
- Convert text values to lowercase.
- Remove duplicate employee records.

### 5. Handle Outliers
Use the Interquartile Range (IQR) method to identify and remove Salary outliers.

### 6. Convert Data Types
Convert the Join_Date column into datetime format.

### 7. Encode Categorical Values
Apply one-hot encoding to the Department column.

### 8. Save Cleaned Dataset
Save the processed dataset as `cleaned_data.csv`.

## Data Visualization

The following visualizations are created using Matplotlib:

1. **Department Distribution:** Bar chart showing employee distribution across departments.
2. **Salary Distribution:** Histogram showing the distribution of employee salaries.
3. **Age vs Salary:** Line plot showing the relationship between age and salary.
4. **Age vs Salary Scatter Plot:** Scatter plot comparing employee age and salary, with department-based colors.

## Expected Outcome
- A cleaned and processed dataset.
- Better understanding of data preprocessing techniques.
- Visual representation of employee data.
- Improved ability to identify patterns and insights from data.

## Conclusion
This project demonstrates basic data cleaning, preprocessing, and visualization techniques using Python libraries. It helps transform raw employee data into a structured dataset and presents useful information through visualizations.

## Author
Internship Project – Data Cleaning & Visualization
