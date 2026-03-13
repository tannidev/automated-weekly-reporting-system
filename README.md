# Automated Weekly Reporting System

## Project Overview
In this project, I built a simple automated reporting workflow in Python to turn churn data into a professional weekly report.

The notebook loads a customer churn dataset, calculates key business KPIs, identifies at-risk members, generates charts, creates a PDF report, and prepares an email with the report attached in demo mode.

The main goal of this project was to show how repetitive reporting tasks can be automated so that stakeholders can get timely insights without manually building the same report every week.

## Why I Did This Project
In many business settings, reporting takes a lot of repetitive manual work. Teams often need the same weekly metrics, charts, and summaries in a clean format that can be shared quickly.

I built this project to show how Python can help automate that process by:
- calculating KPIs automatically
- generating charts automatically
- creating a PDF report automatically
- preparing a stakeholder email automatically

This kind of workflow can save time and make reporting more consistent.

## Dataset
- **File used:** `gym_churn_us.csv`
- **Source:** Kaggle
- **Note:** The raw dataset is not included in this repository.

## Tools Used
- Python
- pandas
- numpy
- matplotlib
- seaborn
- ReportLab
- Jupyter Notebook

## What This Project Does
The notebook follows this workflow:

1. Loads the churn dataset  
2. Calculates weekly KPI-style summary metrics  
3. Identifies at-risk members using a simple business rule  
4. Creates chart image files automatically  
5. Creates folders for generated outputs  
6. Builds a PDF report with KPIs, charts, and recommendations  
7. Prepares an email with the PDF attached in demo mode  

## Data Loaded
The notebook loads:

`gym_churn_us.csv`

From the notebook output:
- **Dataset shape:** 4,000 rows × 14 columns

## KPI Summary
The project calculates a small executive summary section for the report, including:
- total members
- churned members
- retained members
- churn rate
- retention rate

Based on the notebook output:
- **Total Members:** 4000  
- **Churned Members:** 1061  
- **Retained Members:** 2939  
- **Churn Rate:** 26.52%  
- **Retention Rate:** 73.47%  

## At-Risk Member Logic
This project also identifies at-risk members using a simple rule based on recent attendance.

A member is marked as at-risk if:

`Avg_class_frequency_current_month < 1.0`

This is a rule-based business filter, not a predictive model.

Based on the notebook output:
- **At-Risk Members:** 1043

## Charts Generated
The notebook automatically creates a `charts` folder and saves the following charts as image files:

1. **Churn Rate by Contract Type**  
   A bar chart showing churn rate across different contract periods

2. **Member Attendance Distribution**  
   A histogram showing the distribution of average class attendance

3. **Member Risk Distribution**  
   A pie chart showing safe vs at-risk members

Saved chart files:
- `charts/churn_by_contract.png`
- `charts/attendance_distribution.png`
- `charts/risk_distribution.png`

## PDF Report Generation
The notebook automatically creates an `outputs` folder and generates a PDF report using **ReportLab**.

The report includes:
- report title and date
- executive summary KPIs
- at-risk member count
- churn and attendance charts
- risk distribution chart
- recommended actions for the week

Generated output file:
- `outputs/Weekly_Churn_Report_<date>.pdf`

From the notebook output, the example generated report was:

- `outputs/Weekly_Churn_Report_2026-02-10.pdf`

## Recommended Actions Included in the Report
The PDF includes simple business recommendations such as:
- contacting at-risk members with a win-back offer or check-in call
- encouraging 1-month contract members to upgrade to longer plans
- promoting group classes to improve engagement

These recommendations make the report more actionable for business users instead of just descriptive.

## Email Preparation
The notebook also prepares an email in **demo mode** with the generated PDF attached.

The email includes:
- recipient list
- subject line
- short summary of key metrics
- attached PDF report

Example stakeholders used in the notebook:
- owner@freshstart.com
- marketing@freshstart.com
- ops@freshstart.com
- finance@freshstart.com
- sarah@freshstart.com

Important note:
This notebook **prepares** the email object, but it does **not actually send the email**.

## Business Value
This project shows how reporting can be automated in a practical business workflow.

Instead of manually calculating metrics, creating charts, exporting files, and drafting emails every week, the process can be streamlined into a repeatable Python-based reporting pipeline.

This kind of automation can help:
- reduce repetitive manual work
- improve reporting consistency
- speed up communication with stakeholders
- support faster decision-making

## Limitations
This project works well as a reporting automation demo, but there are still a few areas that could be improved.

For example:
- at-risk detection is based on a simple threshold rule rather than a predictive model
- the email step is only prepared in demo mode and is not sent
- scheduling is not yet implemented in the notebook
- the charts and report design could be made more polished in a production version

## Files in This Repository
- `automated reporting.ipynb` — notebook containing the reporting automation workflow
- `README.md` — project documentation

## How to Run
1. Open the notebook in Jupyter Notebook or JupyterLab  
2. Install the required Python libraries  
3. Place `gym_churn_us.csv` in the same folder as the notebook  
4. Run the notebook cells step by step  
5. Check the `charts` folder for generated images  
6. Check the `outputs` folder for the generated PDF report  

## Future Improvements
- Add real email sending with secure credentials handling
- Add scheduling with Task Scheduler or cron
- Improve the report layout and styling
- Replace the rule-based risk logic with a predictive churn model
- Turn the workflow into a scheduled production script

## Author
Tanni
