# Credit Score Analysis (DEPI Technical Project)

Cleaning, modelling and visualising customer credit data to study what is associated with creditworthiness, using Power Query, Excel, Power BI and Tableau.

## Data

| Table | Content | Rows |
|---|---|---|
| Customer dimension | Customer demographics | 12,509 |
| Account dimension | Account-level data | 12,509 |
| Monthly records (fact) | Monthly financial behaviour | 148,749 |
| Time dimension | Calendar reference | 12 |

## Workflow

1. **Cleaning (Power Query, Excel):** removed placeholder characters, fixed mixed data types, handled missing values and standardised credit history formats.
2. **Modelling:** built relationships between the dimension and fact tables and added DAX measures.
3. **Dashboards:** Power BI (KPIs, slicers, risk segmentation) and Tableau (story-style trend and segment comparison).

## Key findings

- Most customers fall into the "good" credit category.
- Higher income and longer credit history go with higher credit scores.
- Late payments and a high debt-to-income ratio go with poorer scores.
- Customers with several credit products show better financial behaviour.

## Recommendations

Early warning systems for payment delays, income-aware risk segmentation, financial education for customers with short histories, and debt management support for high-risk customers.

## Files

| File | Description |
|---|---|
| `Final UNCleaned.xlsx` | Raw data |
| `FinalTechmicalProject Cleaned New.xlsx` | Cleaned data |
| `Cleaning Code.txt` | Power Query (M) cleaning steps |
| `Cleaning Query.pbix` | Power BI file for cleaning queries |
| `Final P.pbix` | Power BI dashboard |
| `TABLEAU_DASHBOARD_FINAL.pdf` | Tableau dashboard export |
| `Project Charts.xlsx` | Excel charts |
| `Credit_Score_Analysis_Documentation.pdf` | Project documentation |
| `Credit-Score-Analysis-Project.pptx` | Presentation |

## How to open

Open the `.pbix` files in Power BI Desktop. The Power Query code points to a local path (`E:\Documents\DEPI\...`), so change the data source to your copy of `Final UNCleaned.xlsx` before refreshing.

## Team 3, DEPI Program

| Member | Role |
|---|---|
| Mark Ayman (Team Leader) | Data cleaning, Power BI, presentation |
| Rawan Mahmoud | Tableau and Power BI visualisations |
| Jana Ehab | Excel, analysis, Power BI |
| Filopater Hosny | Power BI implementation and dashboards |
