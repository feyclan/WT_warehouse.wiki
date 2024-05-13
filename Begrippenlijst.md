**Terminology**
* DB: Database. May be a relational database. May or may not be normalised.
* DWH: Data Warehouse. A data warehouse is a centralised repository for storing large volumes of structured, semi-structured, and unstructured data from various sources. It is designed to support reporting, analytics, and data visualisation. Data warehouses are typically used for historical analysis and decision-making processes. Its database structure is typically OLAP-style.
* OLAP: Online Analytical Processing: a form of database structuring that is less normalised than the typical RDB. It contains fewer tables with more columns which makes it better optimised for analysis (but less so for operations)
* OLTP: Online transactional proces: A database structure that is normalsied with many small tables. This reduces redundancy, storage space and makes it easy to update data. This makes it efficient for operations. However, it is poorly optimised for analytics.
* Power BI: Power Business Intelligence. A tool for analytics. Is sourced by a DWH or DM.
* DM: Data Mart. A specialised type of DW for a specified purpose. Typically has fewer sources. Could be sourced from a DWH (dependent), but could also be independent.
* DL: Data Lake. Unlike a DWH, which stores data that is processed and structured, a DL stores data in its original format until it is needed for analysis. A DWH typically involves ETL, whereas a DL typically involves ELT (Extract, Load & Transform).
* ERD: Entity Relationship Diagram
* Staging layer: A temporary storage area (a landing area) while ETL is performed. Could persistent or non-persistent:
    * Persistent: incoming source data is stored permanently or until explicitly deleted. 
    * Non-persistent: data is stored temporarily and is not retained beyond the duration of the ETL process. Once data is loaded into the target system or processed through the ETL pipeline, it is deleted or discarded from the staging area.
* Surrogate Key: A new PK in the DWH because the original PK from the source is not good enough. (the original PK could be a “natural Key”)
* Facts vs Dimension: A fact is "transactional". A Dimension is a context to a fact. A fact is at the centre of snowflake and star diagrams, surrounded by dimensions. It is the dimensions that may thus be hierarchical.
* Types of schemas: There are two main ways to structure DWHs:
    * Star schema: Non-hierarchical structure to represent dimensionality in DWH. Contains one single large table. This is typically NOT normalised.
    * Snowflake schema: Hierarchical structure to represent dimensionality in DHW. This is typically normalised. Typically has many subtables which use FKs to refer to parent tables. Think subclasses. 
* Raw, Silver vs Gold layer. Please add if you understand it better than yours truly.
    * Bronze: landing area. structure corresponds to souce. quick data catpure.  
    * Silver: matched, merged, conformored, augmented and cleansed. enterprise view. integrates multiple sources. "facilitates ML/data science". (Q: the star or snowflake schema exists in this layer, but not in the gold layer?)
    * Gold: project specific. de-normalised. read-optimised with fewer joins.
* Slowly changing dimension: How do we deal with dimension tables records that are changing over time? There are three basic models:
    * Type 1: Simply replace the data in the DB. Use an SQL Update command. This does not retain any history of the dimension, but it is very simple and useful if the goal is simply to correct errors.
    * Type 2: Does not change existing rows, but instead add a new row. This keeps all the history. To keep track of which is the current version, we add either one column with a boolean, or a two date-time columns which indicate when that row is in effect. NB: The new row will have a new surrogate key, even if the natural ID from an OLTP might be identical. distinct surrogate keys may thus refer to the same instance of a dimensions (e.g. individual people in a customer DB).
    * Type 3: Add a new column for the updated data. Only allows a limited number of updates, when the changes occur at the same time. Typically used for reorganisations. If you get 4 or 5 columns to indicate the changing history, it might be better to switch back to type 2 history tracking.
These may be used concurrently for differing types of history tracking.
* Change Data Capture. DB records have timestamps indicating when it was last changed. Use this to select the data for importing to the bronze (raw) layer of the DWH. In DB logs, a column with a date-time may be used.
* ETL: Extract, Transform & Load. A process used to extract data from various sources, transform it into a suitable format, and load it into the data warehouse. Extraction involves retrieval of data from different data sources. Transformation involves the cleaning, aggregation and conversion of data. Loading involves inserting the transformed data into the target system, e.g. a DWH. 
    * Initial ETL: one time (e.g. before launching the DWH)
    * Incremental ETL: Refreshing/updating new data with a certain frequency
* Incremental ETL is performed in the following order (dimension tables are updated BEFORE fact tables, but sometimes parallelisation may be possible):
    * Find the data with some sort of "Change Data Capture"
    * Add new rows to dimension tables.
    * Type 1 SCD changes. If this is an error change, you may want to make the change in multiple rows (due to type 2 SCD's) with the same natural key. 
    * Type 2 SCD changes. appending rows.
    * Fact tables. These should use surrogate keys, but if type 2 SCD is used, we need to use the transaction date-time to out find which version of a certain natural key need to be used. Again NB: distinct surrogate keys in a fact table may refer to different versions of the same instance (i.e. natural key in a dimension table).

![DWH Pipeline (2)](https://github.com/feyclan/WT_warehouse/assets/49649980/ce412803-bb2b-4f24-a1fe-e4fe25458103)


