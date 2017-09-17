# Page Summary
* [Database](https://github.com/alexisrolland/data-quality/wiki/components--architecture#database)

# Database
The data quality framework relies on a SQLite3 database **data_quality.db** to store configuration data, data quality indicators as well as their results. The database is initialised by the python module database.py which performs the following actions:
* Create tables as described in the [data model](https://github.com/alexisrolland/data-quality/wiki#data-model)
* Populates tables with the following list of values
  * Data source types
  * Event types
  * Indicator types
  * Status