# R Implementation: Multilevel Models

```r
library(easystats)
library(lme4)
library(lmerTest)   # p-values via Satterthwaite
library(ggplot2)
```

## 1. Fit
```r
m0 <- lmer(y ~ 1 + (1 | id), data = z, REML = FALSE)             # null model
performance::icc(m0)
m1 <- lmer(y ~ time + (1 | id), data = z, REML = FALSE)          # random intercept
m2 <- lmer(y ~ time + (1 + time | id), data = z, REML = FALSE)   # random slope
anova(m0, m1, m2)                                                # LRT + AIC/BIC
final <- update(m2, REML = TRUE)
parameters::model_parameters(final, ci_method = "satterthwaite")
```
Binary outcome: `glmer(y ~ x + (1 | id), data = z, family = binomial)`.

## 2. Assumptions and diagnostics
```r
performance::check_model(final)
performance::check_singularity(final)
performance::check_convergence(final)
performance::check_normality(final, effects = "random")
```
Robust inference: `parameters::model_parameters(final, vcov = "CR1", vcov_args = list(cluster = z$id))` or `bootstrap = TRUE`.

## 3. Effect sizes
```r
performance::r2(final)    # marginal and conditional R2
```

## 4. Plot
```r
plot(modelbased::estimate_relation(final))
ggplot(z, aes(time, y, group = id)) + geom_line(alpha = 0.3) +
  geom_smooth(aes(group = 1), method = "lm") + theme_minimal(base_size = 13)
```

## 5. Report
```r
report::report(final)
```
> A linear mixed-effects model with random `[intercepts / intercepts and slopes]` for `[id]` (`[N]` clusters, `[n]` observations) showed `[x]` `[did / did not]` predict `[y]`, *b* = `[b]`, 95% CI [`[LL]`, `[UL]`], *t*(`[df]`) = `[t]`, *p* = `[p]`. ICC = `[ICC]`; marginal/conditional *R*^2^ = `[R2m]`/`[R2c]`.
