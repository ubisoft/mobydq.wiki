# Page Summary
* [Data Model](https://github.com/alexisrolland/data-quality/Concepts-&-Definitions#data-model)
* [Batch & Batch Owner](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#batch--batch-owner)
* [Data Source & Data Source Type](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#data-source--data-source-type)
* [Event & Event Type](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#event--event-type)
* [Indicator & Indicator Type](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#indicator--indicator-type)
* [Session](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#session)
* [Status](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#status)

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
<tr><td>last_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## Batch Owner
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>batch_owner_id</td><td>Integer</td><td>Unique identifier of the batch owner, used as a primary key.</td></tr>
<tr><td>batch_owner</td><td>Text</td><td>Name of the batch owner.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>last_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

# Data Source & Data Source Type
A data source is a system containing or exposing data and on which you wish to compute a data quality indicator.
* Supported types of data sources are: `Database`, `Api`, `File`
* Passwords are stored encrypted

## Data Source
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>data_source_id</td><td>Integer</td><td>Unique identifier of the data source, used as a primary key.</td></tr>
<tr><td>data_source</td><td>Text</td><td>Name of the data source.</td></tr>
<tr><td>data_source_type_id</td><td>Integer</td><td>Foreign key of the data_source_type table, to indicate which type is the data source.</td></tr>
<tr><td>connection_string</td><td>Text</td><td>Connection string used to connect to the data source when executing an indicator.</td></tr>
<tr><td>login</td><td>Text</td><td>Login used to connect to the data source when executing an indicator.</td></tr>
<tr><td>password</td><td>Text</td><td>Password used to connect to the data source when executing an indicator.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>last_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## Data Source Type
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>data_source_type_id</td><td>Integer</td><td>Unique identifier of the type of data source, used as a primary key.</td></tr>
<tr><td>data_source_type</td><td>Text</td><td>Type of data source.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>last_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

### List of values
<table><tr><th>data_source_type_id</th><th>data_source_type</th></tr>
<tr><td>1</td><td>Database</td></tr>
<tr><td>2</td><td>Api</td></tr>
<tr><td>3</td><td>File</td></tr>
</table>

# Event & Event Type
Events are records logged into the event table to track what is happening during the execution of an indicator.
* Supported types of events are: `Start`, `Stop`, `Error`, `Dataset`

## Event
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>event_id</td><td>Integer</td><td>Unique identifier of the event, used as a primary key.</td></tr>
<tr><td>event_type_id</td><td>Integer</td><td>Foreign key of the event_type table, to indicate which type is the event.</td></tr>
<tr><td>event_content</td><td>Json</td><td>Json object containing details about the event.</td></tr>
<tr><td>session_id</td><td>Integer</td><td>Foreign key of the session table, to indicate during which session the event was generated.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>last_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## Event Type
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>event_type_id</td><td>Integer</td><td>Unique identifier of the type of event, used as a primary key.</td></tr>
<tr><td>event_type</td><td>Text</td><td>Type of event.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>last_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

### List of values
<table><tr><th>event_type_id</th><th>event_type</th></tr>
<tr><td>1</td><td>batchStart</td></tr>
<tr><td>2</td><td>batchStop</td></tr>
<tr><td>3</td><td>sessionStart</td></tr>
<tr><td>4</td><td>sessionStop</td></tr>
<tr><td>5</td><td>Error</td></tr>
<tr><td>6</td><td>Dataset</td></tr>
</table>

# Indicator & Indicator Type
A data quality indicator computes a data set on one or several data sources in order to evaluate the quality level of the data.
* Supported types of indicators are: `Completeness`, `Freshness`, `Latency`, `Validity`.
* The result of an indicator is a data set stored in Json format in the event table column `event_content`.
* The event containing the data set is of type `Dataset`.
* Supported types of operators to trigger alerts are: `=`, `>`, `>=`, `<`, `<=`, `<>`

## Indicator
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>indicator_id</td><td>Integer</td><td>Unique identifier of the indicator, used as a primary key.</td></tr>
<tr><td>indicator</td><td>Text</td><td>Name of the indicator.</td></tr>
<tr><td>indicator_description</td><td>Text</td><td>Description of the indicator.</td></tr>
<tr><td>indicator_type_id</td><td>Integer</td><td>Foreign key of the indicator_type table, to indicate which type is the indicator.</td></tr>
<tr><td>batch_owner_id</td><td>Integer</td><td>Foreign key of the batch_owner table, to indicate to which batch owner belongs the indicator.</td></tr>
<tr><td>execution_order</td><td>Integer</td><td>Numeric value to indicate in which order the indicator should be executed within a batch.</td></tr>
<tr><td>alert_operator</td><td>Text</td><td>Operator used to compare the result of the indicator with the alert threshold in order to trigger an alert.</td></tr>
<tr><td>alert_threshold</td><td>Real</td><td>Numeric value used to evaluate the result of the indicator in order to determine if an alert must be sent.</td></tr>
<tr><td>alert_distribution_list</td><td>Text</td><td>Comma separated list of e-mail addresses to which alerts must be sent.</td></tr>
<tr><td>flag_active</td><td>Boolean</td><td>Boolean value to indicate if the indicator is active (1) or inactive (0). Inactive indicators are not computed when a batch is executed.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>last_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## Indicator Type
The type of indicator is used to determine which function of the framework should be used to evaluate the quality level of the data.
* The indicator's `alert_threshold `has a different definition depending on the indicator type.
* The list of indicator parameters is different depending on the indicator type.
* See specificity of each indicator type below.

### Completeness
A completeness indicators connects to two different data sources, one **source** and a **target**. It computes a data set with potentially several dimensions and measures on each of the data source and compares the results. For each measure of each record in both data sets, the framework computes the **difference in percentage** and triggers an alert based on the operator and threshold value defined for the indicator.
* Indicator parameters used for completeness indicators are: `source`, `sourceRequest`, `target`, `targetRequest`, `dimensions`, `measures`.
* The percentage of difference is compared to the alert threshold in **absolute value**.

#### Example
<table>
<tr><th>date</th><th>country</th><th>amount_source</th><th>amount_target</th><th>amount_delta</th><th>amount_delta_percentage</th><th>flag_alert</th><tr>
<tr><td>2017-01-01</td><td>China</td><td>100</td><td>100</td><td>0</td><td>0.0000</td><td>0</td><tr>
<tr><td>2017-01-01</td><td>France</td><td>80</td><td>70</td><td>-10</td><td>-0.1250</td><td>1</td><tr>
<tr><td>2017-01-01</td><td>Japan</td><td>120</td><td>130</td><td>10</td><td>0.0833</td><td>0</td><tr>
<tr><td colspan="7">...</td></tr>
<tr><td>2017-01-02</td><td>China</td><td>90</td><td>75</td><td>-15</td><td>-0.1667</td><td>1</td><tr>
<tr><td>2017-01-02</td><td>France</td><td>75</td><td>70</td><td>-5</td><td>-0.0667</td><td>0</td><tr>
<tr><td>2017-01-02</td><td>Japan</td><td>110</td><td>130</td><td>20</td><td>0.1818</td><td>1</td><tr>
<tr><td colspan="7">...</td></tr>
</table>

### Freshness
A freshness indicator typically connects to one data source called **target**. It computes the last updated time stamp on it and compares it to the current time stamp. For each record in the data set, the framework computes the **difference in minutes** and triggers an alert based on the operator and threshold value defined for the indicator.
* Indicator parameters used for freshness indicators are: `target`, `targetRequest`, `dimensions`, `measures`.
* The `measures` parameter must be set to `last_update`.

### Latency
A latency indicator typically connects to two different data sources, one called **source** and the other one called **target**. It computes the last updated time stamp on each of them and compares the results. For each record in both data sets, the framework computes the **difference in minutes** and triggers an alert based on the operator and threshold value defined for the indicator.
* Indicator parameters used for latency indicators are: `source`, `sourceRequest`, `target`, `targetRequest`, `dimensions`, `measures`.
* The `measures` parameter should be set to `last_update`.

### Validity
A validity indicator typically connects to one data source called **target**. It computes a data set on it with potentially several dimensions and measures. For each measure of each record, the framework compares the result to the alert threshold based on the operator defined for the indicator and triggers an alert if the condition is met.
* Indicator parameters used for validity indicators are: `target`, `targetRequest`, `dimensions`, `measures`

<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>indicator_type_id</td><td>Integer</td><td>Unique identifier of the type of indicator, used as a primary key.</td></tr>
<tr><td>indicator_type</td><td>Text</td><td>Type of indicator.</td></tr>
<tr><td>module</td><td>Text</td><td>Module of the framework to be used to compute this indicator type.</td></tr>
<tr><td>function</td><td>Text</td><td>Function of the module to be used to compute this indicator type.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>last_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

### List of values
<table><tr><th>indicator_type_id</th><th>indicator_type</th><th>module</th><th>function</th></tr>
<tr><td>1</td><td>Completeness</td><td>completeness.py</td><td>evaluateCompleteness</td></tr>
<tr><td>2</td><td>Freshness</td><td>timeliness.py</td><td>evaluateFreshness</td></tr>
<tr><td>3</td><td>Latency</td><td>timeliness.py</td><td>evaluateLatency</td></tr>
<tr><td>4</td><td>Validity</td><td>validity.py</td><td>evaluateValidity</td></tr>
</table>

## Indicator Parameter
A set of keys and values defined to compute an indicator. Possible parameters are:
* `source`: name of the data source which serves as a reference to evaluate the quality level of the data.
* `sourceRequest`: SQL query used to computed data set on the `source`.
* `target`: name of the data source on which to evaluate the quality level of the data.
* `targetRequest`: SQL query used to computed data set on the `target`.
* `dimensions`: comma separated list of values to indicate dimension column names in `sourceRequest` and `targetRequest`. Both source and target requests must have the same list and order of dimensions.
* `measures`: comma separated list of values to indicate measure column names in `sourceRequest` and `targetRequest`. Both source and target requests must have the same list and order of measures.

<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>indicator_parameter_id</td><td>Integer</td><td>Unique identifier of the indicator parameter, used as a primary key.</td></tr>
<tr><td>indicator_parameter</td><td>Text</td><td>Indicator parameter name.</td></tr>
<tr><td>indicator_parameter_value</td><td>Text</td><td>Indicator parameter value.</td></tr>
<tr><td>indicator_id</td><td>Integer</td><td>Foreign key of the indicator table, to indicate to which indicator belongs the parameter.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>last_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

## Indicator Result
Aggregate table used to store generic indicator results to facilitate reporting.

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
<tr><td>last_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

# Status
List of values used for both batch and session to indicate their current status.

## Status
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>status_id</td><td>Integer</td><td>Unique identifier of the status, used as a primary key.</td></tr>
<tr><td>status</td><td>Text</td><td>Status.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>last_updated_date</td><td>Timestamp</td><td>Record last updated date.</td></tr>
</table>

### List of values
<table><tr><th>status_id</th><th>status</th></tr>
<tr><td>1</td><td>Running</td></tr>
<tr><td>2</td><td>Succeeded</td></tr>
<tr><td>3</td><td>Failed</td></tr>
</table>