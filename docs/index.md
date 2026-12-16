# finalproject

Zihan Zhou · BST260 Final Project · Fall 2026

This project asks two questions. Can a few unusually large waterborne
outbreaks determine which month has the most reported illnesses? And
does the association between parents’ heights and adult height differ
between sons and daughters?

## A single outbreak drove the March peak

In U.S. reports from 1971–2023, March had the most illnesses (419,084).
One Wisconsin outbreak accounted for 96.2% of that total. After
excluding the three largest outbreaks nationwide, July led with 47,020
illnesses. July also had the most reported outbreaks. [Read the outbreak
analysis](https://chiantizhou.github.io/finalproject/articles/waterborne-seasonality.html)
· [CDC outbreak
data](https://data.cdc.gov/Foodborne-Waterborne-and-Related-Diseases/NORS/5xkq-dg7x)

![Reported illnesses by month, before and after excluding the three
largest
outbreaks](https://chiantizhou.github.io/finalproject/articles/waterborne-seasonality_files/figure-html/unnamed-chunk-4-1.png)

Reported illnesses by month, before and after excluding the three
largest outbreaks

## Taller parents tended to have taller adult children

Among 934 adult children in 205 families, both parents’ heights were
positively associated with adult child height after accounting for the
other parent’s height. For both parents, the family-clustered 95%
confidence interval for the difference between the sons’ and daughters’
slopes included zero. [Read the family height
analysis](https://chiantizhou.github.io/finalproject/articles/galton-family-heights.html)
· [HistData dataset
documentation](https://friendly.github.io/HistData/reference/GaltonFamilies.html)

![Scatterplots of adult child height against each parent’s height with
fitted lines for sons and
daughters](https://chiantizhou.github.io/finalproject/articles/galton-family-heights_files/figure-html/unnamed-chunk-3-1.png)

Scatterplots of adult child height against each parent’s height with
fitted lines for sons and daughters

## Project materials

[Original
proposal](https://chiantizhou.github.io/finalproject/articles/proposal.html)
· [Analysis
plan](https://chiantizhou.github.io/finalproject/articles/project_plan.html)
· [GitHub repository](https://github.com/ChiantiZhou/finalproject)

To rebuild the site, install Quarto and the packages listed under
`Suggests` in `DESCRIPTION`, then run
[`pkgdown::build_site()`](https://pkgdown.r-lib.org/reference/build_site.html)
from the repository root.
