# Data

The dataset is **not included** in this repository. It comes from a public Kaggle case study whose page states no licence, so we don't redistribute it.

## How to get it

1. Download the files from Kaggle: [HR Analytics Case Study](https://www.kaggle.com/vjchoudhary7/hr-analytics-case-study) by vjchoudhary7 (a free Kaggle account is needed).
2. Unzip them and place these **5 files** in this `data/` folder:

| File | Content |
|---|---|
| `general_data.csv` | HR data: job, salary, seniority, travel… and the target `Attrition` (24 columns) |
| `manager_survey_data.csv` | Manager assessment: job involvement, performance rating |
| `employee_survey_data.csv` | Satisfaction survey: environment, job, work-life balance |
| `in_time.csv` | Arrival times, one column per day of 2015 |
| `out_time.csv` | Departure times, one column per day of 2015 |

The notebook reads them as `data/<file>.csv`, so run it from the root of the repository.

Expected shapes: 4,410 rows in each file, and 262 columns in each time-clock file.
