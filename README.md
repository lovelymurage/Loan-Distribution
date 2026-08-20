# LOAN DISTRIBUTION DETERMINATION USING FINANCE DATA
- Determining the relationship between customer income, spend, region and loans taken

## DATASET
- Dataset shape: 365 rows, 8 columns.
- Column names: CustomerID, Region, MonthlyIncome, MonthlySpend, CreditScore, LoanAmount, LoanType, Age

## METHODOLOGY
- Filling in missing values
- Deleting duplicated values
- Standardizing categorical variables
- Removing outliers using IQR
  ### Questions
  - Average monthly income, monthly spending amount, credit score of customers
  - Highest, lowest and range of monthly income
  - Total loan amount given by institution
  - Average income, spending, credit score by region
  - Distribution of loan types
  - Correlational heatmap of numeric variables
    #### Simple linear regression model
    - Regression equation: MonthlySpend = β₀ + β₁(MonthlyIncome).
    - Determining intercept and coefficient of x
    - Determining Coefficient of Determination (R²)

## RESULTS
- <img width="677" height="498" alt="image" src="https://github.com/user-attachments/assets/d04e1c58-9102-4ab2-a50a-6ee64fd6e013" />
- <img width="902" height="731" alt="image" src="https://github.com/user-attachments/assets/0b1243e8-1524-417c-a39f-0135edd90094" />
- Simple linear regression equation: MonthlySpend = -1879.15 + 0.57(MonthlyIncome). When MonthlyIncome = 0, the MonthlySpend will be -1879.15. For every additional shilling in MonthlyIncome, there is a corresponding 0.57 increase in MonthlySpend
- Coefficient of Determination (R²): 0.59. 59% of the variation in MonthlySpend can be explained by the MonthlyIncome.
- MonthlyIncome and MonthlySpend have a moderate positive correlation.
