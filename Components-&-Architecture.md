# Summary
* [Architecture](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#architecture)
* [Database Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#database-module)
* [Event Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#event-module)
* [Data Quality Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#data-quality-module)

# Architecture Diagram
![Architecture](https://github.com/alexisrolland/data-quality/blob/master/documentation/architecture.png)

# Database Module
The data quality framework relies on a SQLite3 database called **data_quality.db**. It contains configuration data, data quality indicators parameters as well as their results. The python module **database.py** is used to perform any operation related to the database, such as:
* Create database and tables as described in the [data model](https://github.com/alexisrolland/data-quality/wiki#data-model)
* Populates tables with the default list of values
  * [Status](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#status-1)
  * [Data source types](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#data-source-type)
  * [Indicator types](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#indicator-type)
  * [Event types](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#event-type)
* Create, read, update or delete any record in the database

## Create database
To create the database **data_quality.db** and populate it with the list of values, execute the following command in your terminal window:

`python3 database.py`

Alternatively, you can create the database without populating it:

`python3 database.py -f initDatabase`

You can repopulate the list of values with the following command:

`python3 database.py -f insertData`

## Create or update indicators

# Event Module

# Data Quality Module