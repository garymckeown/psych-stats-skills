---
name: independent-t-test
description: Conduct, diagnose, visualize, and report an independent-samples t-test comparing a continuous outcome between two independent groups. Use when a researcher asks to run an independent-samples or two-sample t-test (Welch or Student), check between-group normality and homogeneity of variance assumptions, or visualize group differences with boxplots, violin plots, or raincloud plots.
---

# Independent-Samples t-Test

Follow this four-stage workflow when helping a researcher compare the means of a continuous variable across two independent groups.

## 1. Confirm Study Inputs & Language
Before writing code, identify or confirm:
- **Data frame and variables:** The continuous numeric dependent variable (`x`), the two-level categorical grouping variable (`y`), and their parent data frame (`z`).
- **Hypothesis direction:** Two-tailed (default) or directional (`greater` / `less`).
- **Software environment:** Default to **R** unless the researcher specifies Python. Read `references/r-implementation.md` before generating R code.

## 2. Fit the Model & Audit Assumptions First
Generate code to fit the independent-samples *t*-test (defaulting to **Welch's *t*-test**, which does not assume equal group variances) and evaluate its assumptions **before** interpreting inferential statistics:
1. **Independence of observations:** Confirm via study design that observations within and between groups represent independent sampling units (not paired or repeated measures).
2. **Normality of residuals / within-group distributions:** Check residual normality formally and visually (Q-Q plot and group distributions) to detect severe skewness, heavy tails, or influential outliers.
3. **Homogeneity of variance:** Test whether group variances are comparable across the two levels of `y`.

### Conditional Decision Rule
- **If homogeneity of variance is violated, but normality holds:**
  - Note the variance discrepancy and confirm that **Welch's *t*-test** (`var.equal = FALSE`, the default) is specifically designed for unequal variances and remains valid to report.
- **If normality is violated or extreme outliers are present:**
  1. Alert the researcher and specify which assumption failed.
  2. Recommend appropriate remedies tailored to the data issue:
     - **Skewed distributions or ordinal-like scales:** Run a Wilcoxon rank-sum (Mann-Whitney *U*) test with a rank-biserial correlation effect size.
     - **Heavy tails or influential outliers:** Use Yuen's trimmed-means *t*-test or non-parametric bootstrapping (e.g., 5,000 resamples) for robust confidence intervals.
     - **Data anomalies:** Inspect extreme cases for coding errors and run a sensitivity check with and without outliers.
  3. Hold off on presenting parametric *p*-values as definitive until the diagnostic issue is addressed.
- **If assumptions hold:** Proceed to generate the full statistical summary and automated APA report.

## 3. Visualize Between-Group Differences
Generate a publication-quality plot illustrating the distribution of `x` across the two levels of `y`:
- Default to a **raincloud-style plot** (combining a violin/density curve, a boxplot showing median and IQR, and jittered individual observations) or offer a clean violin + boxplot hybrid when sample sizes are large.
- Overlay group means (and 95% confidence intervals or distinct point markers) so both distributional shape and mean differences are immediately visible.

## 4. APA 7th Edition Reporting
Provide the automated `report()` output alongside a clean APA 7th Edition reporting template:
- State whether Welch's or Student's *t*-test was used.
- Include group sample sizes ($n_1, n_2$), group means ($M$) and standard deviations ($SD$), mean difference with 95% CI, $t(\text{df})$, exact $p$-value, and standardized effect size (Cohen's $d$ or Hedges' $g$ with 95% CI).
- **Never fabricate or estimate console output.** If the code has not yet been executed on the researcher's data, use clear placeholders (`[M1]`, `[SD1]`, `[t]`, `[df]`, `[p]`, `[d]`) until console values are returned.
