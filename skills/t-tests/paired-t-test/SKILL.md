---
name: paired-t-test
description: Conduct, diagnose, visualize, and report a paired-samples (dependent-samples) t-test comparing two related numeric measurements within the same subjects or matched pairs. Use when a researcher asks to run a paired t-test, dependent t-test, pre-post comparison, within-subjects two-condition test, check normality of difference scores, or visualize paired changes with raincloud or slope-connected plots.
---

# Paired-Samples (Dependent-Samples) t-Test

Follow this four-stage workflow when helping a researcher test whether the mean difference between two related measurements (`x` and `y`) differs from zero.

## 1. Confirm Study Inputs & Language
Before writing code, identify or confirm:
- **Data frame and paired variables:** The two paired numeric variables (`x` and `y`) in data frame `z` (wide format, one row per participant/pair), or note if the data is in long format.
- **Hypothesis direction:** Two-tailed (default) or directional (`greater` / `less`).
- **Software environment:** Default to **R** unless the researcher specifies Python. Read `references/r-implementation.md` before generating R code.

## 2. Fit the Model & Audit Assumptions First
Generate code to fit the paired-samples *t*-test and evaluate its assumptions **before** interpreting inferential statistics:
1. **Independence of pairs:** Confirm via study design that the paired units (e.g., participants or matched dyads) are independent of one another.
2. **Normality & outliers of difference scores ($d = x - y$):** Clarify that paired *t*-tests do **not** require `x` and `y` to be separately normal or to have equal variances; rather, the **within-pair difference scores ($x - y$)** must be approximately normally distributed without extreme change-score outliers.

### Conditional Decision Rule
- **If normality of difference scores is violated or extreme outliers are present:**
  1. Alert the researcher and specify that the distribution of difference scores ($x - y$) failed the diagnostic check.
  2. Recommend appropriate remedies tailored to the data issue:
     - **Skewed difference scores or ordinal scales:** Run a paired Wilcoxon signed-rank test on the median difference with a paired rank-biserial effect size.
     - **Heavy-tailed difference scores or influential outliers:** Use Yuen's trimmed paired *t*-test or non-parametric bootstrapping (e.g., 5,000 resamples) around the mean difference.
     - **Data anomalies:** Inspect rows with extreme difference scores for data-entry errors and run a sensitivity analysis with and without those pairs.
  3. Hold off on presenting parametric *p*-values as definitive until the diagnostic issue is addressed.
- **If assumptions hold:** Proceed to generate the full statistical summary and automated APA report.

## 3. Visualize Paired Differences & Trajectories
Generate a publication-quality plot illustrating both the marginal distributions of `x` and `y` and the within-pair direction of change:
- Combine a **paired raincloud / distribution layer** (half-violin density and boxplot for `x` and `y`) with **individual slope lines** connecting each participant's `x` and `y` observations.
- Overlay condition means (and a line connecting the two means) so both overall shift and individual consistency are immediately legible.

## 4. APA 7th Edition Reporting
Provide the automated `report()` output alongside a clean APA 7th Edition reporting template:
- Include the number of complete pairs ($n$), condition means ($M$) and standard deviations ($SD$) for both `x` and `y`, mean difference ($M_{\text{diff}}$ and $SD_{\text{diff}}$) with 95% CI, $t(\text{df})$, exact $p$-value, and standardized effect size (Cohen's $d$ with 95% CI).
- **Never fabricate or estimate console output.** If the code has not yet been executed on the researcher's data, use clear placeholders (`[Mx]`, `[SDx]`, `[My]`, `[SDy]`, `[t]`, `[df]`, `[p]`, `[d]`) until console values are returned.
