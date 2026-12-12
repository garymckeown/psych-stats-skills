# R Implementation: Independent-Samples t-Test (`base` + `easystats` + `ggplot2`)

Use the following R idioms and package conventions when generating code for an independent-samples *t*-test.

## Packages
```r
library(easystats) # Loads performance, report, effectsize, parameters, and see
library(ggplot2)
```

## 1. Fit the Base R Independent-Samples t-Test
Ensure `y` is treated as a two-level factor and fit base R `t.test()`. Base R defaults to Welch's *t*-test (`var.equal = FALSE`), which is the recommended default in psychological research:

```r
# Ensure grouping variable y is a factor
z$y <- as.factor(z$y)

# Fit independent-samples Welch's t-test (set var.equal = TRUE only if Student's t-test is specifically requested)
t_model <- t.test(x ~ y, data = z, var.equal = FALSE)
```

## 2. Check Assumptions with `easystats::performance`
Evaluate both normality and homogeneity of variance directly on the `htest` object, and optionally inspect full visual diagnostics via the equivalent linear model:

```r
# Formal assumption checks
# Note: htest objects from the formula interface do not retain the data, so check the equivalent linear model
lm_equiv   <- lm(x ~ y, data = z)
norm_check <- performance::check_normality(lm_equiv)
var_check  <- performance::check_homogeneity(lm_equiv)

print(norm_check)
print(var_check)

# Optional: Full visual assumption diagnostic panel (Q-Q plot, homogeneity, influential observations)
performance::check_model(lm_equiv)
```

### Decision Gate: Report vs. Remediation
- **If normality passes** (even if `var_check` flags unequal variances, since Welch's *t*-test adjusts degrees of freedom for heteroscedasticity), generate the automated APA summary via `easystats::report()`:

```r
report::report(t_model, data = z)   # data = z lets report() compute the effect size
```

- **If normality is violated or extreme outliers distort group means**, provide the non-parametric Wilcoxon rank-sum (Mann-Whitney *U*) alternative and rank-biserial effect size:

```r
wilcox_model <- wilcox.test(x ~ y, data = z, conf.int = TRUE)
parameters::model_parameters(wilcox_model)   # report::report() can fail on wilcox.test objects with conf.int = TRUE
effectsize::rank_biserial(x ~ y, data = z)
```

## 3. Visualize Group Differences (Raincloud-Style Plot)
Combine a half-violin density distribution (`see::geom_violinhalf()`), a boxplot, jittered raw observations, and highlighted group means in `ggplot2`:

```r
ggplot(z, aes(x = y, y = x, fill = y, color = y)) +
  # Half-violin showing full distributional shape
  see::geom_violinhalf(
    position = position_nudge(x = 0.15),
    alpha = 0.45,
    trim = FALSE
  ) +
  # Jittered raw data points
  geom_jitter(
    width = 0.08,
    alpha = 0.6,
    size = 2
  ) +
  # Boxplot showing median and interquartile range
  geom_boxplot(
    width = 0.12,
    alpha = 0.7,
    color = "#222222",
    outlier.shape = NA
  ) +
  # Highlight group means as white-filled diamonds
  stat_summary(
    fun = mean,
    geom = "point",
    shape = 23,
    size = 3.5,
    fill = "white",
    color = "#111111",
    stroke = 1.1
  ) +
  labs(
    title = "Distribution of x Across Groups (y)",
    subtitle = "Half-violin density, boxplot (median/IQR), raw observations, and group means (diamonds)",
    x = "Group (y)",
    y = "Outcome (x)"
  ) +
  theme_minimal(base_size = 13) +
  theme(legend.position = "none")
```

*(Note: If a standard violin + boxplot is preferred without `see::geom_violinhalf()`, replace `see::geom_violinhalf(...)` with `geom_violin(alpha = 0.35, trim = FALSE)`.)*

## 4. APA 7th Edition Reporting Template
If the researcher has not yet supplied console values, present this template alongside the `report::report(t_model)` call:

> An independent-samples Welch's *t*-test was conducted to compare `[variable x]` between `[Group 1]` ($n = [n_1]$, $M = [M_1]$, $SD = [SD_1]$) and `[Group 2]` ($n = [n_2]$, $M = [M_2]$, $SD = [SD_2]$). There was `[a statistically significant / no statistically significant]` difference between the groups, mean difference = $[M_{\text{diff}}]$, 95% CI $[[LL], [UL]]$, $t([df]) = [t]$, $p = [p]$, $d = [d]$, 95% CI $[[d_{LL}], [d_{UL}]]$.
