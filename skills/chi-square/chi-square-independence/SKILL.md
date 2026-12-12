---
name: chi-square-independence
description: Conduct, diagnose, visualize, and report a chi-square test of independence between two categorical variables, including expected counts, Fisher's exact fallback, Cramer's V, odds ratios, and standardized residuals. Use when a researcher asks to cross-tabulate two categorical variables or test association in a contingency table.
---

# Chi-Square Test of Independence

## 1. Confirm Study Inputs
- Two categorical variables `x` and `y` in `z` (raw rows) or a pre-tabulated count table.
- Table size (2x2 or larger) - affects effect size and the continuity correction.
- Default to **R**; read `references/r-implementation.md`.

## 2. Audit Assumptions First
1. **Independence:** each observation appears in exactly one cell and participants contribute once.
2. **Expected counts:** all expected counts >= 1 and at least 80% >= 5. Check the expected table, not observed.

### Conditional Decision Rule
- **Expected counts too small:** use Fisher's exact test (Monte Carlo simulation for larger tables) or collapse categories only if theoretically justified. Do not collapse post hoc just to pass.
- **Paired data:** stop and recommend McNemar's test.
- **Assumptions hold:** proceed.

## 3. Visualize
Stacked/dodged proportion bar chart; optionally a mosaic plot or heatmap of standardized residuals.

## 4. Follow-up and Effect Size
Report Cramer's V (phi for 2x2) with 95% CI; for 2x2 add an odds ratio with CI. For larger tables, interpret cell-level standardized residuals (|residual| > ~2) rather than running unadjusted pairwise tests.

## 5. APA 7th Edition Reporting
Report chi-square(df, *N* = n) = value, *p*, and Cramer's V. **Never fabricate console output;** use placeholders until values are returned.
