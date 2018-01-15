# IT Help Desk

## End of period report

[**Trello card**](https://trello.com/c/xCUkV24T/4-template-use-case) | GitHub repo

### AVDD

#### Dashboards

Considering that dashboards are typically used for datasets that continually update, and given that this data source is a snapshot of a larger data source in principle; this data source is best used for a dashboard.

Given the scope of the data, here are some [metrics](https://www.zendesk.com/resources/top-10-help-desk-metrics/) that can be answered:

##### High-level metrics

These metrics should answer the question: how did we perform this period?

* **Support tickets solved**: row count
* **Satisfaction ratings**: rating distribution
* **Resolution time**: if period used to solve issues in timely manner or to resolve backlog (distribution of days open of resolved tickets)

##### Analytics

The graphics should be able to monitor relevant trends.

* Distribution of tickets for insights such as:
   - adherence to soft or implicit guidelines: e.g. whether *severe* tickets were *prioritised*
   - monitoring of trends in tickets to alert other IT departments (although help desk data might be accessed by another unit that performs this function). For example:
      + Composition of tickets: whether there is a spike in issues
      + *FiledAgainst* vs. *TicketType*

##### Action

The dashboard should also possess features that allow the user to hone in on specific talents that need to be tapped to boost performance.

* assess **individual performance** based on quantity and quality
   - enrich context by showing distribution of quantity and quality across *FiledAgainst* categories of each *ITOwner*; hopefully to answer questions like whether the resource has a skill bias

Exercise is good for workshop task of AVDD Day 2 since data set is relatively simple.

### R

Principles that need to be employed are identical the ones laid out in AVDD.  Format of exercise changes to a static report; i.e. reporting tables and some charts.

Could be used for both data wrangling and viz.