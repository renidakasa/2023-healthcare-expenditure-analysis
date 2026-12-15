# U.S. Healthcare Expenditure Analysis

**MEPS 2023 | R | Power BI**

## Overview
This project uses data from the 2023 Medical Expenditure Panel Survey (MEPS) to explore healthcare expenditures and health insurance coverage across the United States.

Using R for data cleaning and statistical analysis and Power BI for interactive visualization, the project examines patterns in healthcare spending and how insurance coverage varies across demographic and socioeconomic groups.

The analysis focuses on the U.S. civilian noninstitutionalized population.

Research Questions

- What factors are associated with higher annual healthcare expenditures?
- How does health insurance coverage vary across age, income, and sex?

## Data
- **Source:** Medical Expenditure Panel Survey (MEPS), 2023 Full Year Consolidated Data File (HC-251), AHRQ.
- **Sample:** 18,463 individuals with positive full-year survey weights.
- **Population:** U.S. civilian noninstitutionalized population.

## Methods
- Data cleaning and preparation in R.
- Survey-weighted descriptive analysis using the `survey` package.
- Weighted estimates accounting for survey weights, strata, and primary sampling units.
- Interactive data visualization in Power BI.

## Key Findings
- Average annual healthcare expenditure was **$7,487**.
- Healthcare spending increased substantially with age.
- Individuals aged 75+ had the highest average annual expenditure (**$16,633**).
- Private insurance represented the largest share of total healthcare payments.
- The weighted 90th percentile of annual healthcare expenditure was **$18,330**.

## Dashboards

<img width="1519" height="855" alt="USHealthcareExpenditureAnalysisDashboard_12-14-2026" src="https://github.com/user-attachments/assets/b75ed6de-8a5e-43b8-8407-770cd1bb11a2" />

1. Healthcare Expenditure Analysis

An interactive dashboard examining annual healthcare expenditures across age, income, and insurance groups. Explores average spending, payment sources, and high-expenditure patterns.

<img width="1419" height="795" alt="insurance_demographics_screenshot" src="https://github.com/user-attachments/assets/832a89e2-6bde-41ec-a816-b50275b47a4b" />

2. Health Insurance Coverage & Demographics

An interactive dashboard exploring health insurance coverage across demographic and socioeconomic groups, including age, income, and sex. Examines the distribution of insured and uninsured populations and compares uninsured rates across age groups.

## Tools
R · Power BI · dplyr · survey

## Limitations
Findings are descriptive and identify associations, not causal relationships. Estimates represent the U.S. civilian noninstitutionalized population.

## Data Source
[MEPS 2023 Full Year Consolidated Data File – AHRQ](https://meps.ahrq.gov/data_stats/download_data/pufs/h251/h251doc.pdf)
