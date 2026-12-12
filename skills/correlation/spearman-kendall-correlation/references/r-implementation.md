# R Implementation: Spearman / Kendall Correlation

```r
library(easystats)
library(ggplot2)
```

## 1. Fit
```r
rho_model <- cor.test(z$x, z$y, method = "spearman", exact = FALSE)
tau_model <- cor.test(z$x, z$y, method = "kendall",  exact = FALSE)
# Confidence intervals
correlation::correlation(z[, c("x", "y")], method = "spearman", ci = 0.95)
correlation::correlation(z[, c("x", "y")], method = "kendall",  ci = 0.95)
```

## 2. Check monotonicity and ties
```r
sum(duplicated(z$x)); sum(duplicated(z$y))   # count ties
ggplot(z, aes(x, y)) + geom_point(alpha = 0.6) + geom_smooth(method = "loess", se = FALSE)
```

## 3. Report
```r
report::report(rho_model)
```

## 4. APA template
> A Spearman rank-order correlation showed a `[positive/negative/non-significant]` monotonic association between `[x]` and `[y]`, *r*~s~(`[n-2]`) = `[rho]`, *p* = `[p]`.
