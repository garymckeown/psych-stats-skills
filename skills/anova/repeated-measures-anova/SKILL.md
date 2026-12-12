---
name: repeated-measures-anova
description: Conduct, diagnose, visualize, and report a repeated-measures (within-subjects) ANOVA, including sphericity tests, Greenhouse-Geisser/Huynh-Feldt corrections, post hoc pairwise comparisons, and mixed (between x within) designs. Use when the same participants are measured under three or more conditions or time points.
---

# Repeated-Measures ANOVA

## 1. Confirm Study Inputs
- **Long-format** data: participant ID `id`, within factor `time` (3+ levels), outcome `y`, optional between factor `group`. Reshape wide data first (`tidyr::pivot_longer`).
- Missing data: complete-case RM-ANOVA drops participants with any missing cell; if substantial, recommend `multilevel-models`.
- Default to **R**; read `references/r-implementation.md`.

## 2. Audit Assumptions
Independence **between** participants; normality of residuals in each condition; **sphericity** (Mauchly's test; assessed for factors with 3+ levels); no extreme outliers.

### Conditional Decision Rule
- **Sphericity violated:** report Greenhouse-Geisser (epsilon < ~0.75) or Huynh-Feldt corrected df, or use a multivariate (MANOVA) approach.
- **Non-normal / ordinal:** Friedman test with Wilcoxon-Nemenyi/paired Wilcoxon post hoc (Holm).
- **Missing data, unequal spacing, or covariates varying over time:** `multilevel-models`.
- **Two conditions only:** use `paired-t-test`.

## 3. Visualize
Spaghetti/slope plot of individual trajectories with condition means and 95% CIs (within-subject CIs preferred).

## 4. Effect Size and Follow-up
Generalised eta-squared (recommended for comparability across designs) or partial eta-squared with CI. Pairwise comparisons with Holm/Bonferroni adjustment, or planned contrasts (e.g., linear trend).

## 5. APA 7th Edition Reporting
*F*(df1, df2) with stated correction, *p*, effect size, Mauchly's W outcome, condition *M*/*SD*. **Never fabricate console output;** use placeholders.
