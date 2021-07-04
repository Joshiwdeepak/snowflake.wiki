## Data Modelling 

This process helps in logically defining the business questions and is key for build a good analytics data platform. One has to keep a good insight into granularity of the data and how various tables could be joined to answer business problems. Unlike OLTP data models, analytics models are denormalized for read only like of queries but still follow relational constructs. A poorly designed data model could impact in enforcing data integrity rules and also impact performance.  



1. **Snowflake is a ANSI SQL compliant relational database platform and data modeling is very important. For analytic use cases, either Star schema or Snowflake schema normalized structure is preferred** Please remember the following while creating structures on Snowflake or any relational database 
   * All columns that have metrics should be numeric so data can be summarized. 
   * While snowflake does not enforce referential integrity, it is a best practice to add primary key and foreign key on the table. 
         Primary key uniquely identifies each row on the table
         Foreign key links the table to other table. 
   * Antipattern - Not a good practice to create table with Sparse data in columns. For example, having a table with 500 columns and depending on values in one column, we decide which columns have data. This type of "unnormalized" data will be NON performant  
   * Antipattern - Don't use case statement or scalar functions in join conditions
   * **Data Modelling is important** -  [Example Datamodel]![](https://github.nwie.net/Nationwide/snowflake/blob/master/DataModel.JPG)
2. It is recommended that tables have cluster key defined which will be used for data pruning. Candidate columns are generally dates.  
3. It is recommended that we don’t have NULLs in the data. Please provide default values instead, so joins are efficient.  
4. When loading the data, please have files that are 10-100MB in size. Compress the data before loading if possible.
 
6. Data type 
Snowflake also has introduced a VARIANT data type for semi-structured data storage (AVRO, JSON, XML, Parquet, and others).

7. String data types are converted to Varchar (MAX) 

### More details
•	Denormalization
•	Surrogate keys
•	Indexing
•	Partitioning
•	Views
•	Dimensionality
 
Class word standard 
| Data Types | Description |
| --- | ----------- |
|Numeric Data Types	|NUMBER	|Default precision and scale are (38,0).
|Numeric Data Types	|DECIMAL |	Synonymous with NUMBER.
|Numeric Data Types	|NUMERIC |	Synonymous with NUMBER.
|Numeric Data Types	|INT, INTEGER, BIGINT, SMALLINT|	Synonymous with NUMBER except precision and scale cannot be specified.
|Numeric Data Types	|FLOAT, FLOAT4, FLOAT8 [1]	
|Numeric Data Types	|DOUBLE [1]	|Synonymous with FLOAT.
|Numeric Data Types	|DOUBLE PRECISION [1]	|Synonymous with FLOAT.
|Numeric Data Types	|REAL [1]	|Synonymous with FLOAT.
|String & Binary Data Types	|VARCHAR	|Default (and maximum) is 16,777,216 bytes.
|String & Binary Data Types	|CHAR, CHARACTER	|Synonymous with VARCHAR except default length is VARCHAR(1).
|String & Binary Data Types	|STRING	|Synonymous with VARCHAR.
|String & Binary Data Types	|TEXT	|Synonymous with VARCHAR.
|String & Binary Data Types	|BINARY	
|String & Binary Data Types	|VARBINARY|	Synonymous with BINARY.
|Logical Data Types	|BOOLEAN	|Currently only supported for accounts provisioned after January 25, 2016.
|Date & Time Data Types	|DATE	|
|Date & Time Data Types	|DATETIME|	Alias for TIMESTAMP_NTZ
|Date & Time Data Types	|TIME	|
|Date & Time Data Types	|TIMESTAMP|	Alias for one of the TIMESTAMP variations (TIMESTAMP_NTZ by default).
|Date & Time Data Types	|TIMESTAMP_LTZ|	TIMESTAMP with local time zone; time zone, if provided, is not stored.
|Date & Time Data Types	|TIMESTAMP_NTZ|	TIMESTAMP with no time zone; time zone, if provided, is not stored.
|Date & Time Data Types	|TIMESTAMP_TZ	| TIMESTAMP with time zone.
|Semi-structured Data Types	|VARIANT	
|Semi-structured Data Types	|OBJECT	
|Semi-structured Data Types	|ARRAY	
|Geospatial Data Types	|GEOGRAPHY	

Surrogate keys can be created in Snowflake using sequence 
create or replace sequence demo_db.public.sales_sequence start = 1 increment = 1;
create or replace table demo_db.public.sales_consumption(
  tx_key number  default demo_db.public.sales_sequence.nextval,
  product_id int ,
  product_desc varchar(),
  category varchar(10),
  segment varchar(20),
  manufacture varchar(50),
  purchase_date date,
  zip varchar(),
  units int,
  revenue decimal(10,2)
);
