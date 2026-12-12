# R Implementation: Chi-Square Test of Independence

```r
library(easystats)
library(ggplot2)
```

## 1. Fit
```r
tab <- table(z$x, z$y)
chisq_model <- chisq.test(tab)    # Yates correction applied automatically for 2x2
```

## 2. Assumptions
```r
chisq_model$expected               # all >= 1, >= 80% of cells >= 5
```
### Decision gate
- Expected counts fine: `report::report(chisq_model)`.
- Violated:
```r
fisher.test(tab)                                 # 2x2 or small tables
fisher.test(tab, simulate.p.value = TRUE, B = 1e5)  # larger tables
```

## 3. Effect size and residuals
```r
effectsize::cramers_v(tab)        # use effectsize::phi(tab) for 2x2
effectsize::oddsratio(tab)        # 2x2 only
round(chisq_model$stdres, 2)      # standardized residuals
```

## 4. Plot
```r
ggplot(z, aes(x = x, fill = y)) +
  geom_bar(position = "fill") +
  labs(y = "Proportion") +
  theme_minimal(base_size = 13)
```

## 5. APA template
> A chi-square test of independence showed `[a/no]` statistically significant association between `[x]` and `[y]`, *chi*^2^(`[df]`, *N* = `[N]`) = `[chi2]`, *p* = `[p]`, Cramer's *V* = `[V]`, 95% CI [`[LL]`, `[UL]`].
