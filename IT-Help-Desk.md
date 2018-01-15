# IBM Watson IT Help Desk

[**DataLake repo**](https://github.com/dataseer-carl/data-lake/tree/master/IBM%20Watson_IT%20Help%20Desk) | [**Trello board**](https://trello.com/b/Y7kW4Q7O/it-help-desk)

Help desk activity data for single period generated from logs.  Includes only closed tickets.  Great dataset to use for drilldowns from KPIs to individual performance using dashboards.

## Cases

| Use case | DS1 | Excel Ninja | AVDD | R | Unsupervised ML | Predictive Analytics |
|:---------|:---:|:-----------:|:----:|:-:|:---------------:|:--------------------:|
| End of period report |  |  | x | x |  |  |

## [Files](https://github.com/dataseer-carl/data-lake/tree/master/IBM%20Watson_IT%20Help%20Desk/Raw)

| Filename | Columns | Rows | Size |
|:---------|--------:|-----:|-----:|
| WA_Fn-UseC_-IT-Help-Desk.csv | 10 columns | 100,000 rows | 8,372,702 bytes |

## [WA_Fn-UseC_-IT-Help-Desk.csv](https://github.com/dataseer-carl/data-lake/blob/master/IBM%20Watson_IT%20Help%20Desk/Raw/WA_Fn-UseC_-IT-Help-Desk.csv)

*Click section header above to view file.*

### Schema

* __ticket__<br/>
	Ticket ID
* __requestor__<br/>
	Employee who submitted the ticket.
* __RequestorSeniority__<br/>
	Employee's seniority within the company.
* __ITOwner__<br/>
	IT employee who serviced the ticket.
* __FiledAgainst__<br/>
	Functional area against which the ticket was filed (*Systems*, *Software*, *Hardware*, *Access/Login*).
* __TicketType__<br/>
	Whether the ticket was a request for new services or an issue with existing services.
* __Severity__<br/>
	Submitter-assigned severity of the ticket.
* __Priority__<br/>
	IT-assigned priority of the ticket.
* __daysOpen__<br/>
	Number of days the ticket was open.
* __Satisfaction__<br/>
	Satisfaction with the resolution of the ticket (reported by the submitter).

### Sample

| ticket | requestor | RequestorSeniority | ITOwner | FiledAgainst | TicketType | Severity | Priority | daysOpen | Satisfaction |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1929 | 1 - Junior | 50 | Systems | Issue | 2 - Normal | 0 - Unassigned | 3 | 1 - Unsatisfied |