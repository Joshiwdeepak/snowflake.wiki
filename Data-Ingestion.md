There are many ways to ingest data in Snowflake. The data files can of many format eg: csv, parquet, json, etc 

External stage provides connectivity from Object stores to Snowflake 

Batch & Microbatches 
Data accumulates over time and then is loaded periodically 
Copy into commands requires a file formatter and can be used to load data to Snowflake 

Continuous 
Snowpipe is a serverless means to load data continuously into Snowflake 

Option 1: Point at an S3 bucket and a destination table in your warehouse at which point new data is automatically uploaded 
          S3 notification 
          Kafka or Firehose to drop to external S3 
          

Option 2: Programmatically using REST API 


