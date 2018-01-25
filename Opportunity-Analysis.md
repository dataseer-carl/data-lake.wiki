# IBM Watson Banking Loss Events

[**DataLake repo**](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Opportunity%20Analysis) | [**Trello board**](https://trello.com/b/2tjz8aRn/opportunity-analysis)

Good depiction of a typical operational loss events database of a bank.  Data file being an xlsx-file is nice touch since operational risk database typically manually collated from decentralised sources.

## Cases

| Use case | DS1 | EAD | AVDD | R | Unsupervised ML | Predictive Analytics |
|:---------|:---:|:---:|:----:|:-:|:---------------:|:--------------------:|
| Operational Loss report |  |  | x | x |  |  |

***

## [Files](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Opportunity%20Analysis/Raw)

| Filename | Columns | Rows | Size |
|:---------|--------:|-----:|-----:|
| **Opportunity Tracking.xlsx** |  |  | 82,011 bytes |
| [Opportunity Tracking.xlsx]Account! | 4 columns | 357 rows |  |
| [Opportunity Tracking.xlsx]Fact! | 13 columns | 487 rows |  |
| [Opportunity Tracking.xlsx]Opportunity! | 5 columns | 486 rows |  |
| [Opportunity Tracking.xlsx]Partner! | 3 columns | 101 rows |  |
| [Opportunity Tracking.xlsx]Product! | 2 columns | 25 rows |  |
| [Opportunity Tracking.xlsx]Sales Stage! | 3 columns | 5 rows |  |

### [[Opportunity Tracking.xlsx]Account!](https://github.com/dataseer-carl/data-lake/blob/master/Power%20BI_Opportunity%20Analysis/Raw/Opportunity%20Tracking.xlsx)

#### Schema

* __Account__: Account name
* __Region__: one of `Central`, `East`, or `West`
* __Segment__: one of `Large`, `Small & Medium`, or `Strategic`
* __Account ID__

#### Sample

| Account | Region | Segment | Account ID |
|:--|:-:|:-:|:--|
| Damkix | East | Strategic | 6

### [[Opportunity Tracking.xlsx]Fact!](https://github.com/dataseer-carl/data-lake/blob/master/Power%20BI_Opportunity%20Analysis/Raw/Opportunity%20Tracking.xlsx)

#### Schema

* __EstimatedCloseDate__
* __Opportunity ID__: reference table in *Opportunity* sheet
* __Sales Stage ID__: reference table in *Sales Stage* sheet
* __Account ID__: reference table in *Account* sheet
* __Partner ID__: reference table in *Partner* sheet
* __Product ID__: reference table in *Product* sheet
* __ProductRevenue__: this is a salesperson’s estimate of what he believes the revenue will be
* __FactoredProductRevenue__: *Revenue* $\times$ *Probability*; which is determined by the deal's current *Sales Stage*
* __Create Date__: Date sales process was initiated.  [May be in number of days from Excel epoch.]
* __Opportunity Days__: Estimated duration of sales process.  *EstimatedCloseDate* - *Create Date*
* __Year__: Year of estimated close date
* __Month\_Number__: Month of estimated close date
* __Month: Month of estimated close date in %b format

#### Sample

| EstimatedCloseDate | Opportunity ID | Sales Stage ID | Account ID | Partner ID | Product ID | ProductRevenue | FactoredProductRevenue | Create Date | Opportunity Days | Year | Month_Number | Month |
|:--|:--|:-:|:--|:--|:--|--:|--:|--:|--:|:-:|:-:|:-:|
| 2015-11-20  10:59:00 AM | 84 | 1 | 72 | 22 | 1 | 356,981 | 35,698 | 41679 | 649 | 2015 | 11 | Nov |

#### Remarks

In *Fact*, there are two rows whose *Opportunity ID* = `302`.

### [[Opportunity Tracking.xlsx]Opportunity!](https://github.com/dataseer-carl/data-lake/blob/master/Power%20BI_Opportunity%20Analysis/Raw/Opportunity%20Tracking.xlsx)

#### Schema

* __Name__: name of deal
* __Opportunity ID__
* __Rank__: rank of deal size
* __SizeID__: code of deal size as classified by salesperson
* __Opportunity Size__: size classification of deal as determined by sales person

#### Sample

| Name | Opportunity ID | Rank | SizeID | Opportunity Size |
|:--|:-:|--:|:-:|:-:|
| Opportunity #1 | 1 | 12 | 1 | Small |

### [[Opportunity Tracking.xlsx]Partner!](https://github.com/dataseer-carl/data-lake/blob/master/Power%20BI_Opportunity%20Analysis/Raw/Opportunity%20Tracking.xlsx)

#### Schema

* __Partner__: name of partner
* __Partner ID__
* __Partner Driven__: whether channel is partner-driven or not

#### Sample

| Partner | Partner ID | Partner Driven |
|:--|:--|:-:|
| Daltdexon | 1 | Yes |

#### Remarks

Includes `Direct` sales channel; which is the only *Partner* that is not partner-driven

### [[Opportunity Tracking.xlsx]Product!](https://github.com/dataseer-carl/data-lake/blob/master/Power%20BI_Opportunity%20Analysis/Raw/Opportunity%20Tracking.xlsx)

#### Schema

* __Product Code__: product name
* __Product ID__

#### Sample

| Product Code | Product ID |
|:--|:-:|
| Abbas | 1 |

### [[Opportunity Tracking.xlsx]Sales Stage!](https://github.com/dataseer-carl/data-lake/blob/master/Power%20BI_Opportunity%20Analysis/Raw/Opportunity%20Tracking.xlsx)

#### Schema

* __Probability__: probability that deals in this stage of the sales process will be closed
* __Sales Stage__: descriptive name of sales stage
* __Sales Stage ID__

#### Sample

| Probability | Sales Stage | Sales Stage ID |
|--:|:-:|:-:|
| 10% | Lead | 1 |