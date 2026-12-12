# R Implementation: Simple Linear Regression

```r
library(easystats)
library(ggplot2)
```

## 1. Fit
```r
lm_model <- lm(y ~ x, data = z)
summary(lm_model)
parameters::model_parameters(lm_model, standardize = "refit")  # b and standardized beta with CIs
performance::model_performance(lm_model)
```

## 2. Assumptions
```r
performance::check_model(lm_model)        # linearity, homoscedasticity, normality of residuals, influence
performance::check_heteroscedasticity(lm_model)
performance::check_normality(lm_model)
performance::check_outliers(lm_model)
```
### Decision gate
- Assumptions acceptable: `report::report(lm_model)`.
- Heteroscedasticity: `parameters::model_parameters(lm_model, vcov = "HC3")`.
- Non-normal residuals / influence: `parameters::model_parameters(lm_model, bootstrap = TRUE)` or `robustbase::lmrob(y ~ x, data = z)`.

## 3. Plot
```r
ggplot(z, aes(x, y)) +
  geom_point(alpha = 0.6) +
  geom_smooth(method = "lm", se = TRUE) +
  theme_minimal(base_size = 13)
```

## 4. APA template
> `[x]` `[did / did not]` significantly predict `[y]`, *b* = `[b]`, 95% CI [`[LL]`, `[UL]`], *beta* = `[beta]`, *t*(`[df]`) = `[t]`, *p* = `[p]`. The model explained `[R2]`% of the variance, *F*(`[df1]`, `[df2]`) = `[F]`, *p* = `[p]`.
