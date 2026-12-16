# Educational Performance & Resource Allocation Dashboard

An interactive two-page **Power BI** dashboard analyzing student academic performance alongside departmental budget and lab hour allocations across **6 university departments** and **6 semesters (`2024-S1` – `2026-S2`)** covering **6,902 student records**.

## Dashboard Preview

### Academic Performance
![Academic Performance](assets/Academic%20Performance%20dashboard.png)

### Resource Allocation & Gaps
![Resource Allocation & Gaps](assets/Resource%20Allocation%20%26%20Gaps%20dashboard.png)
## Dashboard Pages

### 1. Academic Performance
* **Interactive Slicer:** Filter dynamically by `Department`.
* **KPI Cards:** `Total Students` (**6,902**), `Average Exam Score` (**75.55**), `Average GPA` (**3.02**), `Average Attendance %` (**84.71%**), and `Pass Rate %` (**96.35%**).
* **Visuals:**
  * **Combo Chart:** `Average Exam Score` and `Pass Rate %` by `Department`.
  * **Line Chart:** `Average Exam Score` trend across `Semester` (`2024-S1` to `2026-S2`).
  * **Scatter Chart:** `Average Attendance %` vs. `Average Exam Score` by `Department`, sized by `Total Students`.

### 2. Resource Allocation & Gaps
* **Interactive Slicer:** Synced `Department` slicer.
* **KPI Cards:** `Total Budget Allocated` (**$7,200,000**), `Total Budget Spent` (**$6,680,279**), `Budget Gap` (**$519,721**), `Budget Utilization %` (**92.78%**), and `Lab Hours Gap` (**3,769**).
* **Visuals:**
  * **Bar Chart:** `Total Budget Allocated` vs. `Total Budget Spent` by `Department`.
  * **Summary Table:** Department-level breakdown of student count, average exam score, budget allocated/spent, budget gap, budget utilization %, and lab hours gap.

## Key Takeaways
* Higher attendance and stronger academic performance trend upward across departments, with **Data Science & AI** leading average exam scores (**80.41**).
* While overall budget utilization is **92.78%**, **Electrical Engineering** runs a budget overrun (`Budget Gap` of **-$58,970**, **104.37%** utilization) and a lab hour deficit (**-1,195** hours), alongside a lab hour deficit in **Data Science & AI** (**-358** hours).
