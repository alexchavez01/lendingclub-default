# What Predicts Loan Default? An Analysis of LendingClub Borrowers
 
Alex Chavez, Anis Jad, Yixue Wang
 
## Abstract
 
This study investigates how borrower and loan characteristics relate to loan default and whether they improve predictive performance beyond LendingClub's loan grade alone. Using 290,091 loans issued between 2012 and 2014, we conducted an exploratory data analysis and compared logistic regression and decision tree models. Although several characteristics were significantly associated with default, their inclusion only marginally improved predictive performance, with the AUC increasing from 0.6518 to 0.6658. These findings suggest that LendingClub's grading system already captures much of the predictive information provided by the characteristics examined.
 
## Project files
 
| File | What it does | Author |
| --- | --- | --- |
| `01_clean_data.Rmd` | Reads the raw data, cleans it, and saves the clean dataset | Alex Chavez |
| `Project EDA.Rmd` | Exploratory analysis: default rates by grade, income, DTI, purpose, and employment length | Yixue Wang |
| `FP_modeling.Rmd` | Grade-only logistic regression, Multiple logistic regression, and decision tree evaluated | Anis Hassini |
| `data/raw/` | Folder for the raw CSV (not on GitHub, see below) | |
| `data/loans_clean.rds` | Clean dataset used by the EDA and modeling files | |
| `data/cleaning_log.csv` | Number of loans removed at each cleaning step | |
 
## Requirements
 
- R (version 4.0 or newer) and RStudio
- R packages, installed once by running this in the R console:
 
```r
install.packages(c("tidyverse", "lubridate", "rpart", "rpart.plot", "plotROC", "caret"))
```
 
`tidyverse` includes `readr`, `dplyr`, `tidyr`, and `ggplot2`, which are used throughout the project.
 
## Getting the data
 
The raw data is not stored in this repo because the file is about 1.6 GB.
 
1. Download `LendingClub_2007_to_2018Q4.csv` from
   https://bigblue.depaul.edu/jlee141/econdata/LendingClub_LoanData/LendingClub_2007_to_2018Q4.csv
2. (Optional) Download the data dictionary, which explains every column:
   https://bigblue.depaul.edu/jlee141/econdata/LendingClub_LoanData/LC_DataDictionary.xlsx
3. Create a `data/raw/` folder in the project and put the CSV there, so the path is
   `data/raw/LendingClub_2007_to_2018Q4.csv`.
 
If you only want to run the EDA or modeling files, you can skip this step, since `data/loans_clean.rds` is already in the repo.
 
## How to run
 
1. Clone or download this repo, then open the project folder in RStudio and set it as your working directory (**Session → Set Working Directory → To Project Directory**, or open the files from inside the folder).
2. Run the files in order by opening each one and clicking **Knit**:
   1. `01_clean_data.Rmd` creates `data/loans_clean.rds` and `data/cleaning_log.csv`. This step needs the raw CSV and takes a few minutes because the file is large.
   2. `Project EDA.Rmd` loads the clean data and makes the exploratory tables and plots.
   3. `FP_modeling.Rmd` loads the clean data, fits the models, and reports the test-set results.
3. Each file produces an HTML report with its code, output, and plots.
 
Any script can load the clean data with:
 
```r
loans <- readRDS("data/loans_clean.rds")
```
 
## Clean dataset
 
`data/loans_clean.rds` has 290,091 loans (36-month loans issued 2012–2014) and these columns:
 
| Column | Description |
| --- | --- |
| `loan_amnt` | Loan amount (USD) |
| `int_rate` | Interest rate (%) |
| `grade` | LendingClub risk grade (A to G) |
| `annual_inc` | Self-reported annual income (USD) |
| `emp_length` | Years of employment (0 to 10) |
| `dti` | Debt-to-income ratio |
| `purpose` | Purpose of the loan |
| `issue_d` | Month the loan was issued |
| `default` | Outcome: 1 = Charged Off or Default, 0 = Fully Paid |
 
 
