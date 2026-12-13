# BST260 Final Project Analysis Plan

## Topic 1 — Waterborne outbreaks

### Research question

Across U.S. outbreaks classified by CDC as primarily waterborne, does
the onset month with the most reported primary illnesses have more
outbreaks, larger typical outbreaks, or a few exceptionally large
outbreaks?

### Population and variables

The unit is one outbreak report in the course package’s National
Outbreak Reporting System snapshot. Include records with
`primary_mode == "Water"` from all available reporting jurisdictions and
years. The exposure is the calendar month of the earliest reported
illness onset, coded as a 12-level categorical variable. The outcome is
the outbreak’s reported estimated number of primary illnesses, a
discrete count.

Treat an absent or invalid month as missing and exclude that record from
month-specific summaries. Count reports with known months even if the
illness count is missing. Use available illness counts for totals and
size summaries and report the number missing.

### Analysis

Pool years and compare monthly outbreak counts, total primary illnesses,
and median outbreak size. Compare the month with the most illnesses with
the month with the most outbreaks and the months with the largest
medians. Rank outbreaks with a valid month and case count nationally,
exclude the three largest, and recompute monthly illness totals. Resolve
any ties at the exclusion cutoff by CDC row identifier.

This descriptive analysis uses unadjusted totals. Reporting year,
jurisdiction, and water exposure setting may influence the seasonal
composition of reported outbreaks. These are priorities for a follow-up
stratified analysis where comparable coverage is available.

## Topic 2 — Parental height and adult height

### Research question

Does the association between each parent’s height and adult child height
differ between sons and daughters in Galton’s historical family sample?

### Population and variables

Each observation is one adult child in
[`HistData::GaltonFamilies`](https://friendly.github.io/HistData/reference/GaltonFamilies.html).
The predictors are father’s height and mother’s height, both continuous
and measured in inches, and the child’s recorded sex as a categorical
variable. The outcome is adult child height in inches. Use the family ID
to identify siblings.

Use complete cases for the family ID, both parental heights, recorded
sex, and adult child height. Report how many rows this rule excludes
from the packaged dataset.

### Analysis

Summarize parental heights once per family and adult child heights by
recorded sex. Fit one linear model with both parents’ heights, child
sex, and an interaction between each parent’s height and child sex.
Estimate each parent’s slope for sons and daughters while holding the
other parent’s height fixed. Compare the slopes directly using the
sons-minus-daughters contrasts. Calculate 95% confidence intervals with
standard errors clustered by family to account for related observations.
Interpret the estimates as associations in this historical sample.
