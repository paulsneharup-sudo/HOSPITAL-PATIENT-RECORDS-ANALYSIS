# HOSPITAL-PATIENT-RECORDS-ANALYSIS



```

## Project Description: Hospital Patient Records Analysis

This end-practical exam project analyzes hospital patient records using Python (`pandas`, `matplotlib`, and `seaborn`) to clean raw tabular data and uncover operational, financial, and patient-experience patterns.

### Project Overview

* **Student:** Sneharup Paul (Sr. No.: 71, Roll No.: 26277030643)


* **Course / Assessment:** IBM | Data Visualization using Python | End Practical Exam - Project


* **Dataset:** `Sneharup_Paul.xlsx` (sheet `Data`; 2,000 raw records, 100 duplicate rows, 420 complete records after dropping nulls and duplicates across `Patient_ID`, `Admission_Month`, `Insurance`, `Gender`, `Admission_Type`, `Stay_Days`, `Satisfaction_Score`, and `Bill_Amount`)


* **Core Objectives:**
* Load and preprocess the spreadsheet by removing missing values and duplicate entries.


* Visualize length of stay, monthly billing averages, cost-versus-duration relationships, and satisfaction distributions with clear titles and axis labels.





### Visualizations & Key Findings

* **Stay Days by Admission Type (Box Plot):** Compares `Stay_Days` across `Planned` (230 records) and `Emergency` (190 records) admissions; overall cleaned stays average 16.86 days (median 17.0, range 5–29 days).


* **Average Bill Amount by Admission Month (Line Plot):** Tracks mean `Bill_Amount` chronologically from January to December, peaking in **February** (266,346.74) and hitting a low in **October** (203,606.38).


* **Bill Amount vs. Stay Days (Scatter Plot):** Evaluates the relationship between billing and hospitalization length, showing a moderate positive correlation ($r = 0.551$) across bills ranging from 57,674.00 to 442,271.00 (mean 233,110.82).


* **Satisfaction Score by Admission Type (Strip Plot):** Displays individual `Satisfaction_Score` spread across admission categories (mean 5.36, range 1.44–9.20).



### Technical Notes

* Strict `dropna()` filtering reduces the working sample from 2,000 rows to 420 rows largely because `Insurance` is heavily populated with missing values; if you need to retain more rows for a viva or report, consider imputing or filtering nulls only on the columns required by each plot.
