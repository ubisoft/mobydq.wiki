# Create Database
The data quality framework relies on a SQLite3 database called **data_quality.db**. It contains configuration data such as data quality indicators parameters as well as their results. To create the database and populate it with default list of values, open a terminal window and type the following:

    cd data_quality/data_quality
    python3 database.py

    2017-10-07 22:51:44,833 - __main__ - INFO - Create database and tables
    2017-10-07 22:51:44,906 - __main__ - INFO - Insert default list of values for: Status
    2017-10-07 22:51:44,970 - __main__ - INFO - Status created with values: {'name': 'Running'}
    2017-10-07 22:51:44,980 - __main__ - INFO - Status created with values: {'name': 'Succeeded'}
    2017-10-07 22:51:44,992 - __main__ - INFO - Status created with values: {'name': 'Failed'}
    2017-10-07 22:51:44,993 - __main__ - INFO - Insert default list of values for: DataSourceType
    2017-10-07 22:51:45,003 - __main__ - INFO - DataSourceType created with values: {'name': 'Database'}
    2017-10-07 22:51:45,014 - __main__ - INFO - DataSourceType created with values: {'name': 'Api'}
    2017-10-07 22:51:45,023 - __main__ - INFO - DataSourceType created with values: {'name': 'File'}
    2017-10-07 22:51:45,024 - __main__ - INFO - Insert default list of values for: IndicatorType
    2017-10-07 22:51:45,034 - __main__ - INFO - IndicatorType created with values: {'name': 'Completeness', 'function': 'evaluatecompleteness', 'module': 'completeness'}
    2017-10-07 22:51:45,045 - __main__ - INFO - IndicatorType created with values: {'name': 'Freshness', 'function': 'evaluatefreshness', 'module': 'timeliness'}
    2017-10-07 22:51:45,065 - __main__ - INFO - IndicatorType created with values: {'name': 'Latency', 'function': 'evaluatelatency', 'module': 'timeliness'}
    2017-10-07 22:51:45,082 - __main__ - INFO - IndicatorType created with values: {'name': 'Validity', 'function': 'evaluatevalidity', 'module': 'validity'}
    2017-10-07 22:51:45,083 - __main__ - INFO - Insert default list of values for: EventType
    2017-10-07 22:51:45,094 - __main__ - INFO - EventType created with values: {'name': 'Session start'}
    2017-10-07 22:51:45,105 - __main__ - INFO - EventType created with values: {'name': 'Session stop'}
    2017-10-07 22:51:45,112 - __main__ - INFO - EventType created with values: {'name': 'Error'}
    2017-10-07 22:51:45,130 - __main__ - INFO - EventType created with values: {'name': 'Data set'}
    
You will notice the file **data_quality.db** appears in the project folder `/data_quality/data_quality`

# Create Batch Owner

# Create Data Source

# Create Indicator

