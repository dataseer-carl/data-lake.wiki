#  Power BI Supplier Quality Analysis

[**DataLake repo**](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Supplier%20Quality%20Analysis) | [**Trello board**](https://trello.com/b/AZnsgQmF/supplier-quality-analysis)

Only includes defects that have happened already.  Hence, cannot compute for metrics such as failure rate.  Only good for exercise in routine defect monitoring reporting.

## Cases

| Use case | DS1 | EAD | AVDD | R | Unsupervised ML | Predictive Analytics |
|:---------|:---:|:-----------:|:----:|:-:|:---------------:|:--------------------:|
| Supplier quality monitoring |  |  | x | x |  |  |

***

## [Files](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Supplier%20Quality%20Analysis/Raw)

| Filename | Columns | Rows | Size |
|:---------|--------:|-----:|-----:|
| **Supplier Quality Analysis.xlsx** |  |  | 344,074 bytes |
| [Supplier Quality Analysis.xlsx]Metrics! | 10 columns | 6,145 rows |  |
| [Supplier Quality Analysis.xlsx]Category! | 3 columns | 6 rows |  |
| [Supplier Quality Analysis.xlsx]Date! | 5 columns | 1,096 rows |  |
| [Supplier Quality Analysis.xlsx]Defect! | 2 columns | 305 rows |  |
| [Supplier Quality Analysis.xlsx]Defect Type! | 3 columns | 3 rows |  |
| [Supplier Quality Analysis.xlsx]Material Type! | 2 columns | 22 rows |  |
| [Supplier Quality Analysis.xlsx]Plant! | 2 columns | 24 rows |  |
| [Supplier Quality Analysis.xlsx]Vendor! | 2 columns | 328 rows |  |

### [[Supplier Quality Analysis.xlsx]Metrics!](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Supplier%20Quality%20Analysis/Raw)

#### Schema

* __Date__: ISO 8601 (%Y-%m-%d)
* __Sub Category ID__: reference table in *Category* sheet
* __Plant ID__: reference table in *Plant* sheet
* __Vendor ID__: reference table in *Vendor* sheet
* __Material ID__: dead link
* __Defect Type ID__: reference table in *Defect Type* sheet
* __Material Type ID__: reference table in *Material Type* sheet
* __Defect ID__: reference table in *Defect* sheet
* __Defect Qty__: total number of defects
* __Downtime min__: downtime that defect has caused in minutes

#### Sample

| Date | Sub Category ID | Plant ID | Vendor ID | Material ID | Defect Type ID | Material Type ID | Defect ID | Defect Qty | Downtime min |
|:-:|:-:|:--|:--|:--|:-:|:-:|:-:|--:|--:|
| 2014-12-01 | 6 | 10 | 173 | 959 | 1 | 9 | 247 | 0 | 0 |

#### Remarks

Values under *Date* column not visible from sheet, but can be seen in formula bar.

### [[Supplier Quality Analysis.xlsx]Category!](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Supplier%20Quality%20Analysis/Raw)

#### Schema

* __Sub Category__
* __Sub Category ID__
* __Category__

#### Sample

| Sub Category | Sub Category ID | Category |
|:--|:-:|:--|
| Electrical | 1 | Electrical |

#### Remarks

*Category* and *Sub Category* columns are identical.

### [[Supplier Quality Analysis.xlsx]Date!](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Supplier%20Quality%20Analysis/Raw)

#### Schema

* __Year__
* __MonthNumber__
* __Week__
* __Date__
* __Month__

#### Sample

| Year | MonthNumber | Week | Date | Month |
|:-:|--:|--:|:-:|:-:|
| 2012 | 1 | 1 | 2012-01-01 | Jan |

#### Remarks

Values under *Date* column not visible from sheet, but can be seen in formula bar.

### [[Supplier Quality Analysis.xlsx]Defect!](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Supplier%20Quality%20Analysis/Raw)

#### Schema

* __Defect__: Description of defect
* __Defect ID__

#### Sample

| Defect | Defect ID |
|:--|:-:|
| Dimensions - Bad Finishing | 1 |

### [[Supplier Quality Analysis.xlsx]Defect Type!](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Supplier%20Quality%20Analysis/Raw)

#### Schema

* __Defect Type__: one of `No Impact`, `Impact`, or `Rejected`
* __Defect Type ID__
* __Sort__

#### Sample

| Defect Type | Defect Type ID | Sort |
|:--|:--|--:|
| No Impact | 1 | 3 |

### [[Supplier Quality Analysis.xlsx]Material Type!](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Supplier%20Quality%20Analysis/Raw)

#### Schema

* __Material Type__
* __Material Type ID__

#### Sample

| Material Type | Material Type ID |
|:--|:-:|
| Corrugate | 1 |

### [[Supplier Quality Analysis.xlsx]Plant!](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Supplier%20Quality%20Analysis/Raw)

#### Schema

* __Plant__: City, State
* __Plant ID__

#### Sample

| Plant | Plant ID |
|:--|:-:|
| Grand Rapids, MI | 1 |

### [[Supplier Quality Analysis.xlsx]Vendor!](https://github.com/dataseer-carl/data-lake/tree/master/Power%20BI_Supplier%20Quality%20Analysis/Raw)

#### Schema

* __Vendor__: Name of vendor
* __Vendor ID__

#### Sample

| Vendor | Vendor ID |
|:--|:-:|
| Reddoit | 1 |
