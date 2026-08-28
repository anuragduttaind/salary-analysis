This project performs Exploratory Data Analysis (EDA) on an Employee Salary Dataset.

The main purpose of this project is to understand the structure of employee data, analyze salary patterns, identify relationships between different features, and detect unusual observations using statistical methods and visualizations.
The analysis focuses on:
1.Generating summary statistics such as mean, median, standard deviation, minimum, and maximum.
2.Creating histograms and boxplots for numerical features.
3.Analyzing relationships between features using pair plots and correlation matrices.
4.Identifying patterns, trends, and anomalies in the dataset.
5.Making basic feature-level inferences from the visualizations.
Dataset Description

The dataset contains information about 50 employees and includes the following features:

Feature	Description
Employee ID:	Unique identification number of each employee
Name::	Employee name
Department:	Department in which the employee works
Experience Years:	Number of years of professional experience
Education Level:	Highest education level
Age:	Age of the employee
Gender:	Gender of the employee
City:	City where the employee is located
Monthly Salary:	Monthly salary of the employee

Step 1 – Understanding the Dataset
The first step is to inspect the dataset and understand what type of information it contains.

The dataset contains:
50 employee records
9 features
Numerical features:
Employee ID
Experience Years
Age
Monthly Salary
Categorical features:
Name
Department
Education Level
Gender
City

Step 2 – Summary Statistics
Summary statistics were generated for the numerical variables.
Important statistical measures include:

Mean
Median
Standard deviation
Minimum
Maximum
25th percentile
75th percentile

Step 3 – Histograms

Histograms were created for the major numerical features:
Experience Years
Age
Monthly Salary
Purpose of Histograms
Histograms help understand:
Distribution of values
Concentration of observations
Spread of data
Possible skewness
Potential unusual values
Observations
The Experience Years feature is distributed across employees with experience ranging from approximately 1 to 19 years.
The Age feature covers employees from approximately 21 to 57 years.
The Monthly Salary feature shows a relatively wide spread, with salaries ranging from approximately 30,000 to 149,123.
The salary distribution is not perfectly symmetrical, which is consistent with the difference between the mean and median salary.

Step 4 – Boxplots
Boxplots were used to examine the distribution and identify possible outliers.
Boxplots were created for:
Experience Years
Age
Monthly Salary
Purpose of Boxplots
Boxplots help identify:
Median
Lower and upper quartiles
Interquartile range
Data spread
Potential outliers
Outlier Analysis
Using the IQR-based approach, no strong statistical outliers were detected in:
Experience Years
Age
Monthly Salary

Step 5 – Pairplot Analysis
A pairplot was used to visually examine relationships between numerical variables.
The main features considered were:
Age
Experience Years
Monthly Salary
Purpose
Pairplots help determine whether variables have:
Positive relationships
Negative relationships
Weak relationships
Clusters
Unusual observations

Step 6 – Correlation Matrix
A correlation matrix was used to measure the linear relationship between numerical variables.
Interpretation
The dataset shows a very weak linear relationship between:
Age and Monthly Salary
Experience Years and Monthly Salary
This means that, in this particular dataset, age and experience alone do not strongly explain salary differences.
However, correlation does not mean that there is no relationship at all. Salary may also depend on categorical variables such as department, city, education, job role, or other factors that are not represented by a simple correlation value.
The pairplot provides a visual comparison between each pair of numerical features.

Step 7 – Department-Level Analysis
Salary was compared across different departments.
The Marketing department has the highest average salary in this dataset.
The Finance department has the lowest average salary.
This indicates that department may be an important feature when comparing employee salaries.

Step 8 – Education-Level Analysis
Salary was also compared across education levels.
Employees with a Master's degree have the highest average salary in this particular dataset.
Interestingly, employees with a PhD have a lower average salary than the other education groups.
This does not mean that a PhD causes lower salary. It may be due to the small dataset and the specific employees included in the dataset.

Step 9 – City-Level Analysis
Employee salaries were also compared across cities.
Employees from Bangalore have the highest average monthly salary in this dataset.
Employees from Chennai have the lowest average salary.
This suggests that location may be associated with salary differences in this dataset.

Step 10 – Gender-Level Analysis
The average salary was compared between genders.
In this dataset, female employees have a higher average monthly salary than male employees.
However, this should not be interpreted as a general real-world conclusion because the dataset contains only 50 employees and may not represent a larger population.

Step 11 – Patterns and Trends Identified
Several patterns were identified during the analysis:
1. Salary has a wide range
Monthly salaries vary considerably, from approximately 30,000 to 149,123.
2. Marketing has the highest average salary
Among the departments, Marketing has the highest average salary.
3. Bangalore has the highest average salary
Employees located in Bangalore have the highest average salary among the cities included.
4. Weak salary correlation with age
Age has a very weak linear correlation with salary.
5. Weak salary correlation with experience
Experience also has a very weak linear correlation with salary in this dataset.
6. No major numerical outliers
The IQR-based analysis did not identify strong outliers in the main numerical features.
7. Salary distribution is somewhat right-skewed
The mean salary is higher than the median salary, suggesting that some higher salary values influence the average.

Step 12 – Feature-Level Inferences
Based on the statistical analysis and visualizations, the following basic inferences can be made:
Department appears to be useful for understanding salary differences.
City also shows noticeable differences in average salary.
Education Level shows variation in salary, although the pattern is not strictly increasing with education.
Age has very little linear relationship with salary.
Experience also has very little linear relationship with salary in this dataset.
Monthly Salary has substantial variation across employees.
The dataset does not contain major extreme numerical outliers.

Project Workflow
The project was completed using the following workflow:
Dataset Collection
↓
Data Loading
↓
Data Understanding
↓
Data Type Checking
↓
Summary Statistics
↓
Histogram Analysis
↓
Boxplot Analysis
↓
Pairplot Analysis
↓
Correlation Matrix
↓
Pattern and Trend Identification
↓
Feature-Level Inference
↓
Final Conclusions
