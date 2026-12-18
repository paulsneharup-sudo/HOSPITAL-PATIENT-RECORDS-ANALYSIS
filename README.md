# HOSPITAL-PATIENT-RECORDS-ANALYSIS
```python
import pandas as pd

df = pd.read_excel("Sneharup_Paul (2).xlsx", sheet_name="Data")
raw_rows = len(df)
raw_dups = df.duplicated().sum()
clean_df = df.dropna().drop_duplicates()

print(f"Raw rows: {raw_rows}, Raw duplicates: {raw_dups}, Clean rows: {len(clean_df)}")
print("Stay_Days stats:\n", clean_df["Stay_Days"].describe())
print("Bill_Amount stats:\n", clean_df["Bill_Amount"].describe())
print("Satisfaction_Score stats:\n", clean_df["Satisfaction_Score"].describe())
print("Admission_Type counts:\n", clean_df["Admission_Type"].value_counts())

month_order = [
    "January", "February", "March", "April", "May", "June",
    "July", "August", "September", "October", "November", "December"
]
monthly = clean_df.groupby("Admission_Month")["Bill_Amount"].mean().reindex(month_order)
print("Highest month:", monthly.idxmax(), round(monthly.max(), 2))
print("Lowest month:", monthly.idxmin(), round(monthly.min(), 2))
corr = clean_df["Bill_Amount"].corr(clean_df["Stay_Days"])
print("Correlation Bill_Amount vs Stay_Days:", round(corr, 3))


```

```text
Raw rows: 2000, Raw duplicates: 100, Clean rows: 420
Stay_Days stats:
 count    420.000000
mean      16.864286
std        5.248312
min        5.000000
25%       13.000000
50%       17.000000
75%       21.000000
max       29.000000
Name: Stay_Days, dtype: float64
Bill_Amount stats:
 count       420.000000
mean     233110.823810
std       75002.847177
min       57674.000000
25%      180006.750000
50%      230647.000000
75%      285537.750000
max      442271.000000
Name: Bill_Amount, dtype: float64
Satisfaction_Score stats:
 count    420.000000
mean       5.358857
std        1.450464
min        1.440000
25%        4.297500
50%        5.330000
75%        6.412500
max        9.200000
Name: Satisfaction_Score, dtype: float64
Admission_Type counts:
 Admission_Type
Planned      230
Emergency    190
Name: count, dtype: int64
Highest month: February 266346.74
Lowest month: October 203606.38
Correlation Bill_Amount vs Stay_Days: 0.551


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
