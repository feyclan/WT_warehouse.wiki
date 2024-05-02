**Terminology**
* DWH: Data Warehouse. A data warehouse is a centralised repository for storing large volumes of structured, semi-structured, and unstructured data from various sources. It is designed to support reporting, analytics, and data visualisation. Data warehouses are typically used for historical analysis and decision-making processes.
* ETL: Extract, Transform & Load. A process used to extract data from various sources, transform it into a suitable format, and load it into the data warehouse. Extraction involves retrieval of data from different data sources. Transformation involves the cleaning, aggregation and conversion of data. Loading involves inserting the transformed data into the target system, e.g. a DWH.
    * Initial ETL: one time (e.g. before launching the DWH)
    * Incremental ETL: Refreshing/updating new data with a certain frequency
* DB: Database. May be a relational database. May or may not be normalised.
* Power BI: Power Business Intelligence. A tool for analytics. Is sourced by a DWH or DM.
* DM: Data Mart. A specialised type of DW for a specified purpose. Typically has fewer sources. Could be sourced from a DWH (dependent), but could also be independent.
* DL: Data Lake. Unlike a DWH, which stores data that is processed and structured, a DL stores data in its original format until it is needed for analysis. A DWH typically involves ETL, whereas a DL typically involves ELT (Extract, Load & Transform).
* OLAP: Online Analytical Processing. Is built AFTER the DWH
* ERD: Entity Relationship Diagram
* Types of schemes: There are two main ways to structure dimensional data. (Q: is it really true this only applies to dimensional data, or does it also apply to facts?)
    * Star schema: Non-hierarchical structure to represent dimensionality in DWH. Contains one single large table. This is typically NOT normalised.
    * Snowflake schema: Hierarchical structure to represent dimensionality in DHW. This is typically normalised. Typically has many subtables which use FKs to refer to parent tables. Think subclasses. 
* Staging layer: A temporary storage area (a landing area) while ETL is performed. Could persistent or non-persistent:
    * Persistent: incoming source data is stored permanently or until explicitly deleted. 
    * Non-persistent: data is stored temporarily and is not retained beyond the duration of the ETL process. Once data is loaded into the target system or processed through the ETL pipeline, it is deleted or discarded from the staging area.
* ODB: Operational Database: what is accessed by the back-end. Typically is a source for the DWH.
* OLTP: Operational Transactional Database. A type of ODB.
* Surrogate Key: A new PK in the DWH because the original PK from the source is not good enough. (the original PK could be a “natural Key”)
* Facts vs Dimension: to be understood. 

![DWH Pipeline (1)](https://github.com/feyclan/WT_warehouse/assets/49649980/77958eaa-bcc5-4009-85b8-a1e12baf5129)

