---
name: apa-reporting
description: Translate verified statistical output into APA 7th Edition prose, tables, and figure captions. Use when a researcher pastes R console output and asks for results text, a results table, or checks on reporting conventions (italics, decimals, p-values, effect sizes, confidence intervals).
---

# APA 7th Edition Reporting

## Rules
1. **Only report values actually present in supplied output.** Never estimate, round-trip, or infer missing statistics; ask for them or leave placeholders (`[t]`, `[df]`, `[p]`).
2. Test statistic, df, exact *p* (to three decimals; write *p* < .001 below that), effect size with 95% CI, and descriptives (*M*, *SD*, *n*).
3. Italicise statistical symbols (*t*, *F*, *r*, *p*, *M*, *SD*, *N*, *n*); no leading zero for values that cannot exceed 1 (*p*, *r*, *R*^2, eta-squared) - e.g., *p* = .034.
4. Report 2 decimals for most statistics, 3 for *p*; state the correction method for multiple comparisons, assumption checks and any robust alternatives used, and the software/package versions.
5. Describe results neutrally; avoid "trend toward significance" and causal language for non-experimental designs.
6. Tables: coefficient tables with *b*, SE/CI, beta, *p*; no vertical lines; notes below. Figures: captioned, with error bars defined.

Use `report::report()` and `parameters`/`modelsummary` output as starting points, then edit to APA style. Flag anything in the output that looks inconsistent (e.g., df not matching *n*).
