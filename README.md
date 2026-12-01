# HR Dashboard (Excel)

An interactive Excel dashboard that turns raw employee records into clear workforce insights, helping HR teams track headcount, attrition and employee demographics in one place.

<img width="810" height="335" alt="HR_Dashboard" src="https://github.com/user-attachments/assets/b8012b34-75c7-4738-b4a6-6b43956d1e87" />


## Project Overview

HR teams need quick answers to questions such as: How many employees do we have? Who is leaving? Which departments and grades are most affected? This project answers them with a single, filterable dashboard built on about 188 employee records.

## Key Features

- **Employee status tracking:** On-Board, Attrition and Transfer
- **Workforce breakdown** by gender, employee type, department, grade and marital status
- **Tenure analysis:** employees grouped from under 1 year to 5+ years of service
- **Joining trends** by year
- **Interactive slicers** to filter the whole dashboard with one click
- **Pivot-table driven** summaries that refresh when the data changes

## Dataset

The data sits in an Excel Table (`HR_Table`) with these fields:

| Field | Description |
|---|---|
| Emp Status | On-Board / Attrition / Transfer |
| Movement | Type of movement (e.g. IJP) |
| Emp Id / Name | Employee identifiers |
| Date of Joining / Relieving | Employment dates |
| Reporting Manager | Direct manager |
| Emp Type | Contract and other employment types |
| Category | Gender |
| Date of Birth | Used for demographic analysis |
| Marital Status | Single / Married |
| Grade | Job grade |
| Department | e.g. Operations, Accounting |
| Total Experience | Years of experience |
| Year | Year of joining (calculated) |
| Tenure | Service band such as "2+ years" (calculated) |

## Workbook Structure

| Sheet | Purpose |
|---|---|
| `Sheet1` | Cleaned source data (Excel Table) |
| `Pivot` | Pivot tables that feed the dashboard |
| `Dashboard` / `HR Dashbaord` | Final visual dashboard with charts and slicers |

## Tools and Techniques

- Microsoft Excel
- Pivot Tables and Pivot Charts
- Slicers for interactive filtering
- Excel Tables and structured references
- Formulas (`YEAR`, `DATEDIF`, nested `IF`) for year and tenure bands
- Macro-enabled workbook (`.xlsm`)

## How to Use

1. Download `HR_Analytics_Dashboard.xlsm` from this repository.
2. Open it in Microsoft Excel (desktop version recommended).
3. If prompted, click **Enable Content** or **Enable Macros**.
4. Go to the dashboard sheet and use the slicers to filter by status, department, grade and more.
5. To update the data, edit `Sheet1`, then go to **Data > Refresh All**.

> Slicers and pivot features may not display correctly in Excel Online or on mobile.

## Key Insights

*Add 3 to 4 findings from your dashboard here, for example the department with the most attrition or the gender split of the workforce.*

## Author

**Mariam Tonni**
Data Analyst | BSc and MSc in Statistics, Jahangirnagar University

[GitHub](https://github.com/mariamtonni01) | mariamtonni01@gmail.com
