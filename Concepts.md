# Concepts
## Batch & Batch Owner
A batch is used to group indicators which are executed on the same schedule.
* It is materialised by a unique identifier called `batch_id`.
* The ownership of a batch is indicated by its batch owner.
* **A batch owner can have only one running batch at a time.**
* Several batch owners can run batches in parallel.
* Within a batch, indicators are executed sequentially.
* If you need to run several indicators in parallel they should be configured with different batch owners.

### Batch
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>batch_id</td><td>Integer</td><td>Unique identifier of the batch, used as a primary key.</td></tr>
<tr><td>status_id</td><td>Integer</td><td>Foreign key of the status table, to indicate the current state of the batch.</td></tr>
<tr><td>batch_owner_id</td><td>Integer</td><td>Foreign key of the batch_owner table, to indicate to who belongs the batch.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record lqst updated date.</td></tr>
</table>

### Batch Owner
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>batch_owner_id</td><td>Integer</td><td>Unique identifier of the batch owner, used as a primary key.</td></tr>
<tr><td>batch_owner</td><td>String</td><td>Name of the batch owner.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record lqst updated date.</td></tr>
</table>

## Data Source & Data Source Type
A data source is a system containing or exposing data and on which you wish to compute a data quality indicator.
* Supported types of data sources are: **Database, Api, File**
* Passwords are stored encrypted

### Data Source
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>data_source_id</td><td>Integer</td><td>Unique identifier of the data source, used as a primary key.</td></tr>
<tr><td>data_source</td><td>String</td><td>Name of the data source.</td></tr>
<tr><td>data_source_type_id</td><td>String</td><td>Foreign key of the data_source_type table, to indicate which type is the data source.</td></tr>
<tr><td>connexion_string</td><td>String</td><td>Connexion string used to connect to the data source when executing an indicator.</td></tr>
<tr><td>login</td><td>String</td><td>Login used to connect to the data source when executing an indicator.</td></tr>
<tr><td>password</td><td>String</td><td>Password used to connect to the data source when executing an indicator.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record lqst updated date.</td></tr>
</table>

### Data Source Type
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>data_source_type_id</td><td>Integer</td><td>Unique identifier of the type of data source, used as a primary key.</td></tr>
<tr><td>data_source_type</td><td>String</td><td>Type of data source.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record lqst updated date.</td></tr>
</table>

## Event & Event Type
Events are records logged to track what is happening during the execution of an indicator.
* Supported types of events are: **session_start, session_stop, error, data_set**

### Event
<table><tr><th>Attribute</th><th>Type</th><th>Description</th></tr>
<tr><td>event_id</td><td>Integer</td><td>Unique identifier of the type of data source, used as a primary key.</td></tr>
<tr><td>data_source_type</td><td>String</td><td>Type of data source.</td></tr>
<tr><td>created_date</td><td>Timestamp</td><td>Record created date.</td></tr>
<tr><td>lat_updated_date</td><td>Timestamp</td><td>Record lqst updated date.</td></tr>
</table>

## Indicator
## Session