# Week 2 — Data Cleaning Report

Data cleaning phase of the DePaul University International Applicant Data Analysis project (Excelerate Data Visualization Trainee internship, Team 22).

## Contents
- Data cleaning report and/or notebook

## Summary

Using Python (Pandas) in Google Colab, the raw dataset was reduced from 7,543 rows / 80 columns to 3,738 rows / 16 columns. Key steps:
- Dropped 38 fully empty columns (e.g. Major, Status, Degree_Type)
- Dropped timestamp columns with high missingness
- Removed rows missing core fields (Country, College_1st_Choice, Intake, Given_Name, Email_ID)
- Removed irrelevant/PII columns (phone numbers, street addresses, etc.)
- Removed duplicate applicant records (CRM contact log had repeat entries)

