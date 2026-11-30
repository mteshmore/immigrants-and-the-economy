# Immigration and the Economy

Group project (INF1344, University of Toronto) comparing employment income by immigration status in Ontario, using the 2021 Census Individuals File (Public Use Microdata File). Written in R.

**My role:** I wrote the R code for the employment income analysis: I filtered the 800K+ record national file to Ontario records, cleaned and transformed the data, ran descriptive statistics, and fit and checked a linear regression. The group presentation covers the full project, including income tax, employment rates, and PCA.

## Question
How does employment income differ between immigrants and non-immigrants, and how does it vary by age group and education level?

## Data
Individuals File, 2021 Census of Population (Public Use Microdata File), a 2.7% sample of the Canadian population, from Statistics Canada: https://www150.statcan.gc.ca/n1/en/catalogue/98M0001X2021001

The file is not included in this repository because it is too large for GitHub. It is also available through the Odesi data portal for member institutions. To run the code, download the file, place it in `data/`, and update the path in section 2 of the Rmd.

## Method
- **Filtering and cleaning:** Kept Ontario records with valid employment income, valid immigration status and education, selected age groups, and 11 census metropolitan areas; recoded education, age, and immigration status; removed missing values and duplicates.
- **Transformation:** Employment income was heavily right-skewed, so I applied a signed square-root transformation and standardized to z-scores.
- **Analysis:** Descriptives by immigration status, plots by age group and education, a correlation matrix, and a linear regression with assumption checks (Durbin-Watson, QQ plot, residuals vs. fitted).

## Key findings
Employment income (the analysis in this repository):
- Median employment income was $61,000 for immigrants and $68,000 for non-immigrants. Means were $74,705 and $84,776.
- A linear regression on square-root income found a statistically significant association with immigration status (p < 2.2e-16), but a small effect: adjusted R² = 0.0096, so immigration status explains under 1% of the variation in income.
- The gap was smallest in the 25-34 age group. Residuals showed no autocorrelation (Durbin-Watson = 1.998).

Group results (see the presentation): non-immigrants paid higher average income tax ($17,629 vs. $13,185), employment rates were similar (87% vs. 87.5%), and after controlling for age, education, region, and ethnicity, immigration status did not predict employment. These are associations in a filtered sample, not causal effects.

## Limitations
- Employment income only, for selected Ontario regions and age groups.
- The file is a 2.7% sample, and this analysis does not apply census sample weights, so results describe the sample and not the full population.
- The "no education" category may have data integrity issues.

## How to run
Install R and the packages tidyverse, janitor, skimr, dplyr, scales, and lmtest. Open `Final-Project-Sub.Rmd` in RStudio and knit to PDF. The group presentation is in `INF1344_G2_Final_Presentation.pdf`.