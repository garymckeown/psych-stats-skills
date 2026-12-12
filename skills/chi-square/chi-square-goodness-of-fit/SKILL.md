---
name: chi-square-goodness-of-fit
description: Conduct, diagnose, visualize, and report a chi-square goodness-of-fit test comparing observed category frequencies of one categorical variable with expected proportions. Use when a researcher asks whether category counts differ from equal or theoretically specified proportions.
---

# Chi-Square Goodness-of-Fit

## 1. Confirm Study Inputs
- One categorical variable `x` in `z` (or a vector of counts) and the **expected proportions**, stated *before* looking at the data (equal by default; otherwise theory- or population-based).
- Default to **R**; read `references/r-implementation.md`.

## 2. Audit Assumptions
1. Independence of observations (each case counted once).
2. Expected counts (N x p) all >= 5 (at minimum >= 1 with 80% >= 5).

If expected counts are too small, use an exact multinomial test or a Monte Carlo p-value rather than the asymptotic test.

## 3. Visualize
Bar chart of observed counts with expected counts overlaid.

## 4. Effect Size and Reporting
Report Fei or Cohen's *w* with CI, observed and expected counts, chi-square(df, *N*), and exact *p*. Follow up significant results with standardized residuals. Use placeholders until real output is available; **never fabricate output**.
