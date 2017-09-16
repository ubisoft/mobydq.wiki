# Page Summary
* [Data Model](https://github.com/alexisrolland/data-quality/Concepts-&-Definitions#data-model)
* [Batch & Batch Owner](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#batch--batch-owner)
* [Data Source & Data Source Type](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#data-source--data-source-type)
* [Event & Event Type](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#event--event-type)
* [Indicator](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#indicator)
* [Session](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#session)

# Data Model
![Data model](https://github.com/alexisrolland/data-quality/blob/master/documentation/data_model.png)

# Batch & Batch Owner
A batch is used to group indicators which are executed on the same schedule.
* A batch is materialised by a unique identifier called `batch_id`.
* The ownership of a batch is indicated by its batch owner.
* **A batch owner can have only one running batch at a time.**
* Several batch owners can run batches in parallel.
* Within a batch, indicators are executed sequentially.
* If you need to run several indicators in parallel they should be configured with different batch owners.

## Batch
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>batch_id</td><td>Integer</td><td>Unique identifier of the batch, used as a primary key.</td></tr>
<tr><td>status_id</td><td>Integer</td><td>Foreign key of the status table, to indicate the current state of the batch.</td></tr>
<tr><td>batch_owner_id</td><td>Integer</td><td>Foreign key of the batch_owner table, to indicate to which batch owner belongs the batch.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## Batch Owner
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>batch_owner_id</td><td>Integer</td><td>Unique identifier of the batch owner, used as a primary key.</td></tr>
<tr><td>batch_owner</td><td>String</td><td>Name of the batch owner.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

# Data Source & Data Source Type
A data source is a system containing or exposing data and on which you wish to compute a data quality indicator.
* Supported types of data sources are: `Database`, `Api`, `File`
* Passwords are stored encrypted

## Data Source
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>data_source_id</td><td>Integer</td><td>Unique identifier of the data source, used as a primary key.</td></tr>
<tr><td>data_source</td><td>String</td><td>Name of the data source.</td></tr>
<tr><td>data_source_type_id</td><td>Integer</td><td>Foreign key of the data_source_type table, to indicate which type is the data source.</td></tr>
<tr><td>connexion_string</td><td>String</td><td>Connexion string used to connect to the data source when executing an indicator.</td></tr>
<tr><td>login</td><td>String</td><td>Login used to connect to the data source when executing an indicator.</td></tr>
<tr><td>password</td><td>String</td><td>Password used to connect to the data source when executing an indicator.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## Data Source Type
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>data_source_type_id</td><td>Integer</td><td>Unique identifier of the type of data source, used as a primary key.</td></tr>
<tr><td>data_source_type</td><td>String</td><td>Type of data source.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

# Event & Event Type
Events are records logged to track what is happening during the execution of an indicator.
* Supported types of events are: `session_start`, `session_stop`, `error`, `data_set`

## Event
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>event_id</td><td>Integer</td><td>Unique identifier of the event, used as a primary key.</td></tr>
<tr><td>event_type_id</td><td>Integer</td><td>Foreign key of the event_type table, to indicate which type is the event.</td></tr>
<tr><td>event_content</td><td>Json</td><td>Json object containing details about the event.</td></tr>
<tr><td>session_id</td><td>Integer</td><td>Foreign key of the session table, to indicate during which session the event was generated.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## Event Type
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>event_type_id</td><td>Integer</td><td>Unique identifier of the type of event, used as a primary key.</td></tr>
<tr><td>event_type</td><td>String</td><td>Type of event.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

# Indicator
A data quality indicator computes a data set on one or several data sources in order to evaluate the quality level of their data.
* Supported types of indicators are: `Completeness`, `Freshness`, `Latency`, `Validity`.
* An indicator can have only one running session at a time.
* The result of an indicator is data set stored in Json format in the event table column `event_content`.
* The event containing the data set is of type `data_set`.
* Supported types of alert operators are: `=`, `>`, `>=`, `<`, `<=`, `<>`

## Indicator
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>indicator_id</td><td>Integer</td><td>Unique identifier of the indicator, used as a primary key.</td></tr>
<tr><td>indicator</td><td>String</td><td>Name of indicator.</td></tr>
<tr><td>indicator_description</td><td>String</td><td>Description of indicator.</td></tr>
<tr><td>indicator_type_id</td><td>Integer</td><td>Foreign key of the indicator_type table, to indicate which type is the indicator.</td></tr>
<tr><td>batch_owner_id</td><td>Integer</td><td>Foreign key of the batch_owner table, to indicate to which batch owner belongs the indicator.</td></tr>
<tr><td>execution_order</td><td>Integer</td><td>Numeric value to indicate in which order the indicator should be executed within a batch.</td></tr>
<tr><td>alert_operator</td><td>String</td><td>Operator used to compare the result of the indicator with the alert threshold in order to trigger an alert.</td></tr>
<tr><td>alert_threshold</td><td>Float</td><td>Numeric value to used to evaluate the result of the indicator in order to determine if an alert must be sent.</td></tr>
<tr><td>alert_distribution_list</td><td>String</td><td>Comma separated list of e-mail addresses to which alerts must be sent.</td></tr>
<tr><td>flag_active</td><td>Boolean</td><td>Boolean value to indicate if indicator is active or inactive. Inactive indicators are not computed in a batch.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## Indicator Type
The type of indicator is used to determine which function of the framework should be used to evaluate the quality level of the data.
* The alert threshold has a different definition depending on the indicator type
* The list of indicator parameters can be different depending on the indicator type

<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>indicator_type_id</td><td>Integer</td><td>Unique identifier of the type of indicator, used as a primary key.</td></tr>
<tr><td>indicator_type</td><td>String</td><td>Type of indicator.</td></tr>
<tr><td>module</td><td>String</td><td>Module of the framework to be used to compute this indicator type.</td></tr>
<tr><td>function</td><td>String</td><td>Function of the module to be used to compute this indicator type.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

### Completeness
### Freshness
### Latency
### Validity

## Indicator Parameter

## Indicator Result

# Session
A session is an instance of an indicator which is generated when it is executed.
* A session is materialised by a unique identifier called `session_id`.
* The natural key of a session is the combination of an `indicator_id` and a `batch_id`.
* **An indicator can have only one running session at a time.**

## Session
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>session_id</td><td>Integer</td><td>Unique identifier of the session, used as a primary key.</td></tr>
<tr><td>status_id</td><td>Integer</td><td>Foreign key of the status table, to indicate the current state of the session.</td></tr>
<tr><td>batch_id</td><td>Integer</td><td>Foreign key of the batch table, to indicate during which batch the session was generated.</td></tr>
<tr><td>indicator_id</td><td>Integer</td><td>Foreign key of the indicator table, to indicate for which indicator the session was generated.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>