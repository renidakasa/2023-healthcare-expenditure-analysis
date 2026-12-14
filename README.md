# U.S. Healthcare Expenditure Analysis

**MEPS 2023 | R | Power BI**

## Overview
This project examines factors associated with annual healthcare expenditures in the United States, focusing on differences across age, income, insurance coverage, and payment sources.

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

## Dashboard
[Insert Power BI dashboard screenshot here.]

## Tools
R · Power BI · dplyr · survey

## Limitations
Findings are descriptive and identify associations, not causal relationships. Estimates represent the U.S. civilian noninstitutionalized population.

## Data Source
[MEPS 2023 Full Year Consolidated Data File – AHRQ](https://meps.ahrq.gov/data_stats/download_data/pufs/h251/h251doc.pdf)
