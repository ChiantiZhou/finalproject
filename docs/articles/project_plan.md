# Waterborne outbreak analysis plan

## Research question

Across U.S. outbreaks classified by CDC as primarily waterborne, does
the onset month with the most reported primary illnesses have more
outbreaks, larger typical outbreaks, or a few exceptionally large
outbreaks?

## Population and variables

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

## Analysis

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
