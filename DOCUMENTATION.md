# Credit Score Analysis: Project Documentation

Clean Markdown version of `Credit_Score_Analysis_Documentation.pdf`. The content is the same; export artifacts in the PDF were removed.

## Project idea

The Credit Score Analysis Project is a data-driven analytics initiative that studies customer creditworthiness. It turns raw financial data into insights through data cleaning, modelling and visualisation, with the aim of helping financial institutions to:

- Reduce lending risk
- Identify reliable borrowers
- Improve decision-making with data
- Support customers' financial health through a better understanding of credit score behaviour

The project uses Power Query, Excel, Power BI and Tableau to process more than 148,000 monthly financial records and produce interactive dashboards that highlight key patterns and risk factors.

## Deliverables

### 1. Data processing and cleaning

Using Power Query and Excel, the team:

- Removed placeholder characters
- Fixed mixed data types
- Formatted numeric fields
- Cleaned missing values
- Standardised credit-history formats
- Merged and transformed multi-table datasets

The result was clean, structured datasets ready for modelling and visualisation.

### 2. Data modelling

- A relational data model linking customer, account, time and monthly-record tables
- DAX measures
- Calculated fields for the dashboards

### 3. Dashboards

**Power BI**

- KPI indicators (average credit score, risk tiers, debt-to-income)
- Slicers for demographic and time filtering
- Credit behaviour and income analysis
- Risk segmentation visuals

**Tableau**

- Story-style analytical flow
- Trend comparison and customer segmentation
- Payment behaviour patterns
- Comparative insights

## Dataset overview

| Dataset | Description | Rows |
|---|---|---|
| Dim_Customer_Uncleaned.csv | Customer demographic information | 12,509 |
| Dim_Account_Uncleaned.csv | Account-level data | 12,509 |
| Fact_Monthly_Records_Uncleaned.csv | Monthly financial behaviour records | 148,749 |
| Dim_Time_Uncleaned.csv | Calendar and time references | 12 |

## Findings reported by the team

These are descriptive observations from the dashboards, not the result of a statistical or predictive model.

1. **Credit score distribution:** most customers fall into "good" credit categories.
2. **Income and credit score:** higher income goes with higher credit scores.
3. **Payment delays:** late payments are associated with lower credit scores, which suggests a need for early-warning systems.
4. **Debt-to-income ratio:** high debt relative to income often goes with poor credit ratings.
5. **Credit history length:** longer history goes with higher stability and better credit scores.
6. **Account diversity:** customers with several credit products show better financial behaviour patterns.

## Recommendations

1. Early-warning systems to track behavioural changes and reduce defaults.
2. Income-based lending models for more accurate risk segmentation.
3. Financial-education programmes, especially for customers with short credit histories.
4. Debt-management support (counselling or consolidation) for high-risk customers.
5. Product-diversification strategies that encourage stable borrowers to use different credit types.

## Team (DEPI Team 3)

| Member | Role |
|---|---|
| Mark Ayman (team leader) | Data cleaning, Power BI, presentation |
| Rawan Mahmoud | Tableau and Power BI visualisations |
| Jana Ehab | Excel, analysis, Power BI |
| Filopater Hosny | Power BI implementation and dashboard building |

## Challenges and solutions

**Challenges:** large-dataset performance, missing values and mixed formats, complex transformations, synchronising work across several tools, tight deadlines.

**Solutions:** automated Power Query pipelines, splitting the cleaning work between members, iterative dashboard development, regular team reviews.

## Conclusion

The team cleaned and prepared more than 148,000 records, built a BI workflow across several tools, produced dashboards, identified key financial-behaviour patterns and drew up recommendations to support data-driven credit decisions.
