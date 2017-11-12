# Architecture Diagram
![Architecture](https://github.com/alexisrolland/data-quality/blob/master/doc/architecture.png)

# Database Module
The data quality framework relies on a SQLite3 database called **data_quality.db**. It contains configuration data such as data quality indicators parameters. The python module **database.py** is used to perform any operation related to the database, such as:
* Create database and tables as described in the [data model](https://github.com/alexisrolland/data-quality/wiki#data-model)
* Populate tables with the default list of values
* Map database tables to SQLAlchemy class objects
* Create, read, update or delete any record in the database. See class **DbOperation** and its methods.

# Api Module
The module **api.py** creates a RESTful API to facilitate the configuration of the framework. It provides a standard interface to perform create (POST), read (GET), update (PUT) and delete (DELETE) operations in the database. When the API is running, it's documentation is accessible at the following URL:
[http://<your_machine_name>:5000/dataquality/api/doc](http://<your_machine_name>:5000/dataquality/api/doc)

# Batch Module
The module **batch.py** executes batches of indicators. It performs the following tasks:
- Insert new batches in `batch` table for a batch owner, return the corresponding batch id.
- Call the module **indicator.py** to execute indicators.
- Update `batch` status in batch table.

# Indicator Module
The module **indicator.py** executes indicators. It performs the following tasks:
- Get indicator parameters
- Connect to indicator data sources and compute data sets.
- Evaluate quality level of the data dependending on the type of indicator.
- Store aggregated results in the table `indicator_result`.
- Send e-mail alerts in case of anomaly.

# Event Module
The module **event.py** logs the events sent by data quality indicators during their execution. It controls data integrity between indicators and sessions by making sure the sequence of events it receives is valid. It performs the following tasks:
- Insert new sessions in `session` when indicators are executed.
- Insert any event in `event` table for the corresponding session.
- Update sessions status in `session` table.