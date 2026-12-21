# HR-Employee-Attrition-Analysis
End-to-end HR Employee Attrition  Analysis using Excel, MYSQL, and Power BI to analyze employee trends, Attrition rates, job satisfaction, and workforce insights.
HR Employee Attrition Analysis – Excel, SQL & Power BI.

## Project Overview

This project focuses on analysing employee attrition and workforce information using Microsoft Excel, MySQL and Power BI.
The objective is to understand employee attrition patterns, analyse workforce demographics, evaluate job satisfaction, explore salary distribution and identify factors associated with employee turnover.
The project uses a dataset containing 93K employee records to perform HR analytics and develop an interactive dashboard.

## Tools & Technologies

- Microsoft Excel
- MySQL
- MySQL Workbench
- Microsoft Power BI
- Power Query
- DAX
- Data Cleaning
- Data Analysis
- Data Visualization

## Dataset Description

The dataset contains 93,000 employee records with the following attributes:

- Employee ID
- Age
- Gender
- Department
- Job Role
- Monthly Income
- Job Satisfaction
- Years at Company
- Years Current Role
- Overtime
- Work Life Balance
- Business Travel
- Education
- Performance Rating
- Attrition

## Key Business Questions

1. What is the total number of employees?
2. What is the overall employee attrition rate?
3. Which departments have higher attrition?
4. What is the average monthly income by department?
5. How does job satisfaction relate to employee attrition?
6. How many employees work overtime?
7. What is the average employee age?
8. How do employees' years at the company compare with their years in their current role?
9. Which job roles have higher employee turnover?
10. How does work-life balance relate to attrition?

# SQL Analysis

Used MySQL to analyse employee information and answer important HR business questions.

1. Total Employee Count

SELECT COUNT(*) AS Total_Employees
FROM employee;

2. Employee Attrition Count

SELECT COUNT(*) AS Attrition_Count
FROM employee
WHERE Attrition = 'Yes';

3. Department-wise Employee Count

SELECT
    Department,
    COUNT(*) AS Employee_Count
FROM employee
GROUP BY Department;

4. Average Monthly Income by Department

SELECT
    Department,
    ROUND(AVG(Monthly_Income), 2)
    AS Average_Income
FROM employee
GROUP BY Department;

5. Department-wise Attrition Rate

SELECT
    Department,
    ROUND(
        SUM(CASE
            WHEN Attrition = 'Yes' THEN 1
            ELSE 0
        END) * 100.0 / COUNT(*), 2
    ) AS Attrition_Rate
FROM employee
GROUP BY Department;

## Power BI Dashboard Features

- Total employee KPI
- Employee attrition count
- Employee attrition rate
- Department-wise employee analysis
- Gender distribution
- Average monthly income
- Job satisfaction analysis
- Employee experience analysis
- Overtime analysis
- Work-life balance analysis

Project Workflow

Phase 1: Excel

- Explored the employee dataset.
- Performed initial data inspection and cleaning.
- Understood employee attributes and data structure.

Phase 2: MySQL

- Imported employee data into MySQL.
- Practised SQL queries using SELECT, WHERE, GROUP BY and HAVING.
- Used aggregate functions such as COUNT, SUM, AVG, MIN and MAX.
- Applied CASE WHEN statements.
- Performed department-wise and attrition analysis.
- Prepared SQL analysis results for Power BI.

Phase 3: Power BI

- Imported the employee data into Power BI.
- Performed data transformation.
- Created DAX measures for HR metrics.
- Designed an interactive HR analytics dashboard.
- Analysed employee demographics, income and attrition patterns.

Dashboard Preview
"HR Employee Attrition Dashboard = (https://drive.google.com/file/d/149FxAOvlPKz0GUZlaoPcpZT2_8I8z42T/view?usp=drive_link)

## Key Learnings

- Improved Excel data preparation skills.
- Developed practical MySQL query-writing skills.
- Practised aggregate functions, conditional calculations and GROUP BY analysis.
- Improved Power BI dashboard development skills.
- Learned to convert raw employee data into meaningful HR insights.
- Developed an understanding of employee attrition and workforce analytics.

## Project Files
- Power BI dashboard File.(https://youtu.be/uw1JqbTbfag)

## Conclusion

This project demonstrates practical knowledge of Excel, MySQL, Power BI, SQL analysis, data transformation and business intelligence.
It provides hands-on experience in analysing HR data and converting business requirements into meaningful analytical insights.

## Project

![image Alt](https://github.com/Premanandu1248/HR-Employee-Attrition-Analysis/blob/3554b1f2ff00ff17837748f0dce7c8398f0c7bfc/HR%20Analytical%20dashboard.png)
