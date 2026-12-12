---
name: logistic-regression
description: Conduct, diagnose, visualize, and report a binary logistic regression predicting a two-category outcome from one or more predictors, with odds ratios, classification accuracy, and ROC/AUC. Use when a researcher asks to model a yes/no or 0/1 outcome, report odds ratios, check logistic assumptions, or evaluate classification performance.
---

# Logistic Regression

## 1. Confirm Study Inputs
- Binary outcome `y` (confirm which level is the "event"/reference), predictors, data frame `z`.
- Events per predictor (aim >= 10 in the smaller outcome category); check for class imbalance.
- Default to **R**; read `references/r-implementation.md`.

## 2. Fit, Then Audit Assumptions
Independent observations; binary outcome; linearity of the **logit** for continuous predictors; no severe multicollinearity; no influential cases; adequate events per predictor.

### Conditional Decision Rule
- **Complete/quasi-complete separation (huge coefficients/SEs):** use Firth penalised regression (`logistf`).
- **Non-linear logit:** add splines or `generalized-additive-models`.
- **Clustered data:** mixed-effects logistic regression via `multilevel-models`.
- **Poor calibration/fit:** report it honestly; do not rely on pseudo-R^2 alone.

## 3. Visualize
Predicted-probability plot for key predictors, ROC curve, and odds-ratio forest plot.

## 4. APA 7th Edition Reporting
Report OR with 95% CI, Wald *z* (or chi-square), *p* for each predictor; model chi-square(df), pseudo-*R*^2 (Nagelkerke), classification accuracy, and AUC. Express ORs on a meaningful scale. **Never fabricate console output;** use placeholders.
