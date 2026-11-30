# Employee Salary Analysis

Exploratory data analysis of 50 employee records. Marketing has the highest average monthly salary (96,431) and Finance the lowest (67,262), while experience and age show almost no linear link to salary.

<p align="center">
  <img src="images/average-salary-by-department.png" alt="Average monthly salary by department" width="600">
</p>
## Overview
The dataset has 50 employees and 9 columns: ID, name, department, years of experience, education level, age, gender, city and monthly salary. There are no missing values. The notebook uses summary statistics, histograms, boxplots, a pair plot and a correlation matrix to find patterns in salary.

## Results
| Finding | Value |
|---------|-------|
| Monthly salary range | 28,420 to 149,123 |
| Mean / median monthly salary | 82,289 / 73,891 |
| Highest average salary by department | Marketing, 96,431 |
| Lowest average salary by department | Finance, 67,262 |
| Highest average salary by education | Master, 86,258 |
| Lowest average salary by education | PhD, 72,944 |
| Correlation: experience vs salary | 0.07 |
| Correlation: age vs salary | 0.06 |
| Salary outliers (1.5 x IQR rule) | None |

The mean salary is higher than the median, so the salary distribution is slightly right-skewed. Experience and age alone do not explain salary in this data. Limitation: with only 50 rows, differences between groups (for example, by gender or education) are not reliable general conclusions.

<p align="center">
  <img src="images/correlation-matrix.png" alt="Correlation matrix of the numeric features" width="600">
</p>
## Approach
- Check the shape, data types and missing values.
- Compute summary statistics (mean, median, standard deviation, min, max) for experience, age and salary.
- Plot histograms and boxplots of the numeric features.
- Use a pair plot and a correlation matrix to look at relationships.
- Compare average salary by department, education level and gender.
- Find salary outliers with the IQR rule and list the highest and lowest paid employees.

## Project structure
```
salary-analysis/
├── data/
│   └── employee-salary.csv
├── images/
│   ├── average-salary-by-department.png
│   ├── correlation-matrix.png
│   └── salary-distribution.png
├── notebooks/
│   └── employee-salary-analysis.ipynb
├── LICENSE
├── README.md
└── requirements.txt
```

## Run locally
```bash
git clone https://github.com/anuragduttaind/salary-analysis.git
cd salary-analysis
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/employee-salary-analysis.ipynb
```

## Tech stack
Python, pandas, NumPy, Matplotlib, seaborn, Jupyter
