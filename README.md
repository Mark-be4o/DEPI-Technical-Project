# Credit Score Analysis: DEPI Technical Project

![Power BI](https://img.shields.io/badge/Power_BI-dashboard-F2C811?logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-dashboard-E97627?logo=tableau&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-Power_Query-217346?logo=microsoftexcel&logoColor=white)

Team project for the DEPI program (Team 3): a business-intelligence study of customer credit behaviour. Raw credit records were cleaned with Power Query and Excel, modelled in Power BI, and presented in Power BI and Tableau dashboards.

## Data

According to the project documentation, four source tables were used:

| Table | Content | Rows |
|---|---|---|
| Dim_Customer | Customer demographics | 12,509 |
| Dim_Account | Account-level data | 12,509 |
| Fact_Monthly_Records | Monthly financial behaviour | 148,749 |
| Dim_Time | Calendar references | 12 |

## What is in this repo

| File | Description |
|---|---|
| `Cleaning Code.txt` | Power Query (M) steps used to clean the monthly-records table: removing placeholder characters, fixing mixed data types, capping outliers and filling missing values |
| `Final UNCleaned.xlsx` | Raw, uncleaned source data |
| `FinalTechmicalProject Cleaned New.xlsx` | Cleaned dataset |
| `Cleaning Query.pbix` | Power BI file containing the cleaning queries |
| `Final P.pbix` | Final Power BI report |
| `Project Charts.xlsx` | Chart workbook |
| `DOCUMENTATION.md` | Written project documentation (clean Markdown version) |
| `Credit_Score_Analysis_Documentation.pdf` | Original PDF of the documentation; it contains some export artifacts, so prefer `DOCUMENTATION.md` |
| `Credit-Score-Analysis-Project.pptx` | Presentation deck |
| `TABLEAU_DASHBOARD_FINAL.pdf` | Export of the Tableau dashboard |

## Approach

1. **Cleaning:** Power Query and Excel, as listed above.
2. **Modelling:** relational model across the customer, account, time and monthly-record tables, with DAX measures.
3. **Dashboards:** Power BI (KPI cards, demographic and time slicers, risk segmentation) and Tableau (story-style comparison of customer segments and payment behaviour).

## Findings reported by the team

The documentation reports the following patterns; they are descriptive findings from the dashboards, not the output of a statistical or predictive model:

- Most customers fall into the "good" credit categories.
- Higher income is associated with higher credit scores.
- Late payments are associated with lower credit scores.
- High debt relative to income tends to go with poorer credit ratings.
- Longer credit history and a more diverse set of credit products are associated with better credit behaviour.

## Notes

- The cleaning script uses fixed value replacements for outliers and missing values (for example a constant for missing interest rates), which is a simplification worth reviewing before reuse.
- The cleaning script references a local file path from the original author's machine; update it to open your own copy of `Final UNCleaned.xlsx`.
- A duplicate copy of the documentation PDF was removed from the repo.

## Team

Team 3, DEPI program. Mark Ayman was team leader and handled data cleaning, Power BI and the presentation. Other members: Rawan Mahmoud (Tableau and Power BI), Jana Ehab (Excel, analysis, Power BI), Filopater Hosny (Power BI dashboards).

## License

MIT, see [LICENSE](LICENSE).

## Author

Mark Ayman · [GitHub](https://github.com/Mark-be4o)
