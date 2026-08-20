# NovaTech HR Analytics Dashboard

An HR analytics dashboard built in Power BI Desktop for a fictional Japanese
mid-size company, "NovaTech Inc." This is my second Power BI portfolio project,
built as a hands-on exercise in workforce analytics — going beyond basic
charting into cross-dimensional analysis (department x gender x location) and
color-encoding conventions for executive reporting.

![dashboard](./dashboard.png)

---

## Project Overview

NovaTech Inc. is a fictional IT/manufacturing company with approximately 186
employees across a Tokyo headquarters and three regional offices (Osaka,
Nagoya, Fukuoka), organized into 7 departments: Sales, Engineering,
Marketing, HR, Finance, Customer Support, and Corporate Planning.

## Business Problem

HR leadership suspected attrition had been rising, but had no data-backed way
to explain **which** departments were losing people or **why**. Overtime and
salary levels were also known to vary by department, but had never been
visualized or connected back to attrition. The Head of HR requested a
dashboard that could support a data-driven discussion at the next executive
meeting — one that a non-technical, time-constrained audience (HR Director,
executives) could interpret in seconds.

## Dataset

`hr_data.csv` — 186 employee records, including:

| Column | Description |
|---|---|
| EmployeeID | Employee number |
| Department | 7 departments |
| Location | Tokyo HQ / Osaka / Nagoya / Fukuoka |
| Hire Date | Date of hire |
| Attrition | Yes / No |
| Age | 22-60 |
| Gender | Male / Female |
| Job Title | Level within department (Assistant -> Director) |
| Salary | Annual salary (JPY) |
| Overtime Hours | Average monthly overtime |
| Performance Rating | 1-5 |
| Tenure (Years) | Years since hire date |

## Dashboard

**KPI cards:** Total Headcount, Average Age, Average Salary, Average Tenure,
Average Overtime, Attrition Rate

**Charts:**
- Headcount by Department (bar)
- Average Salary by Department (bar, blue gradient - neutral comparison)
- Attrition Rate by Department (bar, red gradient - highlights risk)
- Average Overtime by Department (bar, red gradient - highlights risk)
- Average Overtime by Performance Rating (bar)
- Gender Split (donut)

**Slicers:** Department, Location, Gender

**Design principle:** color is used consistently to encode meaning, not just
to decorate - red gradients are reserved for risk indicators (attrition,
overtime), while blue gradients are used for neutral comparisons (salary),
so the viewer can read severity at a glance without reading every label.

---

## Key Insights

- **Marketing has the highest attrition rate (20%)**, followed by Corporate
  Planning - despite neither department having unusually high overtime or
  below-average pay. This suggests attrition is driven by factors beyond
  workload or compensation.

- **Overtime does not clearly predict attrition.** Engineering has the
  highest average overtime (30.4 hrs/month) but only mid-to-low attrition,
  while Sales has the second-highest overtime yet the lowest attrition rate.
  Overtime alone is not a reliable churn signal here.

- **Within Marketing specifically, overtime rises with performance rating**,
  suggesting high performers may be absorbing a disproportionate workload -
  a possible early warning sign for burnout-driven attrition in that
  department.

- **Attrition patterns differ by gender and location**: male attrition is
  highest in Corporate Planning, while female attrition is highest in
  Marketing. Corporate Planning also shows the highest attrition among all
  locations except Tokyo HQ.
  *(Verified interactively via the Gender and Location slicers on the
  dashboard.)*

- **Finance has the highest average salary and low attrition**, reinforcing
  that compensation alone does not explain the Marketing attrition problem -
  pointing toward softer factors (engagement, management, career growth) as
  the likely driver.

## Recommendation

Attrition in Marketing cannot be explained by workload or pay, and warrants
qualitative follow-up - engagement surveys or exit interviews - to identify
the underlying cause. In parallel, Engineering and Sales offer a useful
comparison case: both carry high overtime yet low attrition, and
understanding what retains employees there could inform retention strategy
for higher-risk departments.

---

## Skills Used

- Power BI Desktop (data modeling, DAX measures, interactive visuals, slicers)
- Power Query (data type correction, conditional column for age bands)
- DAX (`AVERAGE`, `COUNTROWS`, `CALCULATE`, `DIVIDE`)
- Conditional formatting (color gradients for risk vs. neutral metrics)
- Cross-filtering analysis (drilling into department attrition by gender and
  location using slicers)

## Tools

- Power BI Desktop
- Excel / CSV (source data)

## Lessons Learned

- A single metric rarely tells the full story - attrition only became
  explainable once overtime, salary, gender, and location were cross-examined
  together rather than viewed in isolation.
- Color should carry meaning, not just decoration. Reserving red for
  "risk" metrics and blue for neutral comparisons made the dashboard
  readable at a glance without over-explaining in text.
- Insights found through interactive filtering (not visible in a single
  static chart) still need to be made reproducible for the reader - a short
  note on how to verify a claim (e.g., "via the Gender slicer") keeps the
  analysis honest for a static, screenshot-based portfolio.
- A polished-looking dashboard can still contain a typo or a duplicated
  visual - a final review pass against the original business question is
  as important as the analysis itself.

## Files

```
.
├── hr_data.csv
├── HR_dashboard.pbix
├── dashboard.png
└── README.md
```
