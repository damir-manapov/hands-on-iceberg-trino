# hands-on-iceberg-trino

* Change compression codec for table with data that in use
* Change compression level for table with data that in use
* Join iceberg tables with postgres tables
* Load data on fly temporarly to make some queries
* Upsert
* Join tables with temp ones loaded on fly

## Questions
* How does null values affects select query wuth where on column with such values? In case we want to take all the records by single value or batch of values
  * Compare select by one value on column without null, with small amount of nulls, with huge amount of nulls
  * Compare select by thousand values on column without null, with small amount of nulls, with huge amount of nulls
