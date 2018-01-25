# Fitch Sovereign Ratings History

[**DataLake repo**](https://github.com/dataseer-carl/data-lake/tree/master/Fitch_Sovereign%20Ratings%20History) | [**Trello board**](https://trello.com/b/Z8LmSSzV/sovereign-ratings-history)

Good example of a category migration or category tracking dataset.

## Cases

| Use case | DS1 | EAD | AVDD | R | Unsupervised ML | Predictive Analytics |
|:---------|:---:|:-----------:|:----:|:-:|:---------------:|:--------------------:|
| Ratings migration |  |  | x | x | x |  |

***

## Files

| Filename | Columns | Rows | Size |
|:---------|--------:|-----:|-----:|
| sovereign_ratings_history.xls | 7 columns | 983 rows | 193,024 bytes |

### sovereign_ratings_history.xls

#### Schema

* __Country__
* __Date__<br/>
	Date of ratings update.
* __Foreign currency rating, long-term__
* __Foreign currency rating, short-term__
* __Foreign currency rating, outlook/Watch__
* __Local currency rating, long-term__
* __Local currency rating, outlook/Watch__

#### Sample

| Country | Date | long-term | short-term | outlook/Watch | long-term | outlook/Watch |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|
| Abu Dhabi | 2 Jul 2007 | AA | F1+ | stable | AA | stable |