---
name: generalized-additive-models
description: Conduct, diagnose, visualize, and report generalized additive models (GAMs) using mgcv for non-linear relationships with smooth terms, including basis dimension checks, concurvity, and model comparison. Use when a researcher suspects non-linear effects, wants to model curves or trends flexibly, or when linear regression residuals show systematic curvature.
---

# Generalized Additive Models

## 1. Confirm Study Inputs
- Outcome `y` and its distribution (gaussian, binomial, Poisson...); predictors to be smoothed (`s(x)`) vs. kept linear.
- Grouped/repeated data: add random-effect smooths (`bs = "re"`) or use factor-smooth interactions.
- Default to **R** (`mgcv`); read `references/r-implementation.md`.

## 2. Fit and Audit
Fit with REML. Check:
1. **Basis dimension (`k`)** adequate (`gam.check`: low k-index with significant p suggests increasing `k`).
2. **Residual diagnostics** appropriate to the family.
3. **Concurvity** among smooths.
4. Effective degrees of freedom (edf near 1 means essentially linear).

### Conditional Decision Rule
- **edf ~1 for all terms:** a linear model is simpler; justify using AIC comparison.
- **k too low:** increase `k` and refit.
- **Overfitting wiggliness / limited data:** keep `k` modest, use `select = TRUE`.
- **Interpretation:** describe smooths via plotted shape and effective df; avoid over-reading edges where data are sparse.

## 3. Visualize
Partial-effect smooth plots with CIs, plus predicted-vs-observed with raw data.

## 4. APA 7th Edition Reporting
Report for each smooth: edf, reference df, *F* (or chi-square), *p*; parametric terms like regression; adjusted *R*^2 / deviance explained; family and smoothing method (REML). **Never fabricate console output;** use placeholders.
