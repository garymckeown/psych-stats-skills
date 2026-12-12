# R Implementation: One-Way ANOVA

```r
library(easystats)
library(ggplot2)
```

## 1. Fit
```r
z$x <- factor(z$x)
aov_model <- aov(y ~ x, data = z)
summary(aov_model)
welch_model <- oneway.test(y ~ x, data = z, var.equal = FALSE)
```

## 2. Assumptions
```r
performance::check_normality(aov_model)
performance::check_homogeneity(aov_model)   # Levene-type test
performance::check_outliers(aov_model)
performance::check_model(aov_model)
```
### Decision gate
- Fine: `report::report(aov_model)`.
- Unequal variances: `welch_model`; post hoc `rstatix::games_howell_test(z, y ~ x)`.
- Non-normal: 
```r
kruskal.test(y ~ x, data = z)
rstatix::dunn_test(z, y ~ x, p.adjust.method = "holm")
effectsize::rank_epsilon_squared(y ~ x, data = z)
```

## 3. Effect size and post hoc
```r
effectsize::omega_squared(aov_model, partial = TRUE)
effectsize::eta_squared(aov_model, partial = TRUE)
TukeyHSD(aov_model)
# estimated marginal means and contrasts
em <- emmeans::emmeans(aov_model, ~ x)
emmeans::contrast(em, method = "pairwise", adjust = "holm")
```

## 4. Plot
```r
ggplot(z, aes(x, y, fill = x)) +
  see::geom_violinhalf(position = position_nudge(x = 0.15), alpha = 0.45, trim = FALSE) +
  geom_jitter(width = 0.08, alpha = 0.5) +
  geom_boxplot(width = 0.12, outlier.shape = NA, alpha = 0.7) +
  stat_summary(fun = mean, geom = "point", shape = 23, size = 3.5, fill = "white") +
  theme_minimal(base_size = 13) + theme(legend.position = "none")
```

## 5. APA template
> A one-way ANOVA showed `[a/no]` significant effect of `[x]` on `[y]`, *F*(`[df1]`, `[df2]`) = `[F]`, *p* = `[p]`, partial *omega*^2^ = `[w2]`, 95% CI [`[LL]`, `[UL]`]. Post hoc `[Tukey/Games-Howell]` comparisons showed `[results]`.
