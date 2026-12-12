---
name: one-way-anova
description: Conduct, diagnose, visualize, and report a one-way between-subjects ANOVA comparing a continuous outcome across three or more independent groups, including Welch's ANOVA, post hoc tests, planned contrasts, and Kruskal-Wallis fallback. Use when a researcher asks to compare multiple group means.
---

# One-Way ANOVA

## 1. Confirm Study Inputs
- Outcome `y` (continuous), grouping factor `x` with 3+ levels, data frame `z`; group sizes (balanced?).
- Are comparisons **planned** (contrasts) or exploratory (post hoc)?
- Default to **R**; read `references/r-implementation.md`.

## 2. Audit Assumptions First
Independence; approximately normal residuals within groups; homogeneity of variance (Levene/visual); no extreme outliers.

### Conditional Decision Rule
- **Unequal variances (especially with unequal n):** use Welch's ANOVA with Games-Howell post hoc.
- **Non-normal residuals / ordinal outcome:** Kruskal-Wallis with Dunn post hoc (Holm); note it tests distributional dominance, not means.
- **Outliers:** inspect for errors; run sensitivity analysis or trimmed-means/robust ANOVA.
- **Assumptions hold:** classic or Welch ANOVA (Welch is a safe default).

## 3. Visualize
Raincloud/violin + boxplot + means with 95% CIs per group.

## 4. Effect Size and Follow-up
Partial eta-squared (equal to eta-squared in one-way) or omega-squared with CI. If the omnibus test is significant, run Tukey HSD (equal variances) or Games-Howell; use planned contrasts when hypotheses are directional. Report adjustment method.

## 5. APA 7th Edition Reporting
*F*(df1, df2) = value, *p*, effect size with CI, group *M*/*SD*, and post hoc results. **Never fabricate console output;** use placeholders.
