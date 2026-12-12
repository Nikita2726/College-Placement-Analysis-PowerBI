# College Placement Analysis | Power BI

## Project Overview

This project focuses on analysing college placement data using Power BI. The dashboard helps understand placement performance across colleges and identify student factors associated with placement outcomes.

The analysis uses a dataset of **10,000 students from 100 colleges**.

## Business Problem

Deans, faculty members, and the Placement Cell need to understand which student factors are associated with successful placements so they can identify students who may need additional support early.

This dashboard provides insights into student performance, skills, experience, and placement outcomes.

## Project Objectives

- Analyse overall college placement performance.
- Compare placement rates across colleges.
- Understand the relationship between CGPA, IQ, and placement.
- Analyse the role of communication skills, internships, and projects.
- Compare the profiles of placed and unplaced students.
- Identify areas where students may need improvement.

## Dataset Description

The dataset contains 10,000 student records and 10 columns.

The main attributes include:

- College ID
- IQ
- Previous Semester Result
- CGPA
- Academic Performance
- Internship Experience
- Extra-Curricular Score
- Communication Skills
- Projects Completed
- Placement Status

## Data Preparation

Data preparation was performed using Power Query in Power BI.

The steps included:

- Checking data types and column quality.
- Identifying unusual values.
- Creating cleaned CGPA and IQ columns.
- Checking for duplicate records.
- Creating CGPA and IQ categories for analysis.

## DAX and Calculated Columns

DAX was used to create calculated columns and measures for the dashboard.

Some important calculations include:

- Total Students
- Placed Students
- Not Placed Students
- Placement Rate
- Rate When 3+ Criteria Met
- Criteria Met

Four employability criteria were considered:

1. CGPA of 8 or above.
2. IQ above 110.
3. At least 2 completed projects.
4. Communication Skills score of 8 or above.

The `Criteria Met` calculated column counts how many of these four conditions each student satisfies.

## Dashboard Features

The interactive dashboard includes:

- Overall placement KPI cards.
- Top 10 colleges by placement rate.
- Placement rate by communication skills score.
- Placed vs Not Placed student profile comparison.
- Placement rate by CGPA and IQ bands.
- Placement rate by number of criteria met.
- Placement rate by CGPA band.
- College, internship, and projects slicers.

## Key Insights

- The overall placement rate is **16.59%**.
- A total of **1,659 students** are placed.
- The top 10 colleges have placement rates above the overall rate.
- Students with communication scores of 8–10 show higher placement rates than students scoring between 1 and 7.
- Placed students have higher average CGPA, communication skills, projects completed, and IQ.
- Students meeting at least 3 of the four defined criteria have a **99.6% placement rate** in the overall dataset.

These findings show patterns and associations in the dataset and can help the Placement Cell identify areas for further investigation.

## Tools and Technologies

- Power BI Desktop
- Power Query
- DAX
- CSV Dataset

## Project Files

- `Dashboard_project.pbix` – Power BI dashboard.
- `CollegePlacement.csv` – Dataset used for the analysis.

## Conclusion

This project demonstrates how Power BI can be used to transform raw placement data into meaningful insights. It helps analyse placement trends, compare student profiles, and identify areas where additional student support may be useful.

The goal is to support better, data-driven placement preparation and decision-making.

## Dashboard Preview

![College Placement Dashboard](Screenshots/dashboard_overview.png)
