---
name: correlation
description: Router for correlation analyses between two variables - Pearson product-moment and Spearman/Kendall rank correlations. Use when a researcher asks about association, relationship, or correlation between two continuous or ordinal variables, or needs to choose between parametric and rank-based correlation.
---

# Correlation (Router)

| Situation | Sub-skill |
| :--- | :--- |
| Two continuous variables, roughly linear, bivariate normal-ish, no influential outliers | `pearson-correlation` |
| Ordinal data, monotonic non-linear relation, heavy outliers, or small n with ties | `spearman-kendall-correlation` |

Two categorical variables: use `chi-square`. Predicting an outcome from one or more predictors: use `regression`. Correlation does not imply causation; state this in interpretation where relevant.
