# What Predicts Loan Default? An Analysis of LendingClub Borrowers
 
Alex Chavez, Anis Jad, Yixue Wang
 
## Abstract
 
This study investigates which borrower characteristics and loan attributes are associated with default among LendingClub loans, and examines whether these factors can enhance the ability to predict defaults beyond what is captured by the "loan grade" alone. The analysis focuses on 290,091 fully settled 36-month loans issued between 2012 and 2014, with loans classified as "charged off" or "defaulted" categorized as defaults. The overall default rate is 12.9%. Default rates increase as loan grades decline: from 5.3% for Grade A loans to 32.8% for Grade G loans. In general, higher-income groups exhibit lower default rates, while default rates vary from 10.1% to 18.2% across different debt-to-income ratio categories. Differences in default rates across groups with varying lengths of employment are relatively minor. To assess whether borrower characteristics and loan attributes provide additional predictive value, this study constructs and compares three modeling approaches: logistic regression based solely on loan grade, multivariate logistic regression, and decision tree models. These models are evaluated using an "out-of-time" test set.
 
## Project files
 
| File | What it does | Author |
| --- | --- | --- |
| `01_clean_data.Rmd` | Reads the raw data, cleans it, and saves the clean dataset | Alex Chavez |
| `Project EDA.Rmd` | Exploratory analysis: default rates by grade, income, DTI, purpose, and employment length | Yixue Wang |
| `FP_modeling.Rmd` | Grade-only logistic regression, full logistic regression, and decision tree, evaluated on the 2014 test set | Anis Jad |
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
   2. `02_eda.Rmd` loads the clean data and makes the exploratory tables and plots.
   3. `03_modeling.Rmd` loads the clean data, fits the models, and reports the test-set results.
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
 
 
