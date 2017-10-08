Download repository, open a terminal window and change directory to project folder:

`cd data_quality/`

# Create Database
The data quality framework relies on a SQLite3 database called **data_quality.db**. It contains configuration data such as data quality indicators parameters as well as their results. To create the database and populate it with default list of values, open a terminal window and type the following:

`python3 database.py`
    
You will notice the file **data_quality.db** appears in the project folder `data_quality/`

# Create Data Source
Data sources are systems to which the data quality framework connects to compute data quality indicators. To create a data source you can call the module **database.py** with two arguments, the `create` function name and the `DataSource` class name:

`python3 database.py create DataSource`

You will be prompted to enter the data source attributes in JSON format:

`{"name": "Data Source 2", "dataSourceTypeId": "1", "connectionString": "Some string", "login": "User", "password": "Password"}`

# Create Batch Owner

# Create Indicator

