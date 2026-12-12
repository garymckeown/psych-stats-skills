---
name: data-screening
description: Screen and describe a dataset before inferential analysis - descriptive statistics, variable types, missing data patterns, outliers, distributions, coding errors, and tidy restructuring. Use when a researcher asks for descriptive statistics, wants to check or clean data, inspect missingness or outliers, or reshape between wide and long formats before analysis.
---

# Data Screening and Descriptives

## 1. Confirm Inputs
- Data file/data frame, codebook (variable meanings, units, valid ranges), design (between/within, nesting), and planned analyses.
- Never send identifiable participant data to external services; use anonymised or summary data.
- Default to **R**; read `references/r-implementation.md`.

## 2. Screen in Order
1. **Structure:** variable types, factor levels, duplicates, impossible values, range checks, inconsistent coding.
2. **Missingness:** amount per variable and per case, pattern (MCAR/MAR/MNAR considerations). Do not impute silently; recommend complete-case, multiple imputation, or mixed models according to the mechanism and the planned analysis, and report the choice.
3. **Distributions and outliers:** histograms/Q-Q plots; flag outliers with transparent rules (|z| > 3.29, IQR, or Mahalanobis for multivariate) but **investigate rather than delete automatically**; plan sensitivity analyses.
4. **Descriptives:** *n*, *M*, *SD*, median, IQR, skew, kurtosis (continuous); frequencies and percentages (categorical); by group when relevant.
5. **Restructure:** wide <-> long with `tidyr`, as the analysis requires.

## 3. Output
A short screening summary listing issues found, decisions taken (with rationale), and the analysis-ready dataset. Hand off to `choose-statistical-test` or the relevant test skill. **Never fabricate numbers;** report only executed output.
