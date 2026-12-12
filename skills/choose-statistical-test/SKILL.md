---
name: choose-statistical-test
description: Help a researcher choose an appropriate statistical test or model from their research question, variable types, and study design. Use when someone asks which test to use, how to analyse a design, or describes variables and hypotheses without naming an analysis.
---

# Choose a Statistical Test

## 1. Ask (only what is missing)
1. Research question and hypothesis direction.
2. **Outcome** variable: continuous, ordinal, binary, count, categorical.
3. **Predictors**: how many; categorical (how many levels) or continuous.
4. **Design:** between-subjects, within-subjects/repeated, mixed; any nesting/clustering; sample size; missing data.

## 2. Decision Guide

| Outcome | Predictors / design | Skill |
| :--- | :--- | :--- |
| Continuous | Compare to a value | `t-tests/one-sample-t-test` |
| Continuous | 2 independent groups | `t-tests/independent-t-test` |
| Continuous | 2 related measures | `t-tests/paired-t-test` |
| Continuous | 3+ independent groups | `anova/one-way-anova` |
| Continuous | 2 factors, between | `anova/two-way-anova` |
| Continuous | 3+ repeated conditions | `anova/repeated-measures-anova` |
| Continuous | 1 continuous predictor | `correlation` or `regression/simple-linear-regression` |
| Continuous | Several predictors | `regression/multiple-linear-regression` |
| Binary | Predictors | `regression/logistic-regression` |
| Categorical | Another categorical variable | `chi-square/chi-square-independence` |
| Categorical | Expected proportions | `chi-square/chi-square-goodness-of-fit` |
| Any | Nested/clustered or repeated with missing data | `multilevel-models` |
| Continuous | Non-linear relationships | `generalized-additive-models` |

## 3. Respond
Recommend one primary analysis plus the fallback if assumptions fail, explain the choice in two or three sentences, and flag design problems (pseudo-replication, small samples, multiple testing). Suggest `data-screening` first when data have not been checked. Do not choose a test based on which gives p < .05.
