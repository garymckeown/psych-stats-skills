---
name: multilevel-models
description: Conduct, diagnose, visualize, and report multilevel (mixed-effects, hierarchical linear) models for nested or repeated-measures data, including ICC, random intercepts and slopes, model comparison, and generalized mixed models. Use when participants are clustered (classrooms, sites, repeated measurements) or when RM-ANOVA is unsuitable due to missing data.
---

# Multilevel (Mixed-Effects) Models

## 1. Confirm Study Inputs
- Data in **long format**; outcome `y`; level-1 predictors; level-2 grouping variable `id` (and any higher levels); time coding if longitudinal.
- Number of clusters (aim for 20+ for random effects, ideally 30+) and cluster sizes.
- Outcome type: continuous (`lmer`), binary/count (`glmer`).
- Default to **R**; read `references/r-implementation.md`.

## 2. Fit Sequentially and Audit
Build up: null (intercept-only) -> ICC -> random intercept with predictors -> random slopes -> cross-level interactions. Choose the random-effects structure by design ("keep it maximal" where supported), simplifying only on convergence/singular fit.

### Conditional Decision Rule
- **Singular fit / non-convergence:** simplify random effects (drop correlations, then slopes); report this.
- **Residual non-normality / heteroscedasticity:** transform outcome, use robust SEs (`clubSandwich`), or bootstrap.
- **ICC near zero:** a single-level model may suffice, but design effects still justify the multilevel model.
- Compare models with likelihood-ratio tests (fit by ML) and AIC/BIC; refit final model by REML.

## 3. Visualize
Caterpillar plot of random effects, fitted lines per cluster, and fixed-effect predictions with CIs.

## 4. APA 7th Edition Reporting
Report fixed effects (*b*, SE, 95% CI, *t*, df/method, *p*), random-effect variances, ICC, marginal and conditional *R*^2, N clusters and N observations, and the df method (Satterthwaite/Kenward-Roger). **Never fabricate console output;** use placeholders.
