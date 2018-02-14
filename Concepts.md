# Data Model
![Data model](https://github.com/alexisrolland/data-quality/blob/master/doc/data_model.png)

# Indicator
A data quality indicator computes a data set on one or several data sources in order to evaluate the quality level of the data. 

**Table:** `indicator`<br/>
**SQLAlchemy Class:** `ModelIndicator`

<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>indicator_id</td><td>id</td><td>Integer</td><td>Unique identifier of the indicator, used as a primary key.</td></tr>
<tr><td>indicator</td><td>name</td><td>Text</td><td>Name of the indicator.</td></tr>
<tr><td>indicator_description</td><td>description</td><td>Text</td><td>Description of the indicator.</td></tr>
<tr><td>indicator_type_id</td><td>indicatorTypeId</td><td>Integer</td><td>Foreign key of the indicator_type table, to indicate which type is the indicator.</td></tr>
<tr><td>batch_owner_id</td><td>batchOwnerId</td><td>Integer</td><td>Foreign key of the batch_owner table, to indicate to which batch owner belongs the indicator.</td></tr>
<tr><td>execution_order</td><td>executionOrder</td><td>Integer</td><td>Numeric value to indicate in which order the indicator should be executed within a batch.</td></tr>
<tr><td>flag_active</td><td>active</td><td>Boolean</td><td>Boolean value to indicate if the indicator is active (1) or inactive (0). Inactive indicators are not computed when a batch is executed.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>updated_date</td><td>updatedDate</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

# Indicator Type
The type of indicator is used to determine which function of the framework should be used to evaluate the quality level of the data. Supported types of indicators are:
* [Completeness](https://github.com/alexisrolland/data-quality/wiki/Concepts#completeness)
* [Freshness](https://github.com/alexisrolland/data-quality/wiki/Concepts#freshness)
* [Latency](https://github.com/alexisrolland/data-quality/wiki/Concepts#latency)
* [Validity](https://github.com/alexisrolland/data-quality/wiki/Concepts#validity)

**Table:** `indicator_type`<br/>
**SQLAlchemy Class:** `ModelIndicatorType`
<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>indicator_type_id</td><td>id</td><td>Integer</td><td>Unique identifier of the type of indicator, used as a primary key.</td></tr>
<tr><td>indicator_type</td><td>name</td><td>Text</td><td>Type of indicator.</td></tr>
<tr><td>module</td><td>module</td><td>Text</td><td>Module of the framework to be used to compute this indicator type.</td></tr>
<tr><td>function</td><td>function</td><td>Text</td><td>Function of the module to be used to compute this indicator type.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>updated_date</td><td>updatedDate</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## List of values
<table><tr><th>id</th><th>name</th><th>module</th><th>function</th></tr>
<tr><td>1</td><td>Completeness</td><td>completeness</td><td>evaluate_completeness</td></tr>
<tr><td>2</td><td>Freshness</td><td>timeliness</td><td>evaluate_freshness</td></tr>
<tr><td>3</td><td>Latency</td><td>timeliness</td><td>evaluate_latency</td></tr>
<tr><td>4</td><td>Validity</td><td>validity</td><td>evaluate_validity</td></tr>
</table>

## Completeness
A completeness indicator connects to two different data sources, a **source** and a **target**. It computes a data set on each of the data sources and compares their results. For each measure of each record in both data sets, the framework computes the **difference in percentage** as follow:

`(Measure from target request - Measure from source request) / Measure from source request`.

It compares the difference with the alert operator and alert threshold parameters defined for the indicator and triggers an alert if the condition is met. The comparison is done in **absolute value**.

**Example:**
To be documented

## Freshness
A freshness indicator connects to one single **target** data source. It computes its last updated timestamp and compares it to the current timestamp. For each record in the data set, the framework computes the **difference in minutes** as follow:

`Current Timestamp - Last updated timestamp from target request`. 

It compares the difference with the alert operator and alert threshold parameters defined for the indicator and triggers an alert if the condition is met. The measure parameter must be set to `last_update`.

**Example:**
To be documented

## Latency
A latency indicator connects to two different data sources, a**source** and a **target**. It computes the last updated timestamp on each of them and compares the results. For each record in both data sets, the framework computes the **difference in minutes** as follow:

`Last updated timestamp from source request - Last updated timestamp from target request`.

It compares the difference with the alert operator and alert threshold parameters defined for the indicator and triggers an alert if the condition is met. The measure parameter should be set to `last_update`.

**Example:**
To be documented

## Validity
A validity indicator connects to one single **target** data source and computes a data set on it. For each measure of each record, it compares the result with the alert operator and alert threshold parameters defined for the indicator and triggers an alert if the condition is met.

**Example:**
To be documented

# Indicator Parameter
Parameters used to compute an indicator.

**Table:** `indicator_parameter` <br/>
**SQLAlchemy Class:** `ModelIndicatorParameter`

<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>indicator_parameter_id</td><td>id</td><td>Integer</td><td>Unique identifier of the indicator parameter, used as a primary key.</td></tr>
<tr><td>indicator_parameter_type_id</td><td>parameterTypeId</td><td>Integer</td><td>Type of indicator parameter.</td></tr>
<tr><td>indicator_parameter_value</td><td>value</td><td>Text</td><td>Indicator parameter value.</td></tr>
<tr><td>indicator_id</td><td>indicatorId</td><td>Integer</td><td>Foreign key of the indicator table, to indicate to which indicator belongs the parameter.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>updated_date</td><td>updatedDate</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

# Indicator Parameter Type
Possible types of parameters used to compute an indicator.

**Table:** `indicator_parameter_type` <br/>
**SQLAlchemy Class:** `ModelIndicatorParameterType`

<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>indicator_parameter_type_id</td><td>id</td><td>Integer</td><td>Unique identifier of the indicator parameter type, used as a primary key.</td></tr>
<tr><td>indicator_parameter_type</td><td>name</td><td>Text</td><td>Type of indicator parameter.</td></tr>
<tr><td>indicator_parameter_type_description</td><td>description</td><td>Text</td><td>Description of the parameter type.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>updated_date</td><td>updatedDate</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## List of Values
<table><tr><th>id</th><th>name</th><th>description</th></tr>
<tr><td>1</td><td>Alert operator</td><td>Operator used to compare the result of the indicator with the alert threshold.</td></tr>
<tr><td>2</td><td>Alert threshold</td><td>Numeric value used to evaluate the records in the result set of the indicator and determine if an alert must be sent.</td></tr>
<tr><td>3</td><td>Measure</td><td>Python list of values to indicate measures names in the result set of the indicator.</td></tr>
<tr><td>4</td><td>Dimension</td><td>Python list of values to indicate dimensions names in the result set of the indicator.</td></tr>
<tr><td>5</td><td>Target</td><td>Name of the data source on which to evaluate the quality level of the data.</td></tr>
<tr><td>6</td><td>Target request</td><td>SQL query used to compute the result set of the indicator on the target data source.</td></tr>
<tr><td>7</td><td>Source</td><td>Name of the data source which serves as a reference to evaluate the quality level of the data.</td></tr>
<tr><td>8</td><td>Source request</td><td>SQL query used to compute the result set of the indicator on the source data source.</td></tr>
<tr><td>9</td><td>Distribution list</td><td>Python list of e-mail addresses to which alerts must be sent.</td></tr>
</table>

## Matrix of Indicator Types and Parameter Types
<table><tr><th>Id</th><th>Parameter Type</th><th>Completeness</th><th>Freshness</th><th>Latency</th><th>Validity</th></tr>
<tr><td>1</td><td>Alert operator</td><td>Mandatory</td><td>Mandatory</td><td>Mandatory</td><td>Mandatory</td></tr>
<tr><td>2</td><td>Alert threshold</td><td>Mandatory</td><td>Mandatory</td><td>Mandatory</td><td>Mandatory</td></tr>
<tr><td>3</td><td>Measure</td><td>Mandatory</td><td>Mandatory</td><td>Mandatory</td><td>Mandatory</td></tr>
<tr><td>4</td><td>Dimension</td><td>Optional</td><td>Optional</td><td>Optional</td><td>Optional</td></tr>
<tr><td>5</td><td>Target</td><td>Mandatory</td><td>Mandatory</td><td>Mandatory</td><td>Mandatory</td></tr>
<tr><td>6</td><td>Target request</td><td>Mandatory</td><td>Mandatory</td><td>Mandatory</td><td>Mandatory</td></tr>
<tr><td>7</td><td>Source</td><td>Mandatory</td><td>N/A</td><td>Mandatory</td><td>N/A</td></tr>
<tr><td>8</td><td>Source request</td><td>Mandatory</td><td>N/A</td><td>Mandatory</td><td>N/A</td></tr>
<tr><td>9</td><td>Dimension</td><td>Optional</td><td>Optional</td><td>Optional</td><td>Optional</td></tr>
</table>

# Indicator Result
Aggregate table used to store the summary of an indicator results. This can be used in particular to facilitate high level reporting on quality level objectives.

**Table:** `indicator_result`<br/>
**SQLAlchemy Class:** `ModelIndicatorResult`
<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>indicator_result_id</td><td>id</td><td>Integer</td><td>Unique identifier of the indicator result, used as a primary key.</td></tr>
<tr><td>indicator_id</td><td>indicatorId</td><td>Integer</td><td>Foreign key of the indicator table, to indicate to which indicator belongs the result.</td></tr>
<tr><td>session_id</td><td>sessionId</td><td>Integer</td><td>Foreign key of the session table, to indicate in which session the result was computed.</td></tr>
<tr><td>alert_operator</td><td>alertOperator</td><td>Text</td><td>Operator used to compare the result of the indicator with the alert threshold in at the time when the indicator was computed.</td></tr>
<tr><td>alert_threshold</td><td>alertThreshold</td><td>Real</td><td>Numeric value used to evaluate the result of the indicator at the time when the indicator was computed.</td></tr>
<tr><td>nb_records</td><td>nbRecords</td><td>Integer</td><td>Number of records in the result data set of the indicator.</td></tr>
<tr><td>nb_records_alert</td><td>nbRecordsAlert</td><td>Integer</td><td>Number of records which triggered an alert in the result data set of the indicator.</td></tr>
<tr><td>nb_records_no_alert</td><td>nbRecordsNoAlert</td><td>Integer</td><td>Number of records which did not trigger an alert in the result data set of the indicator.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
</table>

# Data Source
A data source is a system containing or exposing data and on which you wish to compute a data quality indicator.

**Table:** `data_source`<br/>
**SQLAlchemy Class:** `ModelDataSource`

<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>data_source_id</td><td>id</td><td>Integer</td><td>Unique identifier of the data source, used as a primary key.</td></tr>
<tr><td>data_source</td><td>name</td><td>Text</td><td>Name of the data source.</td></tr>
<tr><td>data_source_type_id</td><td>dataSourceTypeId</td><td>Integer</td><td>Foreign key of the data_source_type table, to indicate which type is the data source.</td></tr>
<tr><td>connection_string</td><td>connectionString</td><td>Text</td><td>Connection string used to connect to the data source when executing an indicator.</td></tr>
<tr><td>login</td><td>login</td><td>Text</td><td>Login used to connect to the data source when executing an indicator.</td></tr>
<tr><td>password</td><td>password</td><td>Text</td><td>Password used to connect to the data source when executing an indicator.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>updated_date</td><td>updatedDate</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

# Data Source Type
List of values to define the type of a data source.

**Table:** `data_source_type`<br/>
**SQLAlchemy Class:** `ModelDataSourceType`

<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>data_source_type_id</td><td>id</td><td>Integer</td><td>Unique identifier of the type of data source, used as a primary key.</td></tr>
<tr><td>data_source_type</td><td>name</td><td>Text</td><td>Type of data source.</td></tr>
<tr><td>data_source_parent_type</td><td>parentType</td><td>Text</td><td>Parent type of data source.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>updated_date</td><td>updatedDate</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## List of values
<table><tr><th>id</th><th>name</th><th>parentType</th></tr>
<tr><td>1</td><td>Hive</td><td>Database</td></tr>
<tr><td>2</td><td>Impala</td><td>Database</td></tr>
<tr><td>3</td><td>Microsoft SQL Server</td><td>Database</td></tr>
<tr><td>4</td><td>MySQL</td><td>Database</td></tr>
<tr><td>5</td><td>PostgreSQL</td><td>Database</td></tr>
<tr><td>6</td><td>SQLite</td><td>Database</td></tr>
<tr><td>7</td><td>Teradata</td><td>Database</td></tr>
<tr><td>8</td><td>CSV File</td><td>File</td></tr>
<tr><td>9</td><td>Excel File</td><td>File</td></tr>
<tr><td>10</td><td>RESTful API</td><td>API</td></tr>
</table>

## Database
Data sources of type database include traditional database engines such as Microsoft SQL Server, MySQL, Oracle, Teradata, etc... Source and target requests use the SQL language corresponding to the database engine of the data source (Transact-SQL for Microsoft SQL Server, PL/SQL for Oracle databases, etc...).

Example of Source or Target Request:
```sql
select day, country, sum(quantity), sum(amount)
from sales
where day >= current_date-15
and day < current_date
group by day, country
```

## API
**This is yet to be implemented.**

For RESTful API data sources. Source and target requests use a custom JSON object which provides the parameters used to call the API endpoint and manipulate the response object.

Example of Source or Target Request:
```json
{
    "host": "some-server.org",
    "path": "/api/endpoints/sales?day=2017-01-01",
    "dimensions": ["day", "country"],
    "measures": ["quantity", "amount"]
}
```

## File
**This is yet to be implemented.**

For file data sources. Source and target requests use a custom JSON object which provides the parameters used to read the file and manipulate its content. Supported file types are the ones supported by `pandas` python library (csv, excel, json...).

Example of Source or Target Request:
```json
{
    "path": "/home/folder/sales.csv",
    "dimensions": ["day", "country"],
    "measures": ["quantity", "amount"]
}
```

# Batch
A batch is a record of the execution of group of indicators.

**Table:** `batch`<br/>
**SQLAlchemy Class:** `ModelBatch`

<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>batch_id</td><td>id</td><td>Integer</td><td>Unique identifier of the batch, used as a primary key.</td></tr>
<tr><td>status_id</td><td>statusId</td><td>Integer</td><td>Foreign key of the status table, to indicate the current state of the batch.</td></tr>
<tr><td>batch_owner_id</td><td>batchOwnerId</td><td>Integer</td><td>Foreign key of the batch_owner table, to indicate to which batch owner belongs the batch.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>updated_date</td><td>updatedDate</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

# Batch Owner
A batch owner is used to group indicators to be executed in the same batch.

**Table:** `batch_owner` <br/>
**SQLAlchemy Class:** `ModelBatchOwner`

<table><tr><th>Column Table</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>batch_owner_id</td><td>id</td><td>Integer</td><td>Unique identifier of the batch owner, used as a primary key.</td></tr>
<tr><td>batch_owner</td><td>name</td><td>Text</td><td>Name of the batch owner.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>updated_date</td><td>updatedDate</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

# Session
A session is a record of the execution of an indicators.

**Table:** `session`<br/>
**SQLAlchemy Class:** `ModelSession`

<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>session_id</td><td>id</td><td>Integer</td><td>Unique identifier of the session, used as a primary key.</td></tr>
<tr><td>status_id</td><td>statusId</td><td>Integer</td><td>Foreign key of the status table, to indicate the current state of the session.</td></tr>
<tr><td>batch_id</td><td>batchId</td><td>Integer</td><td>Foreign key of the batch table, to indicate during which batch the session was generated.</td></tr>
<tr><td>indicator_id</td><td>indicatorId</td><td>Integer</td><td>Foreign key of the indicator table, to indicate for which indicator the session was generated.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>updated_date</td><td>updatedDate</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

# Event
Records logged about events which happened during the execution of an indicator.

**Table:** `event`<br/>
**SQLAlchemy Class:** `ModelEvent`

<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>event_id</td><td>id</td><td>Integer</td><td>Unique identifier of the event, used as a primary key.</td></tr>
<tr><td>event_type_id</td><td>eventTypeId</td><td>Integer</td><td>Foreign key of the event_type table, to indicate which type is the event.</td></tr>
<tr><td>content</td><td>content</td><td>Json</td><td>Json object containing details about the event. **Not used**</td></tr>
<tr><td>session_id</td><td>sessionId</td><td>Integer</td><td>Foreign key of the session table, to indicate during which session the event was generated.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
</table>

# Event Type
Possible types of events which can be logged during the execution of an indicator.

**Table:** `event_type`<br/>
**SQLAlchemy Class:** `ModelEventType`

<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>event_type_id</td><td>id</td><td>Integer</td><td>Unique identifier of the type of event, used as a primary key.</td></tr>
<tr><td>event_type</td><td>name</td><td>Text</td><td>Type of event.</td></tr>
<tr><td>created_date</td><td>createdDate</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>updated_date</td><td>updatedDate</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## List of values
<table><tr><th>id</th><th>name</th></tr>
<tr><td>1</td><td>Start</td></tr>
<tr><td>2</td><td>Stop</td></tr>
<tr><td>3</td><td>Error</td></tr>
</table>

# Status
List of values used for both batch and session to indicate their current status.

**Table:** `status`<br/>
**SQLAlchemy Class:** `ModelStatus`

<table><tr><th>Table Column</th><th>Class Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>status_id</td><td>id</td><td>Integer</td><td>Unique identifier of the status, used as a primary key.</td></tr>
<tr><td>status</td><td>name</td><td>Text</td><td>Status.</td></tr>
<tr><td>created_date</td><td>createDate</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>updated_date</td><td>updatedDate</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## List of values
<table><tr><th>id</th><th>name</th></tr>
<tr><td>1</td><td>Running</td></tr>
<tr><td>2</td><td>Succeeded</td></tr>
<tr><td>3</td><td>Failed</td></tr>
</table>