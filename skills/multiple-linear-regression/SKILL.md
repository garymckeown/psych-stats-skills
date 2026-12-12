---
name: multiple-linear-regression
description: Conduct, diagnose, visualize, and report a multiple linear regression with two or more predictors, including hierarchical model comparison, interactions with simple slopes, and multicollinearity checks. Use when a researcher asks to predict a continuous outcome from several predictors, add covariates, compare nested models, test moderation, or report standardized coefficients and R-squared change.
---

# Multiple Linear Regression

## 1. Confirm Study Inputs
- Outcome `y`, predictors (numeric and categorical), covariates, and data frame `z`.
- Model-building plan decided **a priori** (blocks for hierarchical regression, interaction terms). Avoid stepwise selection; if the researcher requests it, warn about inflated Type I error and unstable estimates.
- Check events-per-predictor/sample size adequacy.
- Default to **R**; read `references/r-implementation.md`.

## 2. Fit, Then Audit Assumptions
Independence, linearity (partial residuals), homoscedasticity, normal residuals, no influential cases, and **low multicollinearity** (VIF; >5 warrants attention, >10 is serious).

### Conditional Decision Rule
- **High VIF:** inspect correlations; centre predictors for interaction terms, combine or drop redundant predictors, or use a theoretically justified composite.
- **Non-linearity:** add splines/polynomials or use `generalized-additive-models`.
- **Heteroscedasticity or influence:** HC3 standard errors, bootstrap CIs, sensitivity analysis.
- **Clustered data:** `multilevel-models`.
- **Interactions:** centre continuous predictors, probe with simple slopes / Johnson-Neyman, plot predicted values.

## 3. Visualize
Coefficient (forest) plot with CIs, partial-effect plots, interaction plot, and diagnostic panel.

## 4. APA 7th Edition Reporting
Provide a coefficient table (*b*, SE, 95% CI, beta, *p*), *R*^2, adjusted *R*^2, overall *F*; for hierarchical models, Delta *R*^2 and *F*-change. **Never fabricate console output;** use placeholders.
