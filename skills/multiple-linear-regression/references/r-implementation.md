# R Implementation: Multiple Linear Regression

```r
library(easystats)
library(ggplot2)
```

## 1. Fit
```r
# centre continuous predictors if an interaction is included
z$x1_c <- as.numeric(scale(z$x1, scale = FALSE))
z$x2_c <- as.numeric(scale(z$x2, scale = FALSE))

m1 <- lm(y ~ covariate, data = z)                 # block 1
m2 <- lm(y ~ covariate + x1_c + x2_c, data = z)   # block 2
m3 <- lm(y ~ covariate + x1_c * x2_c, data = z)   # optional interaction
parameters::model_parameters(m2, standardize = "refit")
```

## 2. Hierarchical comparison
```r
anova(m1, m2)                      # F-change
performance::compare_performance(m1, m2, m3)
performance::test_performance(m1, m2, m3)
```

## 3. Assumptions
```r
performance::check_model(m2)
performance::check_collinearity(m2)       # VIF
performance::check_heteroscedasticity(m2)
performance::check_outliers(m2)
```
Remedies: `parameters::model_parameters(m2, vcov = "HC3")`; `parameters::model_parameters(m2, bootstrap = TRUE)`.

## 4. Plots
```r
plot(parameters::model_parameters(m2))                  # forest plot
plot(modelbased::estimate_relation(m2))                 # predicted effects
# Simple slopes for interaction
modelbased::estimate_slopes(m3, trend = "x1_c", by = "x2_c")
```

## 5. Report
```r
report::report(m2)
```
> Block 2 explained `[R2]`% of variance in `[y]`, Delta *R*^2 = `[dR2]`, *F*(`[df1]`, `[df2]`) = `[F]`, *p* = `[p]`. `[x1]` was a `[significant/non-significant]` predictor, *b* = `[b]`, 95% CI [`[LL]`, `[UL]`], *beta* = `[beta]`, *p* = `[p]`.
