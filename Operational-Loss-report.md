# Banking Loss Events

## Operational Loss report

[**Trello card**](https://trello.com/c/LKLZGfcD/4-operational-loss-report) | GitHub repo

### Data

Must filter data per year; except for when producing historical trends: data must be historical until as-of-year.

### Report contents

Since data should be divided into years, a report that contains the following can be produced for each year:

- [ ] Loss breakdown: where did losses come from?
   * Reporting table on overall summary
   * Reporting table on regional summaries
   * Reporting table on summaries per risk category
   * Reporting table on summary per region per risk category
- [ ] Monitoring for breakdown of controls: small but frequent events
   * **Small multiples of line chart** of annual loss event frequency per *Business* vs. *Risk Category* <br/>
   Comparison with historical baseline
   * **Bubble grid** of loss event frequency per *Business* vs. *Risk Category* for each *Region* <br/>
   If there is a deviation from baseline, what happened? Which *Region*s and *Business*es were affected?
- [ ] Monitoring for breakdown of controls: rare but large events
   * Comparison with historical baseline
      + **Small multiples of bar chart** of annual losses per *Business* vs. *Risk Category*
      + **Horizon plot** of monthly losses per *Business* vs. *Risk Category*
   * If there is a deviation from baseline, what happened? Which *Region*s and *Business*es were affected?<br/>
   **Treemap** of loss event frequency per *Business* vs. *Risk Category* for each *Region*
- [ ] Monitoring for breakdown of controls: recovery rates
   * **Heat map** of *Recovery Rate* per *Risk Category* vs. *Business* for each *Region*
- [ ] Monitoring for breakdown of controls: timeliness in discovering loss events
   * **Scatter plot** of "discovery lag" vs. magnitude of loss
- [ ] History of loss events for the year: to provide context regarding losses
   * **Calendar heat map** of losses
   * **Calendar heat map** of loss event frequency

#### AVDD

##### Adv Viz

Demonstration of custom plots

##### Dashboard Design

Demonstration of drilldowns and details on-demand

#### R

Can be used as:

* recreation of graphics and tables using previous year's data as workshop; and
* demonstration of what kind of data wrangling is needed to visualise reporting tables