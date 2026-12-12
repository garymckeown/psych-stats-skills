# R Implementation: Cohen's d (`base` + `easystats` + `ggplot2`)

Use the following R idioms and package conventions when generating code to calculate and visualize Cohen's *d*.

## Packages
```r
library(easystats) # Loads effectsize, performance, report, parameters, and see
library(ggplot2)
```

## 1. Fit Base R `t.test()` & Extract Cohen's d via `easystats`
`effectsize::cohens_d()` computes Cohen's *d* with 95% confidence intervals from the same formula and data as `t.test()`. Match `pooled_sd` to the variance assumption of the `t.test()` call:

```r
# Ensure grouping variable y is a two-level factor
z$y <- as.factor(z$y)

# Fit base R t-test
# Note: var.equal = FALSE (Welch's t) uses unpooled SDs for d;
# set var.equal = TRUE (Student's t) for classic pooled-SD Cohen's d.
t_model <- t.test(x ~ y, data = z, var.equal = TRUE)

# Extract Cohen's d and 95% CI directly from the base R t.test object
# (htest objects from the formula interface do not retain the data, so call cohens_d() on the formula)
d_res <- effectsize::cohens_d(x ~ y, data = z, pooled_sd = TRUE)   # pooled_sd = FALSE for Welch/unpooled
print(d_res)

# Optional: Interpret magnitude using standard benchmarks (e.g., Cohen, 1988)
effectsize::interpret_cohens_d(d_res$Cohens_d, rules = "cohen1988")
```

### Optional: Small-Sample or Non-Parametric Alternatives
- **Small samples ($n < 20$ per group):** Compute bias-corrected Hedges' *g*:
  ```r
  effectsize::hedges_g(x ~ y, data = z)
  ```
- **Skewed distributions or outliers:** Pair with non-parametric rank-biserial correlation:
  ```r
  effectsize::rank_biserial(x ~ y, data = z)
  ```

## 2. Visualize Group Densities with Annotated Cohen's d
Plot overlapping kernel density curves for each level of `y`, vertical lines at both group means, a horizontal span connecting the means, and a dynamically positioned label showing Cohen's *d* and its 95% CI:

```r
# Compute group means and extract effect size values for plot annotations
group_levels <- levels(z$y)
mean_1       <- mean(z$x[z$y == group_levels[1]], na.rm = TRUE)
mean_2       <- mean(z$x[z$y == group_levels[2]], na.rm = TRUE)
mid_x        <- (mean_1 + mean_2) / 2

d_val  <- d_res$Cohens_d
d_low  <- d_res$CI_low
d_high <- d_res$CI_high

# Base density plot
p <- ggplot(z, aes(x = x, fill = y, color = y)) +
  geom_density(alpha = 0.35, linewidth = 1) +
  geom_rug(alpha = 0.5) +
  # Vertical lines marking each group mean
  geom_vline(xintercept = mean_1, linetype = "dashed", linewidth = 0.9, color = "#1B365D") +
  geom_vline(xintercept = mean_2, linetype = "dashed", linewidth = 0.9, color = "#8C2D19")

# Determine peak density dynamically so the Cohen's d span sits cleanly near the top
peak_y  <- max(ggplot_build(p)$data[[1]]$y, na.rm = TRUE)
arrow_y <- peak_y * 0.88
label_y <- peak_y * 0.96

p +
  # Double-headed arrow illustrating the distance between group means
  annotate(
    "segment",
    x = mean_1, xend = mean_2,
    y = arrow_y, yend = arrow_y,
    arrow = arrow(ends = "both", length = unit(0.22, "cm"), type = "closed"),
    color = "#222222",
    linewidth = 0.8
  ) +
  # Cohen's d annotation centered between the group means
  annotate(
    "label",
    x = mid_x,
    y = label_y,
    label = sprintf("Cohen's d = %.2f\n95%% CI [%.2f, %.2f]", d_val, d_low, d_high),
    size = 3.8,
    fontface = "bold",
    fill = "white",
    color = "#111111",
    linewidth = 0.3
  ) +
  labs(
    title = "Group Distributions and Standardized Mean Difference",
    subtitle = sprintf(
      "%s (M = %.2f) vs. %s (M = %.2f)",
      group_levels[1], mean_1, group_levels[2], mean_2
    ),
    x = "x",
    y = "Density",
    fill = "Group (y)",
    color = "Group (y)"
  ) +
  theme_minimal(base_size = 13) +
  theme(legend.position = "top")
```

## 3. APA 7th Edition Reporting Template
If the researcher has not yet supplied console values, present this template alongside the `effectsize(t_model)` call:

> The standardized mean difference in `[variable x]` between `[Group 1]` ($M = [M_1]$, $SD = [SD_1]$) and `[Group 2]` ($M = [M_2]$, $SD = [SD_2]$) was $d = [d]$, 95% CI $[[LL], [UL]]$ ($t([df]) = [t]$, $p = [p]$).
