---
name: cohens-d
description: Calculate, interpret, and visualize Cohen's d standardized mean difference effect sizes from a t-test comparing a continuous outcome across two groups. Use when a researcher asks to compute Cohen's d, Hedges' g, or standardized effect sizes with 95% confidence intervals, convert a base R t.test() output into an effect size, or visualize group distribution overlap with an annotated mean difference.
---

# Cohen's d Effect Size & Distribution Overlap

Follow this four-stage workflow when helping a researcher quantify and visualize the standardized difference between two group means.

## 1. Confirm Study Inputs & Estimator Choice
Before writing code, identify or confirm:
- **Data frame and variables:** The continuous numeric variable (`x`), the two-level grouping factor (`y`), and their parent data frame (`z`). (If comparing paired variables or a single sample against a benchmark, adapt to paired or one-sample Cohen's *d*.)
- **Standardizer (Pooled vs. Unpooled SD):**
  - **Pooled SD (classic Cohen's *d*):** Standard when group variances are roughly equal (corresponds to Student's *t*-test).
  - **Unpooled SD (Welch-based *d*):** Recommended when group variances or sample sizes differ substantially (corresponds directly to Welch's *t*-test).
- **Small-sample bias correction:** Recommend **Hedges' *g*** alongside or in place of Cohen's *d* when group sample sizes are small ($n < 20$ per group).
- **Software environment:** Default to **R** unless the researcher specifies Python. Read `references/r-implementation.md` before generating R code.

## 2. Compute Effect Size & Audit Sensitivity
Generate code that pairs the base R `t.test()` model with `effectsize` to obtain the point estimate and **95% confidence interval**:
1. Fit the base R `t.test()` model and extract Cohen's *d* directly from the test object so the standardizer matches the test's variance assumption.
2. Check whether severe skewness or extreme outliers are present in `x`:
   - Because Cohen's *d* relies on sample means and standard deviations, heavy skew or outliers can artificially inflate or deflate $d$.
   - If distributions are markedly non-normal, flag this sensitivity and offer a non-parametric effect size alongside Cohen's *d* (e.g., **rank-biserial correlation** $r_{rb}$ or Cliff's $\delta$).

## 3. Visualize Distribution Overlap & Annotated Mean Difference
Generate a publication-quality **overlapping density plot** comparing `x` across the two levels of `y`:
- Plot semi-transparent density curves for each group so distributional shape, spread, and overlap are immediately visible.
- Draw distinct vertical reference lines at each group's sample mean ($M_1$ and $M_2$).
- Connect the two mean lines with a horizontal span/arrow and place a clear text annotation directly over the gap displaying **Cohen's *d* (with 95% CI)** and the raw mean difference.

## 4. APA 7th Edition Reporting
Provide a concise APA 7th Edition reporting template incorporating both descriptive statistics and the effect size:
- Report group means ($M$) and standard deviations ($SD$) alongside Cohen's $d$ (or Hedges' $g$) and its 95% confidence interval (`d = [d], 95% CI [[LL], [UL]]`), plus the associated $t(\text{df})$ and $p$-value if reporting the full test.
- **Never fabricate or estimate console output.** If the code has not yet been executed on the researcher's data, use clear placeholders (`[d]`, `[LL]`, `[UL]`, `[M1]`, `[M2]`) until console values are returned.
