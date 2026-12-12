# R Implementation: Logistic Regression

```r
library(easystats)
library(ggplot2)
```

## 1. Fit
```r
z$y <- factor(z$y)                     # first level = reference (non-event)
glm_model <- glm(y ~ x1 + x2, data = z, family = binomial)
parameters::model_parameters(glm_model, exponentiate = TRUE)   # odds ratios with CIs
performance::model_performance(glm_model)                      # includes Nagelkerke R2
```

## 2. Assumptions
```r
performance::check_model(glm_model)        # binned residuals, collinearity, influence
performance::check_collinearity(glm_model)
performance::check_outliers(glm_model)
performance::binned_residuals(glm_model)
# Logit linearity: Box-Tidwell-style check via splines or compare to a GAM
```
Separation: `logistf::logistf(y ~ x1 + x2, data = z)`.

## 3. Classification performance
```r
roc <- performance::performance_roc(glm_model)
roc            # AUC
plot(roc)
performance::performance_accuracy(glm_model)
```

## 4. Plot
```r
plot(modelbased::estimate_relation(glm_model))   # predicted probabilities (a warning about include_response is harmless)
```

## 5. Report
```r
report::report(glm_model)
```
> A logistic regression model was `[statistically significant]`, chi-square(`[df]`) = `[chi2]`, *p* = `[p]`, Nagelkerke *R*^2 = `[R2]`. `[x1]` was associated with `[higher/lower]` odds of `[outcome]`, OR = `[OR]`, 95% CI [`[LL]`, `[UL]`], *p* = `[p]`.
