# bls-occupation-wage-demand

Final project for ML in Economics. The project examines whether demand for an occupation is associated with its pay, after accounting for the barriers to entering that occupation.

**Headline finding:** across 825 U.S. occupations, supply-side requirements (education, experience, training) have the largest associations with median annual wage, but adding demand-side variables raises cross-validated R² by 7.8 (linear regression) to 12.0 (random forest) percentage points. That gain comes from turnover: occupations with higher labor force exit and occupational transfer rates pay less. Employment size and projected growth barely matter.

Full write-up: [final report (PDF)](docs/final_report_bls_occupation_wage_demand.pdf).

## Repository structure

```
bls-occupation-wage-demand/
├── data/
│   ├── occupation.xlsx                  # BLS 2025 to 2035 occupation workbook
│   ├── raw/                             # sheets extracted from the workbook, joined and subset
│   └── processed/                       # model-ready data (s, sd, sd no emp)
├── docs/                                # proposal, progress, and final report PDFs
├── notebooks/
│   └── bls_occupation_wage_demand.qmd   # data cleaning, models, and saved results (R)
├── results/
│   ├── plots/                           # CV R² and adjusted R² bar charts
│   └── tables/                          # model fit table (.png, .txt)
│       ├── coeff/                       # LR coefficient tables (.png, .txt)
│       └── perm/                        # RF permutation importance tables (.png, .txt)
└── README.md
```

## Research question

In the United States, how is an occupation's median annual wage associated with demand-side variables when holding supply-side variables constant? How is the explained variation in median annual wage affected when a model includes demand-side variables on top of supply-side variables?

## Data

[BLS Employment Projections](https://www.bls.gov/emp/), 2025 to 2035 occupation workbook, included at `data/occupation.xlsx`:

- **Table 1.2:** Occupational projections and worker characteristics
- **Table 1.10:** Occupational separations and openings

The two tables are joined on `2025 National Employment Matrix code`. Each row is one detailed U.S. occupation. Of the 1,112 rows, only the 831 "Line item" rows are kept, because "Summary" rows aggregate their line items and would double count them. After removing 6 occupations with missing median wage, 825 remain.

| Variable | Type | Side | Source |
|:---------|:-----|:-----|:-------|
| Median annual wage, 2025 (log) | Numeric | Outcome | Table 1.2 |
| Typical education needed for entry | Categorical | Supply | Table 1.2 |
| Work experience in a related occupation | Categorical | Supply | Table 1.2 |
| Typical on-the-job training | Categorical | Supply | Table 1.2 |
| Employment, 2025 (log) | Numeric | Demand (employment) | Table 1.2 |
| Employment change, percent, 2025 to 2035 | Numeric | Demand (employment) | Table 1.2 |
| Labor force exit rate, 2025 to 2035 annual average | Numeric | Demand | Table 1.10 |
| Occupational transfer rate, 2025 to 2035 annual average | Numeric | Demand | Table 1.10 |

Employment change, exit rate, and transfer rate are BLS projections, not observed values.

## Methods

A 2 × 3 design. Each model is compared with 5-fold cross-validated R² and adjusted R², using the same folds (seed 42) for every fit. The three feature sets are:

- **s:** supply-side variables
- **sd:** supply-side and demand-side variables
- **sd no emp:** sd without the two employment variables

| | s | sd | sd no emp |
|:--|:--|:--|:--|
| **Linear regression** | CV R², adj. R²; coefficients, p-values, 95% CIs | CV R², adj. R²; coefficients, p-values, 95% CIs | CV R², adj. R²; coefficients, p-values, 95% CIs |
| **Random forest** | CV R², adj. R²; permutation importance (all predictors) | CV R², adj. R²; permutation importance (all predictors) | CV R², adj. R²; permutation importance (all predictors) |

The random forest uses `ranger` with 500 trees, `mtry = 6`, and a minimum node size of 5. Variables are not standardized. Permutation importance comes from one forest per feature set, fit on all 825 occupations, using ranger's out-of-bag permutation importance (increase in mean squared error of log wage when a variable is shuffled).

## Results

### Model fit (5-fold CV)

|Feature set | LR R²| LR adj. R²| RF R²| RF adj. R²|
|:-----------|-----:|----------:|-----:|----------:|
|s           | 0.659|      0.653| 0.702|      0.697|
|sd          | 0.737|      0.732| 0.822|      0.818|
|sd no emp   | 0.730|      0.725| 0.815|      0.811|

### Linear regression coefficients

Outcome is log median annual wage. Coefficients are from fits on all 825 occupations, sorted from largest to smallest, with the intercept omitted.

#### Supply Only Model (s)

|Feature                                | Coefficient|p-value  | 95% CI low| 95% CI high|
|:--------------------------------------|-----------:|:--------|----------:|-----------:|
|educ_doctoral_or_professional_degree   |      0.8572|< 0.0001 |     0.7494|      0.9649|
|ojt_internship_residency               |      0.6632|< 0.0001 |     0.5606|      0.7657|
|educ_bachelors_degree                  |      0.5387|< 0.0001 |     0.4510|      0.6264|
|exp_5_years_or_more                    |      0.4792|< 0.0001 |     0.3748|      0.5835|
|educ_masters_degree                    |      0.4775|< 0.0001 |     0.3565|      0.5984|
|educ_associates_degree                 |      0.3618|< 0.0001 |     0.2562|      0.4673|
|ojt_apprenticeship                     |      0.2274|0.0034   |     0.0753|      0.3795|
|educ_postsecondary_nondegree_award     |      0.2206|< 0.0001 |     0.1224|      0.3188|
|exp_less_than_5_years                  |      0.1830|< 0.0001 |     0.1195|      0.2466|
|ojt_long_term_on_the_job_training      |      0.1776|0.0002   |     0.0861|      0.2691|
|educ_high_school_diploma_or_equivalent |      0.0894|0.0059   |     0.0259|      0.1530|
|educ_some_college_no_degree            |      0.0512|0.6522   |    -0.1716|      0.2740|
|ojt_moderate_term_on_the_job_training  |      0.0287|0.4039   |    -0.0387|      0.0961|
|ojt_short_term_on_the_job_training     |     -0.1553|< 0.0001 |    -0.2319|     -0.0787|

#### Supply and Demand Model (sd)

|Feature                                | Coefficient|p-value  | 95% CI low| 95% CI high|
|:--------------------------------------|-----------:|:--------|----------:|-----------:|
|educ_doctoral_or_professional_degree   |      0.6043|< 0.0001 |     0.5035|      0.7051|
|ojt_internship_residency               |      0.5604|< 0.0001 |     0.4699|      0.6510|
|exp_5_years_or_more                    |      0.4601|< 0.0001 |     0.3689|      0.5513|
|educ_bachelors_degree                  |      0.3739|< 0.0001 |     0.2951|      0.4528|
|educ_masters_degree                    |      0.2674|< 0.0001 |     0.1586|      0.3762|
|educ_associates_degree                 |      0.2610|< 0.0001 |     0.1674|      0.3547|
|exp_less_than_5_years                  |      0.1392|< 0.0001 |     0.0834|      0.1951|
|educ_postsecondary_nondegree_award     |      0.1314|0.0029   |     0.0452|      0.2175|
|educ_some_college_no_degree            |      0.1090|0.2736   |    -0.0863|      0.3043|
|ojt_long_term_on_the_job_training      |      0.1083|0.0082   |     0.0281|      0.1885|
|ojt_apprenticeship                     |      0.0838|0.2183   |    -0.0497|      0.2172|
|educ_high_school_diploma_or_equivalent |      0.0636|0.0250   |     0.0080|      0.1191|
|employment_change_pct_2025_35          |      0.0039|0.0020   |     0.0015|      0.0064|
|ojt_moderate_term_on_the_job_training  |      0.0000|0.9988   |    -0.0598|      0.0597|
|log_employment_2025                    |     -0.0238|< 0.0001 |    -0.0342|     -0.0133|
|transfer_rate_2025_35                  |     -0.0352|< 0.0001 |    -0.0465|     -0.0239|
|ojt_short_term_on_the_job_training     |     -0.0541|0.1193   |    -0.1222|      0.0140|
|exit_rate_2025_35                      |     -0.0594|< 0.0001 |    -0.0713|     -0.0476|

##### Demand-side coefficients across the interquartile range

To compare the demand-side coefficients with the supply-side dummies, each demand-side coefficient is multiplied by its interquartile range (IQR). This compares a typical low occupation (25th percentile) with a typical high occupation (75th percentile). Because the outcome is log wage, each result converts to a percent difference in median annual wage.

| Variable | Coefficient | IQR | Difference across IQR |
|:---------|------------:|----:|:----------------------|
| Exit rate | −0.0594 | 2.0 points | about 11% lower wage |
| Transfer rate | −0.0352 | 2.3 points | about 8% lower wage |
| Employment change | 0.0039 | 5.9 points | about 2% higher wage |

#### Supply and Demand Minus Employment Model (sd_no_emp)

|Feature                                | Coefficient|p-value  | 95% CI low| 95% CI high|
|:--------------------------------------|-----------:|:--------|----------:|-----------:|
|educ_doctoral_or_professional_degree   |      0.6479|< 0.0001 |     0.5473|      0.7486|
|ojt_internship_residency               |      0.5687|< 0.0001 |     0.4770|      0.6604|
|exp_5_years_or_more                    |      0.4453|< 0.0001 |     0.3532|      0.5374|
|educ_bachelors_degree                  |      0.3808|< 0.0001 |     0.3009|      0.4607|
|educ_masters_degree                    |      0.3095|< 0.0001 |     0.2007|      0.4184|
|educ_associates_degree                 |      0.2785|< 0.0001 |     0.1838|      0.3732|
|educ_postsecondary_nondegree_award     |      0.1457|0.0011   |     0.0586|      0.2328|
|exp_less_than_5_years                  |      0.1405|< 0.0001 |     0.0842|      0.1968|
|ojt_long_term_on_the_job_training      |      0.1268|0.0022   |     0.0459|      0.2077|
|ojt_apprenticeship                     |      0.0945|0.1703   |    -0.0407|      0.2297|
|educ_high_school_diploma_or_equivalent |      0.0638|0.0260   |     0.0076|      0.1199|
|educ_some_college_no_degree            |      0.0495|0.6209   |    -0.1470|      0.2460|
|ojt_moderate_term_on_the_job_training  |      0.0062|0.8383   |    -0.0538|      0.0662|
|transfer_rate_2025_35                  |     -0.0315|< 0.0001 |    -0.0429|     -0.0202|
|ojt_short_term_on_the_job_training     |     -0.0633|0.0707   |    -0.1319|      0.0054|
|exit_rate_2025_35                      |     -0.0633|< 0.0001 |    -0.0752|     -0.0513|

### Random forest permutation importance

All predictors, sorted from most to least important.

#### Supply Only Model (s)

|Variable                               |Permutation importance |
|:--------------------------------------|:----------------------|
|educ_doctoral_or_professional_degree   |0.088511               |
|educ_bachelors_degree                  |0.056512               |
|ojt_short_term_on_the_job_training     |0.043742               |
|ojt_internship_residency               |0.041574               |
|educ_high_school_diploma_or_equivalent |0.017036               |
|educ_masters_degree                    |0.014493               |
|ojt_moderate_term_on_the_job_training  |0.012831               |
|exp_5_years_or_more                    |0.010942               |
|educ_postsecondary_nondegree_award     |0.006828               |
|exp_less_than_5_years                  |0.005719               |
|educ_associates_degree                 |0.004636               |
|ojt_long_term_on_the_job_training      |0.001302               |
|ojt_apprenticeship                     |0.000481               |
|educ_some_college_no_degree            |0.000287               |

#### Supply and Demand Model (sd)

|Variable                               |Permutation importance |
|:--------------------------------------|:----------------------|
|exit_rate_2025_35                      |0.079216               |
|transfer_rate_2025_35                  |0.072994               |
|educ_doctoral_or_professional_degree   |0.021626               |
|ojt_short_term_on_the_job_training     |0.017301               |
|educ_bachelors_degree                  |0.015730               |
|ojt_internship_residency               |0.011734               |
|educ_high_school_diploma_or_equivalent |0.010319               |
|ojt_moderate_term_on_the_job_training  |0.007920               |
|exp_5_years_or_more                    |0.007596               |
|employment_change_pct_2025_35          |0.003995               |
|log_employment_2025                    |0.003511               |
|exp_less_than_5_years                  |0.002596               |
|educ_postsecondary_nondegree_award     |0.001856               |
|educ_masters_degree                    |0.001011               |
|ojt_long_term_on_the_job_training      |0.000844               |
|educ_associates_degree                 |0.000578               |
|educ_some_college_no_degree            |0.000009               |
|ojt_apprenticeship                     |-0.000026              |

#### Supply and Demand Minus Employment Model (sd_no_emp)

|Variable                               |Permutation importance |
|:--------------------------------------|:----------------------|
|exit_rate_2025_35                      |0.080016               |
|transfer_rate_2025_35                  |0.074357               |
|educ_doctoral_or_professional_degree   |0.021450               |
|ojt_short_term_on_the_job_training     |0.019701               |
|educ_bachelors_degree                  |0.018585               |
|educ_high_school_diploma_or_equivalent |0.010929               |
|ojt_internship_residency               |0.009948               |
|ojt_moderate_term_on_the_job_training  |0.009632               |
|exp_5_years_or_more                    |0.007802               |
|exp_less_than_5_years                  |0.002780               |
|educ_postsecondary_nondegree_award     |0.002472               |
|educ_masters_degree                    |0.002169               |
|ojt_long_term_on_the_job_training      |0.001108               |
|educ_associates_degree                 |0.000859               |
|ojt_apprenticeship                     |0.000072               |
|educ_some_college_no_degree            |0.000044               |

### Plots

| Linear regression, CV R² | Random forest, CV R² |
|:---:|:---:|
| ![Linear regression CV R²](results/plots/lr_r2.png) | ![Random forest CV R²](results/plots/rf_r2.png) |

Adjusted R² plots: [linear regression](results/plots/lr_adj_r2.png), [random forest](results/plots/rf_adj_r2.png).

## Analysis

**Supply-side variables have the largest associations with wage.** Holding everything else constant (sd linear regression), requiring a doctoral or professional degree is associated with about 83% higher median wage than requiring no formal credential, an internship or residency with about 75%, five or more years of experience with about 58%, and a bachelor's degree with about 45%.

**Among demand-side variables, turnover matters most.** A typical high-turnover occupation pays about 11% (exit rate) and 8% (transfer rate) less than a typical low-turnover occupation. Employment size and growth barely matter: an occupation with 10% more workers has only about 0.24% lower wage, and moving across the IQR of projected employment change is associated with about 2% higher wage.

**The random forest agrees.** It ranks exit rate and transfer rate as its two most important variables, over three times more important than a doctoral degree. This does not contradict the linear regression: a dummy like a doctoral degree applies only to the few occupations that require one, while every occupation has an exit and transfer rate that varies. Turnover therefore helps predict wage across all 825 occupations even though its effect on any single occupation is smaller than a degree's. The negative linear regression coefficients give the direction: higher-turnover occupations pay less.

**Demand-side variables add explained variance, and it is not employment leakage.** Adding the demand-side variables to the supply-side variables raises CV R² by 7.8 percentage points for linear regression (0.659 → 0.737) and 12.0 for the random forest (0.702 → 0.822). Dropping only the two employment variables (sd no emp) lowers R² by just 0.7 points, so the gain does not come from employment, itself a labor market equilibrium, leaking wage information. It comes from exit rate and transfer rate, matching the permutation importance.

## Conclusion

In the United States, holding supply-side variables fixed, the demand-side variables most associated with median annual wage are exit rate and transfer rate. Compared with the most associated supply-side variables, doctoral degree (+83%) and internship/residency training (+75%), exit rate and transfer rate have a smaller, opposite association (−11% and −8% across their IQRs). The employment variables have a near-negligible association: about −0.24% per 10% more workers, and about +2% across the IQR of projected employment change.

Accounting for demand-side variables on top of supply-side variables increases the explained variation in median annual wage by 7.8 (LR) to 12.0 (RF) percentage points, depending on the model.

## Limitations and extensions

- The data cover only one year of median annual wage (2025).
- Some demand-side variables, including exit rate and transfer rate, are BLS projections rather than observed data.
- A natural extension is to run the same cleaning and modeling pipeline on empirical data from one or more other years.

## Status

Complete. See the [final report](docs/final_report_bls_occupation_wage_demand.pdf).
