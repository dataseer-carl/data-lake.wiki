# OEC International Trade

[**DataLake repo**](https://github.com/dataseer-carl/data-lake/tree/master/OEC_Trade) | [**Trello board**](https://trello.com/b/eyTd2nvK/international-trade)

Trade data.

## Cases

| Use case | DS1 | EAD | AVDD | R | Unsupervised ML | Predictive Analytics |
|:---------|:---:|:-----------:|:----:|:-:|:---------------:|:--------------------:|
| Trade viz |  |  | x | x |  |  |

***

## [Files](https://github.com/dataseer-carl/data-lake/tree/master/OEC_Trade/Data)

| Filename | Columns | Rows | Size |
|:---------|--------:|-----:|-----:|
| raw_data scraped json from2010to2015 as of 20180123.csv | 13 columns | 163,726 rows | 12,538,034 bytes |
| raw_reference country as of 20180123.csv | 15 columns | 305 rows | 76,986 bytes |
| raw_reference product as of 20180123.csv | 11 columns | 1,028 rows | 146,055 bytes |

### [raw_data scraped json from2010to2015 as of 20180123.csv](https://github.com/dataseer-carl/data-lake/blob/master/OEC_Trade/Data/raw_data%20scraped%20json%20from2010to2015%20as%20of%2020180123.csv)

#### Schema

* __dest_id__
* __export_val__
* __import_val__
* __origin_id__
* __year__
* __export_val_growth_pct__
* __export_val_growth_pct_5__
* __export_val_growth_val__
* __export_val_growth_val_5__
* __import_val_growth_val__
* __import_val_growth_val_5__
* __import_val_growth_pct__
* __import_val_growth_pct_5__

#### Sample

| dest_id | export_val | import_val | origin_id | year | export_val_growth_pct | export_val_growth_pct_5 | export_val_growth_val | export_val_growth_val_5 | import_val_growth_val | import_val_growth_val_5 | import_val_growth_pct | import_val_growth_pct_5 |
|:-:|--:|--:|:--|:-:|--:|--:|--:|--:|--:|--:|--:|--:|
| afdza | 3401888 | 0 | afago | 2010 | 81.9992 | 1.52361 | 3360901 | 3368652 | 0 | 0 | NA | NA |

### [raw_reference country as of 20180123.csv](https://github.com/dataseer-carl/data-lake/blob/master/OEC_Trade/Data/raw_reference%20country%20as%20of%2020180123.csv)

#### Schema

* __color__
* __display_id__
* __icon__
* __id__
* __image__
* __image_author__
* __image_link__
* __name__
* __palette__
* __borders_land__
* __comtrade_name__
* __id_2char__
* __id_num__
* __weight__
* __borders_maritime__

#### Sample

| color | display_id | icon | id | image | image_author | image_link | name | palette | borders_land | comtrade_name | id_2char | id_num | weight | borders_maritime |
|:-:|:-:|:--|:--|:--|:--|:--|:--|:--|:--|:--|:-:|:-:|--:|:--|
| #ffc41c | ago | /static/img/icons/country/country_afago. | afago | /static/img/headers/country/afago.jpg | kaysha | https://flic.kr/p/kPLXP | Angola | ["#833510","#fef8da","#e3b782"] | ['afcod', 'afcog', 'afnam', 'afzmb'] | Angola | ao | 24 | 34156227207 | NA |

### [raw_reference product as of 20180123.csv](https://github.com/dataseer-carl/data-lake/blob/master/OEC_Trade/Data/raw_reference%20product%20as%20of%2020180123.csv)

#### Schema

* __color__
* __display_id__
* __icon__
* __id__
* __image__
* __keywords__
* __name__
* __conversion__
* __pini__
* __pini_class__
* __weight__

#### Sample

| color | display_id | icon | id | image | keywords | name | conversion | pini | pini_class | weight |
|:-:|:-:|:--|:-:|:--|:--|:--|:-:|--:|:-:|--:|
| #17BCEF | 5722 | /static/img/icons/sitc/sitc_10.png | 105722 | NA | fuses, caps, igniters, detonators | Initiating Devices | 3603 | 42.1771 | 3 | 1427330032 |
