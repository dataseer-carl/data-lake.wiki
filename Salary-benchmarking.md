# HR Employee Attrition

## Salary benchmarking

[**Trello**](https://trello.com/c/ZhfcHWb6/6-salary-benchmarking) | GitHub repo

### Predictive Analytics

The core question that this exercise attempts to answer is: given a person's qualifications and achievements, how much should their salary be?

#### Data

Note however that only employees who have remained with the company should be used in modelling since these are employees for whom we have no reason to believe inadequacy of their salary.

#### Response

Given the lack of documentation on the dataset, the specific column to use as response is still unclear:

* **Hourly Rate**
* **Daily Rate**
* **Monthly Rate**
* **Monthly Income**

#### Features

Qualifications and achievement that would serve as criteria for determining salary are taken from the following columns:

* **Department**
* **Job Level**
* **Education Field**
* **Job Role**
* **Education**
* **Age**
* **Gender**
* **Marital Status**
* **Distance From Home**
* **Num Companies Worked**
* **Total Working Years**
* **Years At Company**
* **Training Times Last Year**
* **Performance Rating**
* **Years In Current Role**
* **Years Since Last Promotion**

Whether or not the following columns can be used as features remain to be seen:

* **Business Travel**
* **Stock Option Level**

Note that some feature engineering might be required, such as:
* Disparity between **Job Role** and **Education Field**
* Difference between **Education** and **Job Level**
* Average Tenure per Companu

#### Use cases

It is not practical to split the data for this use case into train and test sets.  Therefore, these use cases is great as a workshop task for Day 1 of Predictive Analytics and AI for Business.

##### Salary benchmarking

A predictive model that can say what the expected salary level is given a particular set of qualifications and achievements of a candidate.

This predictive model can be used as basis for defining rules governing compensation; e.g. offers and raises.

In addition, by computing for the benchmark salary level of separated employees, some insight on the reasons for leaving can be made.

##### Employee premiums and discounts

Having a benchmark salary level given an employee's qualifications and achievements allows the computation of their employee premium or discount.

This premium or discount can also be used as an additional feature in [predicting employee retention](https://github.com/dataseer-carl/data-lake/wiki/Employee-retention-prediction).

It can also be used in [profiling employees](https://github.com/dataseer-carl/data-lake/wiki/Employee-satisfaction-survey-and-performance-rating-report) by using **performance rating** to justify the premiums.