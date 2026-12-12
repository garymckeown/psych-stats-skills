---
name: simple-linear-regression
description: Conduct, diagnose, visualize, and report a simple linear regression predicting a continuous outcome from one predictor. Use when a researcher asks to fit lm(y ~ x), check residual assumptions (linearity, normality, homoscedasticity, influential cases), interpret slope and R-squared, or plot the fitted line.
---

# Simple Linear Regression

## 1. Confirm Study Inputs
- Outcome `y` (continuous) and predictor `x` (continuous or binary) in data frame `z`.
- Whether centring `x` makes the intercept meaningful.
- Default to **R**; read `references/r-implementation.md`.

## 2. Fit, Then Audit Assumptions Before Interpreting
Assumptions concern the **residuals**, not the raw variables: independence, linearity, homoscedasticity, approximately normal residuals, and no unduly influential cases.

### Conditional Decision Rule
- **Non-linearity:** consider a polynomial/spline term or `generalized-additive-models`.
- **Heteroscedasticity:** use heteroscedasticity-consistent (HC3) standard errors.
- **Non-normal residuals (small n) or influential points:** bootstrap CIs or robust regression; run a sensitivity analysis excluding influential points and say which were excluded and why.
- **Clustered/repeated data:** switch to `multilevel-models`.
- **Assumptions hold:** proceed.

## 3. Visualize
Scatterplot with fitted line and CI band; diagnostic panel of residuals.

## 4. APA 7th Edition Reporting
Report *b* (unstandardized) with 95% CI, standardized beta, *t*(df), *p*, *R*^2 and adjusted *R*^2, *F*(df1, df2). **Never fabricate console output;** use placeholders until real results exist.
