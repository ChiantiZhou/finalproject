# BST260 Final Project Proposal

Dear BST260 Teaching Team, Fall 2026,

For my final project, I plan to write two vignettes using datasets from
our course.

## Topic 1 — Do a Few Large Outbreaks Drive the Peak in Reported Waterborne Disease Cases?

Data source: CDC National Outbreak Reporting System ([Centers for
Disease Control and Prevention, n.d.](#ref-cdc-nors)).

I will use the CDC waterborne disease outbreak dataset (waterborne) from
the course R package to examine whether the calendar month with the most
reported cases had more outbreaks, typically larger outbreaks, or a few
unusually large ones. I will group outbreaks by start month across years
and compare the number of outbreaks, total reported cases, and median
cases per outbreak. I will then recalculate the monthly case totals
after excluding the three largest outbreaks to see whether the peak
month changes. I will describe how missing start dates and case counts
affect the comparisons.

## Topic 2 — Parental Height and Adult Height in Sons and Daughters

Data source: `GaltonFamilies` from the `HistData` package ([HistData
package authors, n.d.](#ref-histdata-galtonfamilies)).

I will use GaltonFamilies from the HistData package, which we used in a
BST260 problem set, to ask whether fathers’ and mothers’ heights are
associated differently with adult height in sons and daughters. I will
summarize and plot the height measurements, then fit a regression model
with both parents’ heights and an interaction between each parent’s
height and child sex. This will let me compare the estimated
associations for sons and daughters while accounting for the other
parent’s height. I will account for siblings from the same family when
calculating confidence intervals and discuss the limitations of the
historical sample.

## References

Centers for Disease Control and Prevention. n.d. *National Outbreak
Reporting System (NORS)*.
<https://data.cdc.gov/Foodborne-Waterborne-and-Related-Diseases/NORS/5xkq-dg7x>.

HistData package authors. n.d. *GaltonFamilies: Galton’s Data on the
Heights of Parents and Their Children, by Child*.
<https://cran.r-project.org/web/packages/HistData/refman/HistData.html#GaltonFamilies>.
