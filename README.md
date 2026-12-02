# Hospital Readmissions by Discharge Destination and Admission (SQL + pandas + Excel)

Analysis of 99,343 hospital encounters (UCI Diabetes 130-US Hospitals, 1999-2008) by discharge destination, admission source, and admission type.

![Executive Dashboard](screenshots/Dashboard_of_30-day_Readmissions_by_Discharge_and_Admission_Analysis.png)

## Question

This project split `IDS_mapping.csv` into three cleaned lookup tables, loaded them into SQLite, and re-evaluated the outputs in Excel dashboard to answer two core operational questions:
1. Which patients come back within 30 days, by where they were discharged to and how they were admitted?
2. Which groups have the highest and lowest 30-day readmission rates?

## Data

- **Source:** UCI Machine Learning Repository, "Diabetes 130-US Hospitals for Years 1999-2008" (https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008). The citation and license URL: https://creativecommons.org/licenses/by/4.0/ and citation: Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). Diabetes 130-US Hospitals for Years 1999-2008. UCI Machine Learning Repository. https://doi.org/10.24432/C5230J
- **Size:** There are 101,766 rows and 50 columns, then 99,343 rows after exclusions.
- **What a row means:** each row is one hospital encounter (a stay of 1 to 14 days), not one patient. The encounters come from 69,990 unique patients, so some patients appear more than once.
- **Outcome column:** `readmitted` (`<30` = readmitted within 30 days, `>30` = after 30 days, `NO` = not readmitted).
- **Files:** `diabetic_data.csv` (row source) and `IDS_mapping.csv` (decodes admission type, discharge disposition, and admission source into three lookup tables).
- **Excluded codes:** In `IDS_mapping.csv`, codes 11, 13, 14, 19, 20, and 21 mean the patient died or went to hospice.

## Project Structure

```text
diabetes-discharge-readmission/
├── diabetic_readmissions_data/
│   ├── IDS_mapping.csv           # Stacks three lookup tables
│   └── diabetic_data.csv         # Row source CSV
├── screenshots/                  # Dashboard preview images
├── outputs/
│   ├── project2_tables.xlsx      # with the four plain tables             
│   └── project2_report.xlsx      # Operational dashboard with hospital analysis
├── discharge_analysis.ipynb       # Evaluates 30-day readmissions by discharge and admission
└── README.md
```

## Methods

- **Tools:** Python (pandas) and SQLite JOINs in Jupyter Notebook, and Excel.
- **30-day readmission rate:** the percentage of encounters with `readmitted = '<30'`.
- **Cleaning decision:** Excluded 2,423 encounters with discharge codes (11, 13, 14, 19, 20, 21) for expired (death) or hospice. Used LEFT JOIN to keep every encounter, even when a code has no description in each lookup table (add up to 99,343 encounters, so no encounters are lost).
- **Excel Analysis:** Rebuild the discharge destination table in Excel with COUNTIFS to check. Create a dashboard sheet to visualize the associations.
- **Data Transformation:** Groups under 100 encounters are combined into "Other (each group < 100 encounters)". 

## Key findings

- **Discharge Destination:** Patients discharged home had a 30-day readmission rate of 9.3% (60,234 encounters), compared with 27.7% for patients discharged to a rehab facility (1,993 encounters). Rehab discharges were associated with about three times the rate. SNF is the largest group after home, with 13,954 encounters and a 14.7% rate.
- **Admission Source:** Encounters admitted through the emergency room (the largest source, 55,850 encounters) had a 12.0% rate, compared with 10.7% for physician referrals (29,168 encounters).
- **Admission Type:** Among the three main admission types (emergency, urgent, elective), rates ranged from 10.5% to 11.8%.

- **Caution:** rates are associations, not causes. 

## Limitations

- Rates are 30-day readmissions per encounter, not patients (one patient can appear more than once). 
- Data from 1999–2008.
- Groups with fewer than 100 encounters are combined into "Other (each group < 100 encounters)". 
- Groups with few encounters (for example Psychiatric discharges, 139 encounters,  HMO Referral, 185, and Not Mapped, 159)  have less stable rates, so treat them as hints, not firm conclusions.
- Patients sent to rehab or nursing facilities may be sicker to begin with.
- No adjustment for age or diagnosis.
- Some codes are NULL / Not Mapped.

## Files and how to run

1. This project requires Python 3 with `pandas`, `openpyxl`, and `Jupyter`. Install them by typing `pip install pandas openpyxl jupyter` in a terminal.app.
2. Download `discharge_analysis.ipynb` and `diabetic_readmissions_data` folder (which contains `diabetic_data.csv` and `IDS_mapping.csv`, or you can download them from the UCI page above).
3. Open `discharge_analysis.ipynb` in VS Code, create additional folders as needed (such as `outputs/` and `diabetic_readmissions_data/`), and update the file paths if needed.
4. Choose **Restart, then Run All** at the top tab of VSC (Note: it will recreates `outputs/project2_tables.xlsx` with the four plain tables).
5. The notebook creates `outputs/project2_tables.xlsx`. The dashboard in `outputs/project2_report.xlsx` was built by hand in Excel from those tables.

## What I would do next

**Next move:** 
1. Examime whether the dataset contains a large number of repeat patients by measuring the `patient_nbr`, and whether repeat patients account for a large share of 30-day readmissions.
2. Compare rates for repeat patients vs. first-time patients.