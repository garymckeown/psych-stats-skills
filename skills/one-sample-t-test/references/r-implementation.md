# R Implementation: One-Sample t-Test (`base` + `easystats` + `ggplot2`)

Use the following R idioms and package conventions when generating code for a one-sample *t*-test.

## Packages
```r
library(easystats) # Loads performance, report, effectsize, parameters, and see
library(ggplot2)
```

## 1. Fit the Base R One-Sample t-Test
Use base R `t.test()` taking numeric variable `x` from data frame `z` against population mean `y`:

```r
# Fit one-sample t-test (two-tailed by default; add alternative = "greater" or "less" if directional)
t_model <- t.test(z$x, mu = y)
```

## 2. Check Assumptions with `easystats::performance`
`performance::check_normality()` evaluates the `htest` object directly. For full visual diagnostic panels (`performance::check_model()`), fit the mathematically equivalent intercept-only linear model centered on `y`:

```r
# Formal normality check on the t-test object
norm_check <- performance::check_normality(t_model)
print(norm_check)

# Optional: Full visual assumption diagnostics (normality of residuals & influential observations)
lm_equiv <- lm(I(x - y) ~ 1, data = z)
performance::check_model(lm_equiv)
```

### Decision Gate: Report vs. Remediation
- **If `norm_check` passes** (and visual diagnostics show no severe outliers or skew), generate the automated APA summary via `easystats::report()`:

```r
report::report(t_model)
```

- **If assumptions are violated**, provide the non-parametric Wilcoxon signed-rank alternative and rank-biserial effect size:

```r
wilcox_model <- wilcox.test(z$x, mu = y, conf.int = TRUE)
parameters::model_parameters(wilcox_model)   # report::report() can fail on wilcox.test objects with conf.int = TRUE
effectsize::rank_biserial(z$x, mu = y)
```

## 3. Visualize Sample Distribution vs. Population Mean (`y`)
Highlight both the empirical sample mean ($\bar{x}$) and the population benchmark (`y`) on the same axis to illustrate the difference:

```r
sample_mean <- mean(z$x, na.rm = TRUE)
mean_diff   <- sample_mean - y

ggplot(z, aes(x = x)) +
  geom_histogram(
    aes(y = after_stat(density)),
    bins = 20,
    fill = "#4C72B0",
    color = "white",
    alpha = 0.45
  ) +
  geom_density(color = "#2B4C7E", linewidth = 1) +
  geom_rug(alpha = 0.5, color = "#2B4C7E") +
  # Shaded band illustrating the difference between sample mean and population mean
  annotate(
    "rect",
    xmin = min(sample_mean, y),
    xmax = max(sample_mean, y),
    ymin = 0,
    ymax = Inf,
    fill = "#DD8452",
    alpha = 0.15
  ) +
  # Population mean reference line
  geom_vline(
    aes(xintercept = y, linetype = "Population Mean (y)"),
    color = "#C44E52",
    linewidth = 1.1
  ) +
  # Sample mean reference line
  geom_vline(
    aes(xintercept = sample_mean, linetype = "Sample Mean (x)"),
    color = "#1B365D",
    linewidth = 1.1
  ) +
  scale_linetype_manual(
    name = NULL,
    values = c("Population Mean (y)" = "dashed", "Sample Mean (x)" = "solid")
  ) +
  labs(
    title = "Sample Distribution Relative to Population Mean",
    subtitle = sprintf(
      "Sample M = %.2f | Population y = %.2f | Difference = %+.2f",
      sample_mean, y, mean_diff
    ),
    x = "x",
    y = "Density"
  ) +
  theme_minimal(base_size = 13) +
  theme(legend.position = "top")
```

## 4. APA 7th Edition Reporting Template
If the researcher has not yet supplied console values, present this template alongside the `report::report(t_model)` call:

> A one-sample *t*-test was conducted to compare `[variable x]` ($M = [M]$, $SD = [SD]$) against the population benchmark of $[y]$. The sample mean was `[statistically significantly higher / lower / not significantly different]` than the population value, mean difference = $[M_{\text{diff}}]$, 95% CI $[[LL], [UL]]$, $t([df]) = [t]$, $p = [p]$, $d = [d]$, 95% CI $[[d_{LL}], [d_{UL}]]$.
