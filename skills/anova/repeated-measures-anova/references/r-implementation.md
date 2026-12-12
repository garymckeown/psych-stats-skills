# R Implementation: Repeated-Measures ANOVA

```r
library(easystats)
library(ggplot2)
library(afex)
```

## 1. Fit
```r
z$id <- factor(z$id); z$time <- factor(z$time)
rm_model <- afex::aov_ez(id = "id", dv = "y", data = z, within = "time",
                         anova_table = list(correction = "GG", es = "ges"))
# Mixed design: add between = "group"
rm_model
```

## 2. Assumptions
```r
summary(rm_model)                         # Mauchly's test and GG/HF epsilons
performance::check_sphericity(rm_model)
performance::check_normality(rm_model)
# Outlier / residual checks: afex_aov is not supported by check_outliers(); inspect residuals directly
boxplot(y ~ time, data = z)   # inspect raw data per condition for extreme values
```
### Decision gate
- Sphericity ok or corrected: report `rm_model` (correction = "GG" or "HF"; use "none" only if sphericity holds).
- Non-normal: `friedman.test(y ~ time | id, data = z)`; post hoc `rstatix::pairwise_wilcox_test(y ~ time, data = z, paired = TRUE, p.adjust.method = "holm")`.

## 3. Effect size and post hoc
```r
effectsize::eta_squared(rm_model, partial = TRUE)
em <- emmeans::emmeans(rm_model, ~ time)
emmeans::contrast(em, "pairwise", adjust = "holm")
emmeans::contrast(em, "poly")             # trend contrasts for ordered time points
```

## 4. Plot
```r
ggplot(z, aes(time, y, group = id)) +
  geom_line(alpha = 0.25) +
  stat_summary(aes(group = 1), fun = mean, geom = "line", linewidth = 1.2) +
  stat_summary(aes(group = 1), fun.data = mean_cl_normal, geom = "pointrange") +
  theme_minimal(base_size = 13)
```

## 5. Report
```r
parameters::model_parameters(rm_model)   # report::report() does not support afex_aov objects
afex::nice(rm_model)                     # APA-style ANOVA table
```
> A repeated-measures ANOVA with `[Greenhouse-Geisser]` correction showed `[a/no]` significant effect of `[time]` on `[y]`, *F*(`[df1]`, `[df2]`) = `[F]`, *p* = `[p]`, generalised *eta*^2^ = `[ges]`. Holm-adjusted pairwise comparisons: `[results]`.
