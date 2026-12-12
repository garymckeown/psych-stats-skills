# R Implementation: Chi-Square Goodness-of-Fit

```r
library(easystats)
library(ggplot2)
```

## 1. Fit
```r
obs <- table(z$x)
p_expected <- rep(1 / length(obs), length(obs))   # replace with specified proportions summing to 1
gof_model <- chisq.test(obs, p = p_expected)
```

## 2. Assumptions
```r
gof_model$expected
round(gof_model$stdres, 2)
```
Small expected counts: `chisq.test(obs, p = p_expected, simulate.p.value = TRUE, B = 1e5)`.

## 3. Effect size and report
```r
effectsize::fei(obs, p = p_expected)      # or effectsize::cohens_w(obs, p = p_expected)
report::report(gof_model)
```

## 4. Plot
```r
df <- data.frame(category = names(obs), observed = as.numeric(obs),
                 expected = sum(obs) * p_expected)
ggplot(df, aes(category, observed)) +
  geom_col(alpha = 0.7) +
  geom_point(aes(y = expected), shape = 23, size = 4, fill = "white") +
  labs(y = "Count") + theme_minimal(base_size = 13)
```

## 5. APA template
> A chi-square goodness-of-fit test indicated that `[x]` frequencies `[did / did not]` differ from the expected proportions, *chi*^2^(`[df]`, *N* = `[N]`) = `[chi2]`, *p* = `[p]`, *w* = `[w]`.
