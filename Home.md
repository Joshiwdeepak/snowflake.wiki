# Welcome to the Snowflake wiki!

_**Snowflake**_ is a cloud-based data storage and analytics platform. It can be described as “data warehouse-as-a-service”. Nationwide can use Snowflake to store and analyze data in a cloud-based environment.

Snowflake is **the** approved standard for Analytic Data Stores, such as data warehouses or data marts. It features low cost, usage or consumption based pricing. Deployed on AWS, the solution is scalable with unlimited storage and compute. Compute automatically suspends and we only pay when the processing occurs. 

### Considering Snowflake? 
Snowflake is positioned as a platform for “Online Analytical Processing (OLAP)”, rather than “Online Transaction Processing (OLTP)”.  The technology is designed for responding to queries that access large volume of data and perform analytical functions instead of returning a few rows of data typical in operational/transactional use cases.  The structure of the data within an OLAP data store is likely in a star schema or hybrid model, rather than being strict 3rd normal form.

## Other Characteristics of workloads that are considered to be good candidates
* Snowflake should NOT be the home for your raw data.  It is not for “staging”
* Snowflake should NOT be the home for intermediate stages of data in ETL.  It is not for your “work DB”.
* Snowflake should be the home for your curated data.
* Data is intended for Reporting and Analytics.  Key consumption from Business Intelligence tools like Tableau, Microstrategy and BusinessObjects.  


