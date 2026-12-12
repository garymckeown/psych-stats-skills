---
name: pearson-correlation
description: Conduct, diagnose, visualize, and report a Pearson product-moment correlation between two continuous variables. Use when a researcher asks to correlate two numeric variables, test the linear association, check linearity, normality and outliers, produce a scatterplot with regression line, or report r with a 95% CI in APA style.
---

# Pearson Correlation

Follow this four-stage workflow for the linear association between two numeric variables `x` and `y` in data frame `z`.

## 1. Confirm Study Inputs
- Both variables, their measurement level (continuous/interval), and the data frame.
- Hypothesis direction (two-tailed default) and whether one or several correlations are planned (if several, state the multiple-comparison correction, e.g., Holm).
- Software: default to **R**. Read `references/r-implementation.md` before writing R code.

## 2. Audit Assumptions First
1. **Independence** of observations (design check; repeated measures from the same person violate it - redirect to `multilevel-models`).
2. **Linearity** - inspect the scatterplot with a smoother.
3. **Bivariate normality / no extreme outliers** - Q-Q plots of each variable and check for high-leverage points; also check range restriction.

### Conditional Decision Rule
- **If the relationship is monotonic but non-linear, data are ordinal, or outliers are influential:** tell the researcher, recommend `spearman-kendall-correlation` (or a bootstrapped / robust correlation, and a sensitivity analysis with and without the outliers). Hold off presenting Pearson *p*-values as definitive.
- **If assumptions hold:** proceed.

## 3. Visualize
Scatterplot with raw points, linear fit and confidence band; optionally marginal distributions.

## 4. APA 7th Edition Reporting
Report *r*(df), exact *p*, 95% CI for *r*, and *n*. Interpret magnitude cautiously (r^2 as shared variance). **Never fabricate console output;** use placeholders (`[r]`, `[df]`, `[p]`, `[LL]`, `[UL]`) until real output is available.
