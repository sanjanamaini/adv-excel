# A student dashboard's five written insights do not survive a statistics test

The capstone of an Advanced Excel course (July to November 2025) is a student-performance dashboard built on the course's 70-student practice dataset: four KPI cards, five pivot charts, four slicers and five written insights such as "MBA Department has the highest average marks". Each insight was later recomputed from the workbook's `Data` sheet and tested. None holds up at this size: the department gap behind that first insight appears by chance 43% of the time, and detecting even a 3-mark difference between two groups would take about 112 students per group.

## The dashboard

`StudentPerformanceDashboard_Sanjana_Maini.xlsx` has the raw rows on `Data`, five pivot tables on `Pivot_Tables` and the dashboard itself on `Dashboard`. The KPI cards are formulas over the data: average attendance, average marks, student count and placement rate. The charts show marks by department, grade by gender, placement rate by department, marks and attendance by course, and internship score by mentor, with the slicers on the same sheet. Each insight sits as a sentence beside its chart.

## How the insights were tested

`notebooks/dashboard_insights_tested.py` reads the `Data` sheet, drops student names, and recomputes the number behind each sentence. A gap between group averages is tested by shuffling the group labels 10,000 times and counting how often a gap at least as large appears by chance. The A+ counts use Fisher's exact test and the placement counts a chi-squared test. The sample size comes from the standard two-group formula at 5% significance and 80% power.

## What it found

"MBA Department has the highest average marks." True as arithmetic: MBA averages 81.3 against 79.9 for BBA and 78.4 for BCOM. A 2.9-mark spread between groups of 21 to 26 students is no evidence that MBA students do better.

"Mr. Nair gave the highest average internship score." His 8.7 comes from 10 students, and shuffled data produces a gap between mentors this wide 14% of the time. Suggestive at most.

"Equal number of male and female students have scored A+." The counts are equal, 5 and 5, but the groups are not: 39 women and 31 men, so the rates are 12.8% and 16.1%. That difference is itself well within chance (p = 0.74). The accurate sentence is that A+ rates are similar.

"BCOM Department has highest number of placed students." BCOM places 15 of 26, partly because it is the largest department. Its rate of 57.7% is also the highest, against 34.8% for BBA and 38.1% for MBA, but the three rates cannot be told apart at this size (p = 0.22).

"Accounting has the least average total marks but the highest attendance %." Accounting has three students. The 11 courses have a median of six students each, and across all 70 students attendance and marks are unrelated (r = -0.02), so one small course with high attendance and low marks is what chance produces.

Total marks have a standard deviation of about 8, which is where the 112-per-group figure comes from. The dashboard's title also says 2023-24, while every row is from 2024-2025.

## What it does not show

The data is the course's practice dataset, not a real college's records, so the tests say what 70 rows can support and nothing about real departments, mentors or students.

A difference that fails a test is not proof of no difference. At this size, a real gap of a few marks would also go undetected.

## The rest of the coursework

The repository also holds the weekly assignments (`Saturday-Sanjana-Assignment *.xlsx` and `EXCEL SKRM/`), a pivot chart and slicer exercise, a text-to-columns exercise, the 17-question final assignment (`final asst_sanjana_saturday.xlsx`), the statistics module's exercise notebook with its telecom dataset, and the sample data files the course supplied.

## Run it

```
pip install pandas numpy scipy statsmodels openpyxl
python notebooks/dashboard_insights_tested.py   # writes results/insights_tested.json
```

The workbooks open in Excel 2010 or later, which slicers need.

## What is in here

```
StudentPerformanceDashboard_Sanjana_Maini.xlsx   the capstone: Data, Pivot_Tables, Dashboard
notebooks/dashboard_insights_tested.py           the five tests (paired with the .ipynb)
results/insights_tested.json                     every computed number quoted above
final asst_sanjana_saturday.xlsx                 17-question final assignment
Saturday-Sanjana-Assignment *.xlsx, EXCEL SKRM/  weekly assignments
```
