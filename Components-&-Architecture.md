# Summary
* [Architecture](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#architecture)
* [Database Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#database-module)
* [Event Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#event-module)
* [Data Quality Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#data-quality-module)

# Architecture Diagram
![Architecture](https://github.com/alexisrolland/data-quality/blob/master/documentation/architecture.png)

# Database Module
The data quality framework relies on a SQLite3 database called **data_quality.db**. It contains configuration data such as data quality indicators parameters as well as their results. The python module **database.py** is used to perform any operation related to the database, such as:
* Create database and tables as described in the [data model](https://github.com/alexisrolland/data-quality/wiki#data-model)
* Populate tables with the default list of values
  * [Status](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#status-1)
  * [Data source types](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#data-source-type)
  * [Indicator types](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#indicator-type)
  * [Event types](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#event-type)
* Create, read, update or delete any record in the database. See class **DatabaseFunction** and its functions:
  * `create(self, **kwargs)`
  * `read(self, **kwargs)`
  * `update(self, **kwargs)`
  * `delete(self, **kwargs)`

## Create database
To create the database **data_quality.db** and populate it with default list of values, execute the following command in your terminal window:

`python3 database.py`

Script can be re-run at will to repair missing tables or list of values.

## Create or update indicators

# Event Module
The module **event.py** logs the events sent by data quality indicators when they are computed. It controls the data integrity between indicators, sessions and batches by making sure the sequence of events it receives is valid. It performs the following tasks:
- Insert or update batch information
- Insert or update session information
- Insert events

A regular batch of indicators triggers the following sequence of functions:
1. `logbatch(<batch_owner_name>, 'Batch start')`:
Starts a new running batch for the corresponding batch owner. Returns batch object.

2. `logevent(<indicator_id>, <batch_id>, 'Session start', <optional_dataset>)`:
Starts a new running session for the corresponding indicator for the running batch. Returns event object.

* `logevent(<indicator_id>, <batch_id>, 'Data set', <optional_dataset>)`: Log a data set for the corresponding indicator for the running batch. Returns event object.
* `logevent(<indicator_id>, <batch_id>, 'Session stop', <optional_dataset>)`: Stop running session for the corresponding indicator for the running batch. Updates session status to succeeded. Returns event object.
* `[Repeat...]`: Repeat session start, data set, session stop for each indicator computed during the batch.
* `logbatch(<batch_owner_name>, 'Batch stop')`: Stop running batch for the corresponding batch owner. Updates batch status to succeeded. Returns batch object.

# Data Quality Module