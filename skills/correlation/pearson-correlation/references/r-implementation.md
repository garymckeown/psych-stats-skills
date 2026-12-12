# R Implementation: Pearson Correlation (`base` + `easystats` + `ggplot2`)

## Packages
```r
library(easystats)
library(ggplot2)
```

## 1. Fit
```r
r_model <- cor.test(z$x, z$y, method = "pearson")  # add alternative = "greater"/"less" if directional
r_model
```
For several variables use `correlation::correlation(z, p_adjust = "holm")`.

## 2. Assumption checks
```r
# Linearity / outliers visually (see plot below); normality of each variable
shapiro.test(z$x); shapiro.test(z$y)   # supplement with Q-Q plots, not replace them
ggplot(z, aes(sample = x)) + stat_qq() + stat_qq_line()
ggplot(z, aes(sample = y)) + stat_qq() + stat_qq_line()
# Influential points: check_outliers on the equivalent lm
performance::check_outliers(lm(y ~ x, data = z))
```
Shapiro-Wilk is over-sensitive in large samples and under-powered in small ones; weigh it against the plots.

### Decision gate
- Assumptions acceptable: `report::report(r_model)`.
- Violated: rank-based alternative:
```r
cor.test(z$x, z$y, method = "spearman", exact = FALSE)
```
and consider a percentage-bend/robust correlation: `correlation::correlation(z[, c("x", "y")], method = "percentage")`.

## 3. Plot
```r
ggplot(z, aes(x = x, y = y)) +
  geom_point(alpha = 0.6, size = 2) +
  geom_smooth(method = "lm", se = TRUE) +
  labs(x = "x", y = "y") +
  theme_minimal(base_size = 13)
```

## 4. APA template
> There was a `[positive/negative/no statistically significant]` correlation between `[x]` and `[y]`, *r*(`[df]`) = `[r]`, 95% CI [`[LL]`, `[UL]`], *p* = `[p]`.
