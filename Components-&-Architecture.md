# Summary
* [Architecture](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#architecture)
* [Database Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#database-module)
  * [Create Database](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#create-database)
  * [Database Classes](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#database-classes)
  * [Database Operations (CRUD)](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#database-operations-crud)
    * [Create Record](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#create-record)
    * [Read Record](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#read-record)
    * [Update Record](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#update-record)
    * [Delete Record](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#delete-record)
* [Data Source Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#data-source-module)
* [Indicator Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#indicator-module)
* [Batch Owner Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#batch-owner-module)
* [Event Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#event-module)
* [Data Quality Modules](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#data-quality-module)
  * Completeness
  * Timeliness
  * Validity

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
* Maps database tables to SQLAlchemy class objects
* Create, read, update or delete any record in the database. See class **DatabaseFunction** and its functions

## Create Database
To create the database **data_quality.db** and populate it with default list of values, execute the following command in your terminal window:

    cd data_quality/data_quality
    python3 database.py

Script can be re-run at will to repair missing tables or list of values.

## Database Classes
Each database table has a corresponding class with a similar name but without underscore and in camel case.
<table>
<tr><th>Table</th><th>Class</th></tr>
<tr><td>batch</td><td>Batch</td></tr>
<tr><td>batch_owner</td><td>BatchOwner</td></tr>
<tr><td>data_source</td><td>DataSource</td></tr>
<tr><td>data_source_type</td><td>DataSourceType</td></tr>
<tr><td>event</td><td>Event</td></tr>
<tr><td>event_type</td><td>EventType</td></tr>
<tr><td>indicator</td><td>Indicator</td></tr>
<tr><td>indicator_paramater</td><td>IndicatorParameter</td></tr>
<tr><td>indicator_result</td><td>IndicatorResult</td></tr>
<tr><td>indicator_type</td><td>IndicatorType</td></tr>
<tr><td>session</td><td>Session</td></tr>
<tr><td>status</td><td>Status</td></tr>
</table>

The database module contains an additional class named `DatabaseFunction()` which contains the functions used to perform database operations:
- `create(self, **kwargs)`
- `read(self, **kwargs)`
- `update(self, **kwargs)`
- `delete(self, **kwargs)`

## Database Operations (CRUD)
### Create Record
The example below inserts a batch owner in table batch_owner. The name of the class `BatchOwner` is supplied as an argument to the class `DatabaseFunction()`. The attributes used to create the batch owner are supplied as arguments to the `create()` function. In this case `name='MyBatchOwnerName'`. The function returns a list of instances of the class `BatchOwner`. In this case the list contains only one instance which corresponds to the newly created batch owner.

    import database
    
    # Create batch owner
    with database.DatabaseFunction('BatchOwner') as f:
        batchownerlist = f.create(name='MyBatchOwnerName')
    
    2017-10-07 20:00:58,380 - database - INFO - BatchOwner created with values: {'name': 'MyBatchOwnerName'}

### Read Record
The example below reads data in table batch_owner. The name of the class `BatchOwner` is supplied as an argument to the class `DatabaseFunction()`. The attributes used to filter data in the table are supplied as arguments to the `read()` function. In this case `name='MyBatchOwnerName'`. The function returns a list of instances of the class `BatchOwner`. In this case the list contains only one instance which corresponds to the batch owner with name **MyBatchOwnerName**.

    import database
    
    # Get batch owner
    with database.DatabaseFunction('BatchOwner') as f:
        batchownerlist = f.read(name='MyBatchOwnerName')
    
    2017-10-07 20:07:11,559 - database - INFO - Select BatchOwner returned 1 records

If no argument is supplied to the `read()` function, the function returns the entire list of records from the table.

### Update Record
The example below updates a batch owner in table batch_owner. The name of the class `BatchOwner` is supplied as an argument to the class `DatabaseFunction()`. The attributes used to update data in the table are supplied as arguments to the `update()` function. In this case `name='MyNewBatchOwnerName'`. The argument `id` is mandatory as it is used to select the record to be updated. The function returns a list of instances of the class `BatchOwner`. In this case the list contains only one instance which corresponds to the batch owner updated with name **MyNewBatchOwnerName**.

    import database
    
    # Get batch owner Id
    with database.DatabaseFunction('BatchOwner') as f:
        batchownerlist = f.read(name='MyBatchOwnerName')
    
    2017-10-07 21:06:56,875 - database - INFO - Select BatchOwner returned 1 records
    
    # Update batch owner
    with database.DatabaseFunction('BatchOwner') as f:
        batchownerlist = f.update(id=batchownerlist[0].id, name='MyNewBatchOwnerName')
    
    2017-10-07 21:07:06,902 - database - INFO - BatchOwner with Id 1 updated

### Delete Record
The example below deletes a batch owner from table batch_owner. The name of the class `BatchOwner` is supplied as an argument to the class `DatabaseFunction()`. The attributes used to filter data in the table are supplied as arguments to the `delete()` function. In this case `name='MyNewBatchOwnerName'`. The function returns an empty list since the batch owner has been deleted.

    import database
    
    # Delete batch owner
    with database.DatabaseFunction('BatchOwner') as f:
        batchownerlist = f.delete(name='MyNewBatchOwnerName')
    
    2017-10-07 23:32:56,102 - database - INFO - BatchOwner with values {'name': 'MyNewBatchOwnerName'} deleted

# Data Source Module

# Indicator Module

# Batch Owner Module

# Event Module
The module **event.py** logs the events sent by data quality indicators when they are computed. It controls the data integrity between indicators, sessions and batches by making sure the sequence of events it receives is valid. It performs the following tasks:
- Insert or update batch information
- Insert or update session information
- Insert events

A regular batch of indicators triggers the following sequence of functions. The example below assumes we have a batch owner with `name=MyBatchOwnerName` and an indicator with `Id=1`:

    import event

    #1. Start a new running batch for your batch owner
    batch = event.logbatch('MyBatchOwnerName', 'Batch start')

    #2. Start a new running session for your indicator for the corresponding running batch.
    event.logevent(1, batch.id, 'Session start')

    #3. Log a data set for your indicator.
    dataset = {'key':'value'}
    event.logevent(1, batch.id, 'Data set', dataset)

    #4. Stop running session for your indicator 
    event.logevent(1, batch.id, 'Session stop')

    # [...] Repeat steps 2, 3, 4 for each indicator computed during the batch.

    #5. Stop running batch for your batch owner.
    event.logbatch('MyBatchOwnerName', 'Batch stop')

# Data Quality Module