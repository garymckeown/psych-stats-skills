# R Implementation: Two-Way ANOVA

```r
library(easystats)
library(ggplot2)
```

## 1. Fit (Type III with sum-to-zero contrasts)
```r
z$a <- factor(z$a); z$b <- factor(z$b)
options(contrasts = c("contr.sum", "contr.poly"))
lm_model <- lm(y ~ a * b, data = z)
car::Anova(lm_model, type = 3)
table(z$a, z$b)          # cell sizes
```

## 2. Assumptions
```r
performance::check_normality(lm_model)
performance::check_homogeneity(lm_model)
performance::check_outliers(lm_model)
performance::check_model(lm_model)
```
Robust alternative: `car::Anova(lm_model, type = 3, white.adjust = TRUE)`.

## 3. Effect sizes and simple effects
```r
effectsize::omega_squared(car::Anova(lm_model, type = 3), partial = TRUE)
em <- emmeans::emmeans(lm_model, ~ a * b)
emmeans::contrast(em, "pairwise", by = "b", adjust = "holm")  # simple effects of a within b
```

## 4. Interaction plot
```r
ggplot(z, aes(a, y, colour = b, group = b)) +
  geom_jitter(position = position_jitterdodge(jitter.width = 0.1, dodge.width = 0.4), alpha = 0.3) +
  stat_summary(fun.data = mean_cl_normal, geom = "pointrange", position = position_dodge(0.4)) +
  stat_summary(fun = mean, geom = "line", position = position_dodge(0.4)) +
  theme_minimal(base_size = 13)
```

## 5. Report
```r
report::report(lm_model)
```
> A `[a x b]` ANOVA revealed `[a/no]` significant interaction, *F*(`[df1]`, `[df2]`) = `[F]`, *p* = `[p]`, partial *omega*^2^ = `[w2]`. Main effect of `[a]`: *F* = `[F]`, *p* = `[p]`; main effect of `[b]`: *F* = `[F]`, *p* = `[p]`. Simple effects: `[results]`.
