# DePaul University Applicant Data Exploration

Exploratory data analysis of the DePaul University applicant dataset, completed as part of the Excelerate Data Visualization Trainee internship.

## Overview

This project explores applicant data for DePaul University, covering cohorts 2023-2025. The dataset includes 7,543 rows, 80 columns, and 5,000 unique applicants recruited through a study group partnership channel. It captures each applicant's previous institution, background, and intended program at DePaul.

## Data Quality Findings

- 73 of 80 columns have missing values
- 2,543 duplicate rows representing repeat counsellor contact records (one applicant was contacted up to 48 times)
- Column names contain typos
- Phone numbers are stored in scientific notation instead of text

## How to Run

This notebook was built on Google Colab.

1. Open `purity_wanjiku_dataexploration.ipynb` in Google Colab
2. Run the first cell and upload the dataset file (`DePaul_Data+-+DePaul_Data (2).csv`) when prompted
3. Run the remaining cells in order to reproduce the EDA and charts

## Screenshots

| Top 10 Countries | Applicants by College |
|---|---|
| ![Top 10 Countries](chart1_countries.png) | ![Applicants by College](chart2_colleges.png) |

| Application Status | Top Programs |
|---|---|
| ![Application Status](chart3_status.png) | ![Top Programs](chart4_programs.png) |

| Intake Semester |
|---|
| ![Intake Semester](chart5_semester.png) |

## Visualizations

1. **Top 10 Countries of Origin** - India has the highest number of applicants (over 2,500), with very few African countries in the top 10.
2. **Applicants by Target College** - Jarvis College of Computing and Digital Marketing has the highest number of applicants, driven largely by Indian applicants applying to STEM/data science programs.
3. **Application Status Distribution** - Most applications were processed successfully.
4. **Top Programs** - Business Analytics has the highest number of graduate applicants.
5. **Intake Semester Distribution** - Fall is the most popular intake season.

## Key Insights

India dominates the applicant pool across countries, colleges, and programs. The Jarvis College numbers suggest DePaul leans towards a tech-focused institution, and the fall intake is clearly the most favourable season for applicants.

## Tools Used

- Python
- Google Colab
- Pandas
- Matplotlib

## Files

- `purity_wanjiku_dataexploration.ipynb` - Full data exploration and EDA notebook
- `Data_Eploration_And_EDA_Report.docx` - Written summary report with findings and visualizations

## Author

Purity Wanjiku Macharia
