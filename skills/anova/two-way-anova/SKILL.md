---
name: two-way-anova
description: Conduct, diagnose, visualize, and report a two-way (factorial) between-subjects ANOVA with two categorical factors, covering main effects, interaction, Type II/III sums of squares, simple effects, and interaction plots. Use when a researcher has a 2x2 or larger factorial design and asks about interactions.
---

# Two-Way (Factorial) ANOVA

## 1. Confirm Study Inputs
- Outcome `y`, factors `a` and `b` (levels each), data frame `z`; **balanced or unbalanced** cell sizes.
- Hypotheses about the interaction (a priori simple effects?).
- Default to **R**; read `references/r-implementation.md`.

## 2. Fit and Audit Assumptions
Independence; normal residuals; homogeneity of variance across all cells; no extreme outliers.

### Conditional Decision Rule
- **Unbalanced design:** use **Type III** SS with sum-to-zero contrasts (`contr.sum`) when the interaction is of interest; state the SS type used. Type II is acceptable when no interaction.
- **Heterogeneous variances:** use robust (HC3) ANOVA via `car::Anova(..., white.adjust = TRUE)`.
- **Non-normal residuals:** consider aligned-rank-transform ANOVA (`ARTool`) or bootstrapping.
- **Significant interaction:** do **not** interpret main effects in isolation; probe simple effects with adjusted comparisons.

## 3. Visualize
Interaction plot (means with 95% CI per cell, lines per factor level) overlaid on raw data.

## 4. Effect Size and Follow-up
Partial eta-/omega-squared with CI for each term; simple effects with `emmeans` and a stated multiplicity correction.

## 5. APA 7th Edition Reporting
Report each effect: *F*(df1, df2), *p*, effect size; cell *M*/*SD*; follow-up tests. **Never fabricate console output;** use placeholders.
