# R Implementation: Paired-Samples t-Test (`base` + `easystats` + `ggplot2`)

Use the following R idioms and package conventions when generating code for a paired-samples *t*-test.

## Packages
```r
library(easystats) # Loads performance, report, effectsize, parameters, and see
library(ggplot2)
```

## 1. Fit the Base R Paired-Samples t-Test
Use base R `t.test()` with `paired = TRUE` on numeric variables `x` and `y` from data frame `z`:

```r
# Fit paired-samples t-test (two-tailed by default; add alternative = "greater" or "less" if directional)
t_model <- t.test(z$x, z$y, paired = TRUE)
```

## 2. Check Assumptions with `easystats::performance`
`performance::check_normality()` evaluates the distribution of the paired difference scores ($x - y$) directly from the `htest` object. For full visual diagnostic panels (`performance::check_model()`), fit the mathematically equivalent intercept-only linear model on the difference scores:

```r
# Formal normality check on the paired difference scores
lm_equiv   <- lm(I(x - y) ~ 1, data = z)
norm_check <- performance::check_normality(lm_equiv)   # residuals = difference scores minus their mean
print(norm_check)

# Optional: Full visual assumption diagnostics (Q-Q plot of difference scores & influential pairs)
performance::check_model(lm_equiv)
```

### Decision Gate: Report vs. Remediation
- **If `norm_check` passes** (and visual diagnostics show no extreme difference-score outliers), generate the automated APA summary via `easystats::report()`:

```r
report::report(t_model)
```

- **If assumptions are violated**, provide the non-parametric paired Wilcoxon signed-rank alternative and paired rank-biserial effect size:

```r
wilcox_model <- wilcox.test(z$x, z$y, paired = TRUE, conf.int = TRUE)
parameters::model_parameters(wilcox_model)   # report::report() can fail on wilcox.test objects with conf.int = TRUE
effectsize::rank_biserial(z$x, z$y, paired = TRUE)
```

## 3. Visualize Paired Distributions & Within-Pair Change
Reshape complete pairs to long format in base R and plot a paired raincloud + slope-line figure showing marginal distributions, boxplots, individual trajectories, and condition means:

```r
# Retain complete pairs and reshape to long format for plotting
z_complete <- na.omit(z[, c("x", "y")])
n_pairs    <- nrow(z_complete)

z_long <- data.frame(
  id        = rep(seq_len(n_pairs), times = 2),
  condition = factor(rep(c("x", "y"), each = n_pairs), levels = c("x", "y")),
  value     = c(z_complete$x, z_complete$y)
)

ggplot(z_long, aes(x = condition, y = value, fill = condition)) +
  # Half-violins offset outward for each condition
  see::geom_violinhalf(
    data = subset(z_long, condition == "x"),
    position = position_nudge(x = -0.15),
    flip = TRUE,
    alpha = 0.45,
    trim = FALSE
  ) +
  see::geom_violinhalf(
    data = subset(z_long, condition == "y"),
    position = position_nudge(x = 0.15),
    alpha = 0.45,
    trim = FALSE
  ) +
  # Individual paired trajectories connecting x and y per participant
  geom_line(
    aes(group = id),
    color = "#666666",
    alpha = 0.35,
    linewidth = 0.5
  ) +
  # Individual data points
  geom_point(
    aes(color = condition),
    size = 2,
    alpha = 0.75
  ) +
  # Boxplots showing median and IQR
  geom_boxplot(
    width = 0.12,
    alpha = 0.65,
    color = "#222222",
    outlier.shape = NA
  ) +
  # Line connecting condition means
  stat_summary(
    fun = mean,
    geom = "line",
    aes(group = 1),
    color = "#111111",
    linewidth = 1
  ) +
  # Highlight condition means as white-filled diamonds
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
    title = "Paired Comparison of x and y",
    subtitle = "Half-violin densities, boxplots (median/IQR), individual paired trajectories, and group means (diamonds)",
    x = "Condition",
    y = "Score"
  ) +
  theme_minimal(base_size = 13) +
  theme(legend.position = "none")
```

## 4. APA 7th Edition Reporting Template
If the researcher has not yet supplied console values, present this template alongside the `report::report(t_model)` call:

> A paired-samples *t*-test was conducted to compare `[variable x]` ($M = [M_x]$, $SD = [SD_x]$) and `[variable y]` ($M = [M_y]$, $SD = [SD_y]$) across $n = [n]$ pairs. There was `[a statistically significant / no statistically significant]` difference between the two measurements, mean difference = $[M_{\text{diff}}]$, $SD_{\text{diff}} = [SD_{\text{diff}}]$, 95% CI $[[LL], [UL]]$, $t([df]) = [t]$, $p = [p]$, $d = [d]$, 95% CI $[[d_{LL}], [d_{UL}]]$.
