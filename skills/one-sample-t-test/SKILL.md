---
name: one-sample-t-test
description: Conduct, diagnose, visualize, and report a single-sample (one-sample) t-test comparing a continuous sample variable against a known population mean or theoretical benchmark. Use when a researcher asks to run a one-sample or single-sample t-test, compare a sample mean against a fixed reference value, check single-sample normality assumptions, or visualize a sample distribution relative to a benchmark.
---

# One-Sample (Single-Sample) t-Test

Follow this four-stage workflow when helping a researcher test whether the mean of a continuous sample variable differs from a known population mean or theoretical benchmark ($\mu$).

## 1. Confirm Study Inputs & Language
Before writing code, identify or confirm:
- **Data frame and target variable:** The continuous numeric variable (`x`) and its parent data frame (`z`).
- **Population benchmark (`mu` / `y`):** The fixed reference value against which the sample mean is compared.
- **Hypothesis direction:** Two-tailed (default) or directional (`greater` / `less`).
- **Software environment:** Default to **R** unless the researcher specifies Python. Read `references/r-implementation.md` before generating R code.

## 2. Fit the Model & Audit Assumptions First
Generate code to fit the one-sample *t*-test and evaluate its assumptions **before** interpreting inferential statistics:
1. **Independence of observations:** Confirm via study design that observations represent independent sampling units (not repeated measures or clustered observations).
2. **Normality & outliers:** Inspect the distribution of `x` (or the difference scores $x - \mu$) using a formal normality check alongside visual inspection (Q-Q plot and histogram/density plot) to detect severe skewness, heavy tails, or influential outliers.

### Conditional Decision Rule
- **If assumptions are violated** (e.g., significant departure from normality in small-to-moderate samples, or extreme outliers distorting the sample mean):
  1. Alert the researcher and specify which assumption failed.
  2. Recommend appropriate remedies tailored to the data issue:
     - **Symmetric non-normal distribution / heavy tails:** Run a one-sample Wilcoxon signed-rank test on the median/pseudomedian with a rank-biserial effect size.
     - **Skewed distribution or small sample:** Use non-parametric bootstrapping (e.g., 5,000 resamples) to estimate a bias-corrected 95% confidence interval around the mean.
     - **Influential outliers:** Inspect data entry validity and run a sensitivity analysis comparing results with and without the extreme cases.
  3. Hold off on presenting parametric *p*-values as definitive until the diagnostic issue is addressed.
- **If assumptions hold:** Proceed to generate the full statistical summary and automated APA report.

## 3. Visualize Both Distributions & Means
Generate a publication-quality distribution plot of variable `x` that visually illustrates the difference between the sample and the population benchmark:
- Display the empirical distribution of `x` (histogram/density curve and individual observations or boxplot/rug).
- Plot distinct vertical reference lines for both the **sample mean ($\bar{x}$)** and the **population mean / benchmark ($\mu$)**.
- Annotate both lines directly on the plot (or in the subtitle/legend) with their numeric values and highlight the gap between them so the direction and magnitude of the difference are immediately legible.

## 4. APA 7th Edition Reporting
Provide the automated `report()` output alongside a clean APA 7th Edition reporting template:
- Include sample size ($n$), sample $M$ and $SD$, benchmark $\mu$, mean difference with 95% CI, $t(\text{df})$, exact $p$-value, and standardized effect size (Cohen's $d$ with 95% CI).
- **Never fabricate or estimate console output.** If the code has not yet been executed on the researcher's data, use clear placeholders (`[M]`, `[SD]`, `[t]`, `[df]`, `[p]`, `[d]`) until console values are returned.
