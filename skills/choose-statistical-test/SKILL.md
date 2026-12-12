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
| Continuous | Compare to a value | `one-sample-t-test` |
| Continuous | 2 independent groups | `independent-t-test` |
| Continuous | 2 related measures | `paired-t-test` |
| Continuous | 3+ independent groups | `one-way-anova` |
| Continuous | 2 factors, between | `two-way-anova` |
| Continuous | 3+ repeated conditions | `repeated-measures-anova` |
| Continuous | 1 continuous predictor | `pearson-correlation`, `spearman-kendall-correlation`, or `simple-linear-regression` |
| Continuous | Several predictors | `multiple-linear-regression` |
| Binary | Predictors | `logistic-regression` |
| Categorical | Another categorical variable | `chi-square-independence` |
| Categorical | Expected proportions | `chi-square-goodness-of-fit` |
| Any | Nested/clustered or repeated with missing data | `multilevel-models` |
| Continuous | Non-linear relationships | `generalized-additive-models` |

## 3. Respond
Recommend one primary analysis plus the fallback if assumptions fail, explain the choice in two or three sentences, and flag design problems (pseudo-replication, small samples, multiple testing). Suggest `data-screening` first when data have not been checked. Do not choose a test based on which gives p < .05.

## 4. Boundaries and Hand-offs
- **Two groups only:** use the t-tests; three or more groups or conditions need ANOVA.
- **Continuous covariates (ANCOVA), mixed designs with missing data, or unbalanced repeated data:** use `multiple-linear-regression` or `multilevel-models`.
- **Association between two variables:** `pearson-correlation` when linear and roughly normal; `spearman-kendall-correlation` for ordinal data, monotonic non-linear relations, or influential outliers. Two categorical variables need a chi-square test, not correlation.
- **Paired/repeated categorical data** (e.g., before-after on the same people) need McNemar's test, which is not covered here; do not use chi-square.
- **Repeated or clustered data** (participants within groups, repeated measures over time): `multilevel-models`; non-linear smooth relationships: `generalized-additive-models`.
- **Count outcomes** need Poisson/negative binomial GLMs, which are not covered here; say so.
- Correlation does not imply causation; state this where relevant. Always report effect sizes with confidence intervals.
