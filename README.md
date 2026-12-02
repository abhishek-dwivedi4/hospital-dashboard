# Hospital Admissions Dashboard

An interactive dashboard built on a cleaned hospital admissions dataset (54,860 patient records, May 2019 to May 2024).

**Live demo:** (https://abhishek-dwivedi4.github.io/hospital-dashboard/)

## Features
- 5 KPIs: patients, average stay, total billing (USD), average bill per patient, emergency share
- 7 charts: admissions by month, admission type, patients by condition, billing by insurance provider, test results, age group and gender, medication
- 5 filters (year, condition, admission type, gender, insurance) that update every KPI and chart together
- Light and dark mode, responsive layout

## Files
| File | What it is |
|---|---|
| `index.html` | The dashboard. Open it in a browser. The data is embedded in the page, and Chart.js loads from a CDN, so it needs internet. |
| `data/healthcare_dataset_clean.csv` | The cleaned dataset (54,860 rows, 20 columns) for use in Excel, Power BI or Python. |

## Data cleaning
Source: Kaggle "Healthcare Dataset" by Prasad Patil (synthetic records, 55,500 rows).
- Removed 534 exact duplicate rows and 106 rows with negative billing amounts
- Fixed random capitalisation in Name and Doctor, and removed titles (Mr., Mrs., Dr., MD, Jr. and similar)
- Standardised dates to `YYYY-MM-DD` and checked that no discharge date is before its admission date
- Added columns: Patient ID, Age Group, Length of Stay (days), Admission Year, Admission Month

## Notes
- All patient data is synthetic. No real patients are involved.
- May 2019 and May 2024 are partial months, so they look low in the monthly chart.

## Tech
HTML, CSS, JavaScript and [Chart.js](https://www.chartjs.org/). Data prepared with Python (pandas).

Made by Abhishek Dwivedi.
