---
name: anova
description: Router for analysis of variance - one-way, two-way (factorial), and repeated-measures ANOVA. Use when a researcher wants to compare means across three or more groups or conditions, test factorial designs and interactions, or analyse within-subject designs.
---

# ANOVA (Router)

| Design | Sub-skill |
| :--- | :--- |
| One between-subjects factor, 3+ levels | `one-way-anova` |
| Two between-subjects factors (main effects + interaction) | `two-way-anova` |
| Within-subjects factor(s), repeated measures | `repeated-measures-anova` |

Two groups only: `t-tests`. Continuous covariates (ANCOVA), mixed designs with missing data, or unbalanced repeated data: consider `multiple-linear-regression` or `multilevel-models`. Always report effect sizes (partial eta/omega squared) with CIs.
