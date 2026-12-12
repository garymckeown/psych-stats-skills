---
name: spearman-kendall-correlation
description: Conduct, visualize, and report rank-based correlations (Spearman's rho and Kendall's tau) between two ordinal or non-normal variables. Use when a researcher asks for a non-parametric correlation, has ordinal data, ties, monotonic non-linear relationships, or outliers that make Pearson inappropriate.
---

# Spearman and Kendall Rank Correlation

## 1. Confirm Study Inputs
- Variables `x`, `y` in data frame `z`; are they ordinal or continuous with outliers/skew?
- Choose method: **Spearman's rho** (default; many distinct values) or **Kendall's tau-b** (small n or many ties; better-behaved p-values).
- Default to **R**; read `references/r-implementation.md`.

## 2. Audit Assumptions
1. Independence of observations.
2. Relationship should be **monotonic** (check scatterplot with a loess smoother); a U-shaped relationship will give rho near zero despite a clear association.
3. Note the number of ties; exact p-values are unavailable with ties, so use the normal approximation and say so.

If the relationship is non-monotonic, say so and recommend modelling it (e.g., `generalized-additive-models` or polynomial regression) rather than reporting a rank correlation.

## 3. Visualize
Scatterplot with a loess smoother (optionally on ranks).

## 4. APA 7th Edition Reporting
Report rho (or tau), *n*, exact *p*, and bootstrapped 95% CI if available. Use placeholders (`[rho]`, `[n]`, `[p]`) until real output exists; **never fabricate output**.
