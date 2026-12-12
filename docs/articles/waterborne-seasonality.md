# Do a Few Large Outbreaks Drive the Peak in Reported Waterborne Disease Cases?

## Objective

Does the calendar month with the most reported waterborne outbreak
illnesses have more outbreaks, larger typical outbreaks, or a few
unusually large ones? I compare the frequency, size, and total burden of
reported outbreaks by onset month and repeat the comparison after
removing the three largest outbreaks nationwide.

## Data and eligibility

The course package bundles a snapshot of the CDC National Outbreak
Reporting System (NORS) as `waterborne`. The package documentation
identifies the [CDC API
endpoint](https://data.cdc.gov/api/v3/views/5xkq-dg7x/query.json) as its
source. The analysis uses the packaged snapshot because the live dataset
can change. One row represents one outbreak reported by a U.S. local,
state, or territorial health department. The `month` and `year` fields
refer to the earliest reported illness onset. `illnesses` gives the
estimated primary case count, including probable and
laboratory-confirmed cases under each outbreak’s definition. I assign
the entire count to the recorded onset month. [CDC data and field
definitions](https://data.cdc.gov/Foodborne-Waterborne-and-Related-Diseases/NORS/5xkq-dg7x).

``` r

data("waterborne", package = "finalproject")

field <- function(rows, name) {
  vapply(rows, function(row) {
    value <- row[[name]]
    if (length(value) == 0L) NA_character_ else as.character(value)
  }, character(1))
}

water <- waterborne[which(field(waterborne, "primary_mode") == "Water")]
outbreaks <- data.frame(
  id = field(water, ":id"),
  year = as.numeric(field(water, "year")),
  month = as.numeric(field(water, "month")),
  state = field(water, "state"),
  cases = as.numeric(field(water, "illnesses"))
)
stopifnot(!anyNA(outbreaks$id), !anyDuplicated(outbreaks$id))

valid_month <- outbreaks$month %in% 1:12
valid_cases <- is.finite(outbreaks$cases) & outbreaks$cases >= 0 &
  outbreaks$cases == floor(outbreaks$cases)
outbreaks$cases[!valid_cases] <- NA_real_
dated <- outbreaks[valid_month, ]

missingness <- data.frame(
  Field = c("Onset month", "Illness count", "Both fields"),
  `Missing or invalid` = c(sum(!valid_month), sum(!valid_cases),
                           sum(!valid_month & !valid_cases)),
  check.names = FALSE
)
knitr::kable(missingness, caption = "Missingness among waterborne reports.")
```

| Field         | Missing or invalid |
|:--------------|-------------------:|
| Onset month   |                  0 |
| Illness count |                  0 |
| Both fields   |                  0 |

Missingness among waterborne reports. {.table .caption-top}

Of the 66,713 reports in the snapshot, 3,106 identify water as the
primary mode of transmission. These reports span 1971–2023. All have a
usable onset month and illness count. Under the analysis rules, reports
without a usable month would be excluded from monthly summaries. Reports
with a usable month and a missing count would contribute to outbreak
frequency only.

## Monthly patterns and sensitivity analysis

I pooled outbreaks by calendar month across years. To measure how much
the largest reports affect the results, I removed the three largest
outbreaks among those with a usable month and illness count. I broke any
size ties by CDC row ID and recomputed totals with the same month
grouping.

``` r

ranked <- dated[!is.na(dated$cases), ]
largest <- head(ranked[order(-ranked$cases, ranked$id), ], 3)
trimmed <- dated[!dated$id %in% largest$id, ]

by_month <- function(rows, summarize) {
  vapply(1:12, function(month) {
    summarize(rows$cases[rows$month == month])
  }, numeric(1))
}

monthly <- data.frame(
  Month = month.abb,
  Outbreaks = by_month(dated, length),
  `Reported illnesses` = by_month(dated, function(x) sum(x, na.rm = TRUE)),
  `Median illnesses per outbreak` = by_month(dated, function(x) median(x, na.rm = TRUE)),
  `Illnesses after exclusions` = by_month(trimmed, function(x) sum(x, na.rm = TRUE)),
  check.names = FALSE
)
knitr::kable(monthly, format.args = list(big.mark = ","),
             caption = "Reported waterborne outbreaks by earliest illness onset month.")
```

| Month | Outbreaks | Reported illnesses | Median illnesses per outbreak | Illnesses after exclusions |
|:---|---:|---:|---:|---:|
| Jan | 169 | 20,419 | 8.0 | 7,419 |
| Feb | 140 | 6,122 | 8.0 | 6,122 |
| Mar | 212 | 419,084 | 7.5 | 16,084 |
| Apr | 204 | 8,780 | 6.0 | 8,780 |
| May | 247 | 21,014 | 8.0 | 21,014 |
| Jun | 428 | 50,468 | 12.0 | 39,068 |
| Jul | 624 | 47,020 | 12.0 | 47,020 |
| Aug | 435 | 40,684 | 11.0 | 40,684 |
| Sep | 224 | 12,887 | 6.0 | 12,887 |
| Oct | 153 | 10,940 | 6.0 | 10,940 |
| Nov | 148 | 9,450 | 6.5 | 9,450 |
| Dec | 122 | 7,725 | 5.0 | 7,725 |

Reported waterborne outbreaks by earliest illness onset month. {.table
.caption-top}

``` r

knitr::kable(
  data.frame(Year = largest$year, Month = month.name[largest$month],
             Jurisdiction = largest$state, Illnesses = largest$cases,
             `CDC row ID` = largest$id, check.names = FALSE),
  format.args = list(big.mark = ","),
  caption = "Three outbreak reports excluded in the sensitivity analysis."
)
```

|  Year | Month   | Jurisdiction | Illnesses | CDC row ID         |
|------:|:--------|:-------------|----------:|:-------------------|
| 1,993 | March   | Wisconsin    |   403,000 | row-b73t.nv5m_99ab |
| 1,987 | January | Georgia      |    13,000 | row-zsp9~keda_4svg |
| 1,983 | June    | Pennsylvania |    11,400 | row-heq9.7ssv-t552 |

Three outbreak reports excluded in the sensitivity analysis. {.table
.caption-top}

``` r

par(mar = c(4, 6, 1, 1), las = 1)
barplot(
  rbind(monthly[["Reported illnesses"]], monthly[["Illnesses after exclusions"]]),
  beside = TRUE, names.arg = month.abb, col = c("#234D75", "#5CA394"),
  border = NA, yaxt = "n", ylab = "Reported primary illnesses",
  ylim = c(0, 450000)
)
ticks <- seq(0, 400000, by = 100000)
axis(2, at = ticks, labels = format(ticks, big.mark = ",", trim = TRUE))
legend("topright", c("All outbreaks", "After excluding the three largest"),
       fill = c("#234D75", "#5CA394"), bty = "n", border = NA)
```

![Paired monthly bars on a linear scale. March dominates with all
outbreaks; July is highest after removing the three largest
outbreaks.](waterborne-seasonality_files/figure-html/unnamed-chunk-4-1.png)

## Findings

March had the highest total with **419,084 reported primary illnesses**.
It had 212 outbreaks and a median of 7.5 illnesses per outbreak. July
had the most outbreaks (624) and shared the highest median (12) with
June. Across all waterborne reports the median was 9 illnesses, the
middle half ranged from 3 to 31, and counts ranged from 2 to 403,000.

The March 1993 Wisconsin outbreak accounted for **96.2% of March’s
total** and 61.6% of illnesses across all months. Excluding it and the
next two largest reports reduced March’s total to 16,084 and shifted the
peak to **July, with 47,020 illnesses**. The March peak is therefore
attributable primarily to one outbreak. July’s peak in the sensitivity
analysis coincides with the highest outbreak count and a relatively high
median size.

## Limitations

The totals describe detected, investigated, and reported outbreaks. They
cannot estimate population incidence without denominators and
information on unreported illness. Reporting practices, surveillance
coverage, and outbreak definitions can vary across jurisdictions and
decades. Assigning all illnesses to the first onset month can
concentrate a multi-month outbreak’s count in a single month. Removing
the largest reports shows how sensitive the peak is to extreme events,
which still contribute to public health burden. A follow-up could
compare monthly patterns within reporting eras and water exposure
settings to assess how consistently the summer pattern appears. [CDC
guidance on NORS data](https://www.cdc.gov/nors/data/).
