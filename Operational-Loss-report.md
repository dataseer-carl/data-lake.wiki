# Banking Loss Events

## Operational Loss report

[**Trello card**](https://trello.com/c/LKLZGfcD/4-operational-loss-report) | GitHub repo

### Data

Must filter data per year; except for when producing historical trends: data must be historical until as-of-year.

### AVDD: Viz

- [ ] **Bubble grid** of event frequency per *Business* vs. *Risk Category*<br/>
Indicator of UX (i.e. reputational risk) and breakdown of controls
- [ ] **Treemap** of breakdown of total net losses per *Region*, *Business*, *Risk Category*, and *Risk Sub-Category*
- [ ] **Small multiples of line charts** of annual total losses per *Region*
- [ ] **Heat map** of *recovery rate* per *region* vs. *business*
- [ ] **Small multiples of scatter plots** of "Discovery lag" vs. *Losses* per *Region*<br/>
Assess efficacy of operational risk controls
- [ ] **Horizon plot** of annual losses per *Risk Category*<br/>
Alternative to facetted line plot with too many panels
- [ ] **Calendar heatmap** of losses of each event for the year

### R

The R scripts used to produce ggplot2 plots for **AVDD: Viz** will also be used in instructor-led demos during viz day in R.

Apart from, creation of reporting tables to show breakdown of operational losses across years can be used in data wrangling lectures.

Basically, two versions of the report can be created: one traditional (tables) and a viz-laden version.  The report should be able to convey at least the ff:

* Breakdown of total losses, recovery amounts, and total net losses per year ala-FS
* Frequency per risk category for each business line
* Regional comparisons