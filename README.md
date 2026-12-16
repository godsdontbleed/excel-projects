# Student Performance Analysis Dashboard | Excel

## Business Problem
An academic department wants to understand how students are performing across courses, identify who is at risk of failing, and check whether the grading and attendance data support decision-making.

## Objective
Analyse 50 student records to answer operational questions (student lookups, course comparisons) and build a dashboard of KPIs and charts for quick decision-making.

## Dataset
50 records, 8 fields: Student ID, Name, Course, Midterm Marks, Final Marks, Grade, Attendance (%), Year.
*Sample dataset used for practice.*

## Approach
1. **Data lookup and retrieval:** answered 19 operational questions using `INDEX/MATCH`, `VLOOKUP` and a composite key (`ID-Course`).
2. **Aggregation and segmentation:** course-wise averages and counts using `AVERAGEIF`, `COUNTIF`, `MAXIFS`, `LARGE`.
3. **Business rules:** Pass/Fail flag with `IF`, and a GPA estimate using a grade-to-points lookup table.
4. **Dashboard:** KPI cards, a bar chart (average Final by course) and a pie chart (grade distribution).

## Key Findings

| Metric | Result |
|---|---|
| Average Final / Midterm | 63.72 / 63.78 |
| Pass rate (Final > 50) | 68% (34 of 50) |
| At-risk students (Final < 40) | 9 (18%) |
| Top performers (Final > 90) | 8 (16%) |
| Estimated GPA | 2.18 |
| Most common grade | B (26%) |

**Course performance**
- **Computer** has the highest average Final (69.88). **Science** has the lowest (57.44) and the most at-risk students (3 of the 9 with Final below 40).
- **Math** has the largest enrolment (14 students) and the lowest average attendance (74.9%).

**Cohort comparison**
- The 2024 cohort outperforms 2023 on average Final (65.6 vs 62.5) and attendance (84.0% vs 75.3%).

**Data quality observations**
- Grades do not align with marks. For example, 3 students graded "A" scored below 40 in Final, and the average Final for grade D (67.5) is higher than for grade A (64.4). The grading logic should be audited before the grade column is used for reporting.
- Attendance has almost no correlation with Final marks (r = 0.02), so in this data attendance alone does not predict performance.

## Recommendations
1. Provide additional support in **Science**, which has the lowest average and the most at-risk students.
2. Review how grades are assigned, since they do not match scores.
3. Track the 9 students with Final below 40 for early intervention.
4. Investigate why Math attendance is lowest.

## Tools and Excel Functions
`INDEX` · `MATCH` · `VLOOKUP` · `COUNTIF` · `AVERAGEIF` · `MAXIFS` · `LARGE` · `MODE.SNGL` · `IF` · Pivot Tables · Charts

## Dashboard Preview
![Dashboard](dashboard.png)

## Files
- `Student_Performance_Dashboard.xlsx`: dataset, lookup answers and dashboard

## Skills Demonstrated
Data cleaning and validation · Lookup and aggregation formulas · KPI design · Data visualization · Business insight and recommendations
