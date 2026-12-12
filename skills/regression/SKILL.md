---
name: regression
description: Router for regression analyses - simple linear, multiple linear (including hierarchical models and interactions), and logistic regression. Use when a researcher wants to predict or explain an outcome from one or more predictors, or needs to choose between linear and logistic models.
---

# Regression (Router)

| Situation | Sub-skill |
| :--- | :--- |
| Continuous outcome, one predictor | `simple-linear-regression` |
| Continuous outcome, two or more predictors (covariates, interactions, hierarchical steps) | `multiple-linear-regression` |
| Binary outcome (yes/no, pass/fail) | `logistic-regression` |

Nested/repeated data (participants within groups, repeated measures over time): use `multilevel-models`. Non-linear smooth relationships: `generalized-additive-models`. Count outcomes need Poisson/negative binomial GLMs (not covered here; say so).
