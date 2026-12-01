# HR Analytics Dashboard

An interactive Power BI dashboard that analyzes employee attrition across departments, age groups, education, job roles, salary slabs, years at company and gender.

**Tools:** Power BI, Power Query, DAX

## Overview

- Total employees: 1,470
- Total attrition: 237 (16.1%)
- Analysis by: department, age group, education, job role, salary slab, years at company, gender
- Interactive department slicer to filter the whole dashboard
- KPI cards: Employee Count, Attrition, Attrition Rate, Avg Age, Avg Salary, Avg Years

## Dashboard Preview

### Full Dashboard
![Dashboard 1](Screenshot%202026-12-01%20092405.png)

### Dashboard with Department Filter
![Dashboard 2](Screenshot%202026-12-01%20105059.png)

### Department Slicer
![Departments](selces_deparmennt.png)

## Key Insights

- The **26-35 age group** has the highest attrition in every department.
- The **"Upto 5k" salary slab** has the most attrition, so lower pay is linked with more employees leaving.
- **Sales** has the highest attrition rate (20.6%), followed by Human Resources (19.0%) and Research & Development (13.8%).
- **Laboratory Technician** (62), **Sales Executive** (57) and **Research Scientist** (47) are the job roles with the most attrition.

## What I Did

- Cleaned and transformed the data in **Power Query** (created a salary slab column and a sort-order column).
- Created measures such as Attrition Rate and Average Age using **DAX**.
- Built donut, column, bar, area and matrix visuals with a custom background and a department slicer.

## Files

- `Hr Analytics Dashboard.pbix`: Power BI report file
- `HR_Analytics.csv`: dataset
- `BG12.jpg`: dashboard background image
- Screenshots: dashboard preview images
