# bls-occupation-wage-demand

Final project for ML in Economics. The project examines whether demand for an occupation is associated with its pay, after accounting for the barriers to entering that occupation.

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
| Employment, 2025 (log) | Numeric | Demand | Table 1.2 |
| Employment change, percent, 2025 to 2035 | Numeric | Demand | Table 1.2 |
| Labor force exit rate, 2025 to 2035 annual average | Numeric | Demand | Table 1.10 |
| Occupational transfer rate, 2025 to 2035 annual average | Numeric | Demand | Table 1.10 |

Employment change, exit rate, and transfer rate are BLS projections, not observed values.

## Methods

A 2 × 2 design, compared with 5-fold cross-validated R² using the same folds for every fit:

| | Supply only | Supply + demand |
|:--|:--|:--|
| **Linear regression** | Baseline | Coefficients, p-values, 95% CIs for demand variables |
| **Random forest** | Baseline | Permutation importance for demand variables |

## Repository structure

```
bls-occupation-wage-demand/
├── data/
│   ├── occupation.xlsx                  # BLS 2025 to 2035 occupation workbook
│   ├── raw/                             # sheets extracted from the workbook, joined and subset
│   └── processed/                       # cleaned model-ready data (supply + demand, supply only)
├── docs/                                         # rendered PDFs
├── notebooks/
│   └── bls_occupation_wage_demand.qmd            # data cleaning and models (R)
└── README.md
```

## Status

Data has been obtained and cleaned. Analysis and Results are pending.