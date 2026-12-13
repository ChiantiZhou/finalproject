# Parental Height and Adult Height in Sons and Daughters

## Research question

Is each parent’s height associated differently with adult height in sons
and daughters? I estimate the association with each parent’s height
while holding the other parent’s height fixed.

## Data

[`HistData::GaltonFamilies`](https://friendly.github.io/HistData/reference/GaltonFamilies.html)
contains measurements from Francis Galton’s historical family study. The
package draws on Galton’s notebook, which Beverley Shipley transcribed
in 2001. The package documentation says 29 children with nonnumeric
heights were omitted before the data were distributed ([HistData package
authors, n.d.](#ref-histdata-galtonfamilies)).

Each row represents one adult child. The outcome is the child’s height
in inches. The predictors are the father’s and mother’s heights in
inches and the child’s recorded sex. The family ID identifies siblings.
I use the original heights for both sexes, on the same inch scale.

``` r

data("GaltonFamilies", package = "HistData")
fields <- c("family", "father", "mother", "gender", "childHeight")
raw <- GaltonFamilies[fields]
heights <- raw[complete.cases(raw), ]
heights$gender <- factor(heights$gender, levels = c("female", "male"))
n_families <- length(unique(heights$family))

parents <- heights[!duplicated(heights$family), ]
measurements <- list(
  "Fathers (one per family)" = parents$father,
  "Mothers (one per family)" = parents$mother,
  "Daughters" = heights$childHeight[heights$gender == "female"],
  "Sons" = heights$childHeight[heights$gender == "male"]
)
summary_heights <- t(vapply(measurements, function(x) {
  c(N = length(x), Mean = mean(x), SD = sd(x), Min = min(x), Max = max(x))
}, numeric(5)))
knitr::kable(summary_heights, digits = 2, caption = "Height summaries in inches.")
```

|                          |   N |  Mean |   SD | Min |  Max |
|:-------------------------|----:|------:|-----:|----:|-----:|
| Fathers (one per family) | 205 | 69.32 | 2.65 |  62 | 78.5 |
| Mothers (one per family) | 205 | 64.00 | 2.33 |  58 | 70.5 |
| Daughters                | 453 | 64.10 | 2.36 |  56 | 70.5 |
| Sons                     | 481 | 69.23 | 2.62 |  60 | 79.0 |

Height summaries in inches. {.table .caption-top}

The model uses 934 adult children from 205 families. The complete-case
rule removed 0 rows from the packaged data. The parent summaries count
each family once. The model uses one row per child, so larger families
contribute more observations.

## Model

I fit a linear regression with both parental heights, child sex, and an
interaction between child sex and each parent’s height. With daughters
as the reference group, the interaction coefficients give the difference
in slope between sons and daughters. For the uncertainty estimates, I
cluster standard errors by family because siblings share parents and may
have correlated heights. The 95% intervals use a t critical value with
the number of families minus one degree of freedom.

``` r

fit <- lm(childHeight ~ (father + mother) * gender, data = heights)
cov_family <- sandwich::vcovCL(fit, cluster = heights$family, type = "HC1")

contrasts <- rbind(
  "Father: daughters" = c(0, 1, 0, 0, 0, 0),
  "Father: sons" = c(0, 1, 0, 0, 1, 0),
  "Father: sons minus daughters" = c(0, 0, 0, 0, 1, 0),
  "Mother: daughters" = c(0, 0, 1, 0, 0, 0),
  "Mother: sons" = c(0, 0, 1, 0, 0, 1),
  "Mother: sons minus daughters" = c(0, 0, 0, 0, 0, 1)
)
stopifnot(identical(names(coef(fit)),
                    c("(Intercept)", "father", "mother", "gendermale",
                      "father:gendermale", "mother:gendermale")))
estimate <- drop(contrasts %*% coef(fit))
se <- sqrt(diag(contrasts %*% cov_family %*% t(contrasts)))
margin <- qt(0.975, df = n_families - 1) * se
slopes <- cbind(Estimate = estimate, Lower = estimate - margin,
                Upper = estimate + margin)
knitr::kable(slopes, digits = 2,
             caption = "Adjusted slopes and family-clustered 95% confidence intervals.")
```

|                              | Estimate | Lower | Upper |
|:-----------------------------|---------:|------:|------:|
| Father: daughters            |     0.37 |  0.29 |  0.46 |
| Father: sons                 |     0.42 |  0.32 |  0.51 |
| Father: sons minus daughters |     0.05 | -0.06 |  0.15 |
| Mother: daughters            |     0.30 |  0.20 |  0.41 |
| Mother: sons                 |     0.33 |  0.21 |  0.44 |
| Mother: sons minus daughters |     0.03 | -0.12 |  0.17 |

Adjusted slopes and family-clustered 95% confidence intervals. {.table
.caption-top}

## Height patterns

The points show the observed heights. The fitted lines hold the other
parent’s height at its mean across families. The vertical gap between
the lines shows the fitted difference in height at a given parental
height, while their slopes show how that height is associated with the
child’s height.

``` r

palette <- c(female = "#7B416D", male = "#1F5D82")
par(mfrow = c(1, 2), mar = c(4.2, 4.2, 1, 0.7))
for (parent in c("father", "mother")) {
  plot(heights[[parent]], heights$childHeight,
       xlab = paste(tools::toTitleCase(parent), "height (inches)"),
       ylab = "Adult child height (inches)", pch = 16, cex = 0.65,
       col = adjustcolor(palette[heights$gender], alpha.f = 0.24))
  grid <- data.frame(father = mean(parents$father), mother = mean(parents$mother))
  grid <- grid[rep(1, 80), ]
  grid[[parent]] <- seq(min(heights[[parent]]), max(heights[[parent]]),
                       length.out = nrow(grid))
  for (group in names(palette)) {
    grid$gender <- group
    lines(grid[[parent]], predict(fit, newdata = grid), lwd = 2, col = palette[group])
  }
  if (parent == "father") {
    legend("topleft", c("Daughters", "Sons"), col = palette, lwd = 2, bty = "n")
  }
}
```

![Two scatterplots with adult child height on the vertical axis and
father or mother height on the horizontal axis. Fitted lines rise for
sons and
daughters.](galton-family-heights_files/figure-html/unnamed-chunk-3-1.png)

## Findings

For both sons and daughters, taller parents were associated with taller
adult children after accounting for the other parent’s height. For each
additional inch of father’s height, the predicted increase was 0.37
inches for daughters and 0.42 inches for sons. For mother’s height, the
corresponding estimates were 0.30 and 0.33 inches.

The direct comparisons are the *sons minus daughters* rows. Both
confidence intervals include zero, so this sample offers limited
evidence that either parent’s slope differs by child sex. In the figure,
the lines for sons sit higher, but a difference in average height
doesn’t by itself tell us that parental height has a different
association with sons’ and daughters’ heights.

## Limitations

These families come from a historical sample, so the estimates may
differ in other populations or generations. Height can reflect both
genetic and environmental factors, including nutrition and childhood
living conditions. The regression estimates associations and cannot
separate those influences. The family adjustment accounts for correlated
observations when calculating intervals. It doesn’t address how families
were selected or how much influence larger families have on the fitted
slopes.

## Use of AI

In my proposal, I chose the research question and planned to fit a
regression model with both parents’ heights and interactions with child
sex. OpenAI Codex wrote the R code for the interaction model, calculated
family-clustered standard errors to account for siblings, and used
linear contrasts to estimate the difference in slopes between sons and
daughters for each parent. Codex also helped prepare the summaries,
figure, and initial vignette draft.

## References

HistData package authors. n.d. *GaltonFamilies: Galton’s Data on the
Heights of Parents and Their Children, by Child*.
<https://cran.r-project.org/web/packages/HistData/refman/HistData.html#GaltonFamilies>.
