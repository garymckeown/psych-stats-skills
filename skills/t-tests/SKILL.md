---
name: t-tests
description: Router for t-test analyses comparing means - one-sample, independent-samples (Welch/Student), and paired-samples t-tests, plus Cohen's d effect sizes. Use when a researcher wants to compare a numeric outcome against a value, between two groups, or across two related measurements and needs to pick the right t-test.
---

# t-Tests (Router)

Select the sub-skill matching the design, then follow its SKILL.md and `references/r-implementation.md`.

| Design | Sub-skill |
| :--- | :--- |
| One numeric variable vs. a known/hypothesised value | `one-sample-t-test` |
| Numeric outcome, two independent groups | `independent-t-test` |
| Two related measurements (pre/post, matched pairs) | `paired-t-test` |
| Effect size for a two-group comparison | `cohens-d` |

If there are more than two groups or conditions, use the `anova` skill. If the predictor is continuous, use `correlation` or `regression`.
