# Install Dependencies
The data quality framework has been developed on **Python 3.5** and is powered by the following awesome packages:
* [argparse](https://docs.python.org/3/library/argparse.html)
* [configparser](https://docs.python.org/3/library/configparser.html)
* [pandas](http://pandas.pydata.org/)
* [pyodbc](https://github.com/mkleehammer/pyodbc)
* [sqlalchemy](https://www.sqlalchemy.org/)

Install them using pip:
```shellsession
$ pip3 install argparse
$ pip3 install configparser
$ pip3 install pandas
$ pip3 install pyodbc
$ pip3 install sqlalchemy
```
# Create Database
Download repository, open a terminal window and change directory to project folder:

```shellsession
$ cd data_quality/
```

The data quality framework relies on a SQLite3 database called **data_quality.db**. It contains configuration data such as data quality indicators parameters as well as their results. To create the database and populate it with default list of values, open a terminal window and type the following:

```shellsession
$ python3 database.py
```
    
You will notice the file **data_quality.db** appears in the project folder `data_quality/`

# Create Data Source
Data sources are systems to which the data quality framework connects to compute data quality indicators. To create a data source you can call the module **database.py** with two arguments, the `create` function and the `DataSource` class. You will be prompted to enter the data source attributes in JSON format on one line:

```shellsession
$ python3 database.py create DataSource
Enter attributes of the DataSource to be created in JSON format.
Example {"attribute1": "Value 1", "attribute2": "Value 2"}:
```

Objects from the class `DataSource` have the following attributes:
- `name`
- `dataSourceTypeId`
- `connectionString`
- `login`
- `password`

Here is an example of JSON you can update and reuse to create your data source:
```json
{"name": "Data Source 1", "dataSourceTypeId": "1", "connectionString": "Some string", "login": "User", "password": "Password"}
```

# Create Batch Owner

# Create Indicator

# Execute Indicator