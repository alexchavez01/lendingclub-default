# What Predicts Loan Default? An Analysis of LendingClub Borrowers

Alex Chavez, Anis Jad, Yixue Wang

## Abstract

This study examines which borrower and loan characteristics are associated with default among LendingClub borrowers and whether those characteristics can improve default prediction beyond loan grade alone. The analysis uses 290,091 completed 36-month loans issued from 2012 through 2014. Loans recorded as charged off or in default were classified as defaults. The overall default rate was 12.9%. The observed default rate rose from 5.3% for grade A loans to 32.8% for grade G loans, although grade G contained only 198 loans. Default rates were generally lower in higher income groups and increased from 10.1% to 18.2% across the debt-to-income categories. Differences by employment length were smaller. To evaluate whether borrower and loan characteristics add predictive value, the modeling analysis will compare a grade-only logistic regression, a multivariable logistic regression, and a decision tree using an out-of-time test set.

## Delete this after: To Anis
The clearest pattern was for grade: the observed default rate rose from 5.3% for grade A to 32.8% for grade G, though grade G had only 198 loans. Beyond grade, I’d focus on dti and annual inc when comparing the full model with the grade-only model. Default rates rose from 10.1% to 18.2% across the DTI groups and were generally lower in higher income groups. purpose also showed differences: 22.1% for small-business loans versus 10.0% for car loans. The differences across emp_length groups were smaller, with rates ranging from 11.9% to 14.1%. The overall default rate was 12.9%.

## Data

The raw data is not stored in this repo because the file is about 1.6 GB.

1. Download `LendingClub_2007_to_2018Q4.csv` from  
   https://bigblue.depaul.edu/jlee141/econdata/LendingClub_LoanData/LendingClub_2007_to_2018Q4.csv
2. Data dictionary (optional):  
   https://bigblue.depaul.edu/jlee141/econdata/LendingClub_LoanData/LC_DataDictionary.xlsx
3. Put the CSV in `data/raw/`, so the path is `data/raw/LendingClub_2007_to_2018Q4.csv`.

## How to run

1. Install the packages once: `install.packages(c("tidyverse", "lubridate"))`
2. Open `01_clean_data.Rmd` in RStudio and click **Knit**.

This creates:

- `data/loans_clean.rds`: 36-month loans issued 2012–2014, with `default` (1 = Charged Off or Default, 0 = Fully Paid)
- `data/cleaning_log.csv`: how many rows were removed at each cleaning step

Load the clean data in other scripts with:

```r
loans <- readRDS("data/loans_clean.rds")
```

## Repo structure

```
01_clean_data.Rmd      data cleaning (Alex)
data/raw/              raw CSV, not tracked by git
data/loans_clean.rds   clean dataset
data/cleaning_log.csv  rows removed per step
```
