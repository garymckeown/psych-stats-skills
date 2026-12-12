# R Implementation: Data Screening and Descriptives

```r
library(easystats)
library(tidyverse)
```

## Structure
```r
glimpse(z)
datawizard::data_codebook(z)
datawizard::data_duplicated(z)
```

## Missingness
```r
colSums(is.na(z))
naniar::vis_miss(z)
naniar::mcar_test(z[, c("x", "y", "w")])  # Little's MCAR test on a few numeric variables (fails with many/collinear columns)
```

## Distributions and outliers
```r
performance::check_outliers(z$x, method = c("zscore_robust", "iqr"))
ggplot(z, aes(x)) + geom_histogram(bins = 30)
ggplot(z, aes(sample = x)) + stat_qq() + stat_qq_line()
```

## Descriptives
```r
datawizard::describe_distribution(z)
z |> group_by(group) |> summarise(n = n(), M = mean(x, na.rm = TRUE), SD = sd(x, na.rm = TRUE))
```

## Reshape
```r
long <- tidyr::pivot_longer(z, cols = c(t1, t2, t3), names_to = "time", values_to = "y")
wide <- tidyr::pivot_wider(long, names_from = time, values_from = y)
```
