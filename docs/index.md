# finalproject

Zihan Zhou · BST260 Final Project · Fall 2026

This project examines whether a few unusually large outbreaks drive the
calendar-month peak in reported U.S. waterborne outbreak illnesses. In
the CDC snapshot for 1971–2023, March leads in reported illnesses. A
single Wisconsin outbreak accounts for 96.2% of the March total. After
excluding the three largest outbreaks nationwide, July has the highest
total.

Read the [waterborne outbreak
analysis](https://chiantizhou.github.io/finalproject/articles/waterborne-seasonality.html)
and the [analysis
plan](https://chiantizhou.github.io/finalproject/articles/project_plan.html).

The [family height
analysis](https://chiantizhou.github.io/finalproject/articles/galton-family-heights.html)
uses Galton’s historical data to compare how each parent’s height is
associated with adult height in sons and daughters, accounting for
siblings in the same family when estimating uncertainty.

To rebuild the site from the repository root, install Quarto and the R
packages listed under `Suggests` in `DESCRIPTION`, then run
[`pkgdown::build_site()`](https://pkgdown.r-lib.org/reference/build_site.html).
The analysis uses the CDC snapshot bundled with the package.
