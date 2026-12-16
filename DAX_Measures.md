# DAX Measures — Educational Performance & Resource Allocation

All 12 measures reside in a dedicated `Measures` table. Cohort-level budget and lab hour columns are aggregated using `SUMX(SUMMARIZE(...), CALCULATE(AVERAGE(...)))` so student row counts do not inflate departmental resource totals.

## Academic Performance Measures
* `Total Students = COUNTROWS('education_performance_resources')` — Whole number (`#,0`)
* `Average Exam Score = AVERAGE('education_performance_resources'[Exam_Score])` — Decimal (`0.00`)
* `Average GPA = AVERAGE('education_performance_resources'[GPA])` — Decimal (`0.00`)
* `Average Attendance % = AVERAGE('education_performance_resources'[Attendance_Rate])` — Percentage (`0.00%`)
* `Pass Rate % = DIVIDE(CALCULATE(COUNTROWS('education_performance_resources'), 'education_performance_resources'[Passed] = "Yes"), [Total Students], 0)` — Percentage (`0.00%`)

## Resource Allocation & Gap Measures
* `Total Budget Allocated = SUMX(SUMMARIZE('education_performance_resources', 'education_performance_resources'[Department], 'education_performance_resources'[Semester]), CALCULATE(AVERAGE('education_performance_resources'[Budget_Allocated])))` — Currency (`$#,0`)
* `Total Budget Spent = SUMX(SUMMARIZE('education_performance_resources', 'education_performance_resources'[Department], 'education_performance_resources'[Semester]), CALCULATE(AVERAGE('education_performance_resources'[Budget_Spent])))` — Currency (`$#,0`)
* `Budget Gap = [Total Budget Allocated] - [Total Budget Spent]` — Currency (`$#,0`)
* `Budget Utilization % = DIVIDE([Total Budget Spent], [Total Budget Allocated], 0)` — Percentage (`0.00%`)
* `Total Lab Hours Allocated = SUMX(SUMMARIZE('education_performance_resources', 'education_performance_resources'[Department], 'education_performance_resources'[Semester]), CALCULATE(AVERAGE('education_performance_resources'[Lab_Hours_Allocated])))` — Whole number (`#,0`)
* `Total Lab Hours Used = SUMX(SUMMARIZE('education_performance_resources', 'education_performance_resources'[Department], 'education_performance_resources'[Semester]), CALCULATE(AVERAGE('education_performance_resources'[Lab_Hours_Used])))` — Whole number (`#,0`)
* `Lab Hours Gap = [Total Lab Hours Allocated] - [Total Lab Hours Used]` — Whole number (`#,0`)
