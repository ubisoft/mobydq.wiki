# Page Summary
* [Database](https://github.com/alexisrolland/data-quality/wiki/components--architecture#database)

# Database Module
The data quality framework relies on a SQLite3 database called **data_quality.db**. It contains configuration data, data quality indicators parameters as well as their results. The database is initialised by the python module **database.py** which performs the following actions:
* Create tables as described in the [data model](https://github.com/alexisrolland/data-quality/wiki#data-model)
* Populates tables with the following list of values
  * [Data source types](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#data-source-type)
  * [Event types](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#event-type)
  * [Indicator types](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#indicator-type)
  * [Status](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#status-1)

# Indicator Module

# Event Module

# Data Quality Module