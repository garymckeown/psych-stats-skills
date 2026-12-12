# R Implementation: Generalized Additive Models

```r
library(easystats)
library(mgcv)
library(ggplot2)
```

## 1. Fit
```r
gam_model <- mgcv::gam(y ~ s(x, k = 10) + covariate, data = z, method = "REML")
summary(gam_model)
lin_model <- mgcv::gam(y ~ x + covariate, data = z, method = "REML")
AIC(lin_model, gam_model)
# Binary: family = binomial; counts: family = poisson / nb()
# Grouped: y ~ s(x) + s(id, bs = "re")
```

## 2. Diagnostics
```r
mgcv::gam.check(gam_model)       # k-index, residual plots
mgcv::concurvity(gam_model)
performance::check_model(gam_model)
```
If k-index is low and significant, refit with a larger `k`.

## 3. Report and parameters
```r
parameters::model_parameters(gam_model)
report::report(gam_model)
```

## 4. Plot
```r
plot(gam_model, pages = 1, shade = TRUE, residuals = TRUE)
# ggplot version: gratia::draw(gam_model)
```

## 5. APA template
> A GAM (REML) showed a `[non-linear / approximately linear]` effect of `[x]` on `[y]`, edf = `[edf]`, *F* = `[F]`, *p* = `[p]`. The model explained `[dev]`% of the deviance (adjusted *R*^2^ = `[R2]`).
