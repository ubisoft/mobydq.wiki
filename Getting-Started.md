# Create a New Virtual Environment
A virtual environment is an isolated working copy of Python which allows you to work on a specific project without affecting other projects. You can install **virtualenv** and activate it by typing the following commands in a terminal window:

```shellsession
$ sudo apt-get install python3-venv
$ python3 -m venv /path/to/your/data-quality-venv
$ source /path/to/your/data-quality-venv/bin/activate
```

# Install Dependencies
The data quality framework has been developed on **Python 3.5** and is powered by the following third party packages:
* [flask](http://flask.pocoo.org/) (0.12.2)
* [flask_cors](http://flask-cors.readthedocs.io) (3.0.3)
* [flask_restplus](http://flask-restplus.readthedocs.io) (0.10.1)
* [nose2](http://nose2.readthedocs.io/en/latest/index.html) (0.7.0)
* [pandas](http://pandas.pydata.org/) (0.21.0)
* [pyodbc](https://github.com/mkleehammer/pyodbc) (4.0.21)
* [requests](http://docs.python-requests.org) (2.9.1)
* [sqlalchemy](https://www.sqlalchemy.org/) (1.1.14)

Change your directory to the data quality framework folder and install requirements with pip:

```shellsession
$ cd data-quality
$ pip3 install -r requirements.txt
```
# Setup Your Instance
The data quality framework relies on a SQLite3 database called **data_quality.db**. It contains configuration data such as data quality indicators parameters as well as their results. To create the database and populate it with default list of values, type the following command in your terminal window:

```shellsession
$ python3 database.py
```
    
You will notice the file **data_quality.db** appears in the project folder `data_quality`

# Start the RESTful API
The source code of the data quality framework includes a RESTful API built with the Python packages `flask` and `flask_restplus`. You can start the API with the following command:

```shellsession
$ python3 ./api/api.py &
```

You will notice the `&` at the end of the command. It is there to make sure the API continues to run once you close your terminal window. You can access the Swagger UI at the following URL: [http://<your_machine_name>:5000/dataquality/api/doc](http://<your_machine_name>:5000/dataquality/api/doc)

# Create a Data Source
Data sources are systems to which the data quality framework connects to compute data quality indicators. To create a data source go to the URL [http://<your_machine_name>:5000/dataquality/api/doc#!/DataSource/post_data_source](http://<your_machine_name>:5000/dataquality/api/doc#!/DataSource/post_data_source).

Provide a payload based on the example below and click on **Try it out**. It will send a `POST` request to the API to create your data source. Note the possible values for `dataSourceTypeId` are [listed here](https://github.com/alexisrolland/data-quality/wiki/Concepts#list-of-values-1).

```json
{
  "name": "string",
  "dataSourceTypeId": 0,
  "connectionString": "string",
  "login": "string",
  "password": "string"
}
```

# Create a Batch Owner
Batch owners are used to group collections of indicators to be executed during the same batch. To create a batch owner go to the URL [http://<your_machine_name>:5000/dataquality/api/doc#!/BatchOwner/post_batch_owner](http://<your_machine_name>:5000/dataquality/api/doc#!/BatchOwner/post_batch_owner).

Provide a payload based on the example below and click on **Try it out**. It will send a `POST` request to the API to create your batch owner.

```json
{
  "name": "string"
}
```

# Create an Indicator
Indicators are the processes executed to measure the quality of the data. To create an indicator go to the URL [http://<your_machine_name>:5000/dataquality/api/doc#!/Indicator/post_indicator](http://<your_machine_name>:5000/dataquality/api/doc#!/Indicator/post_indicator).

Provide a payload based on the example below and click on **Try it out**. It will send a `POST` request to the API to create your indicator. Note the possible values for `indicatorTypeId` are [listed here](https://github.com/alexisrolland/data-quality/wiki/Concepts#list-of-values).

```json
{
  "name": "string",
  "description": "string",
  "indicatorTypeId": 0,
  "batchOwnerId": 0,
  "executionOrder": 0,
  "alertOperator": "string",
  "alertThreshold": "string",
  "distributionList": "string",
  "active": 1
}
```

# Execute Indicators
The command below allows you to execute all the indicators of a given batch owner. To get the Id of your batch owner go to the following URL and click on **Try it out** [http://<your_machine_name>:5000/dataquality/api/doc#!/BatchOwner/get_batch_owner](http://<your_machine_name>:5000/dataquality/api/doc#!/BatchOwner/get_batch_owner).

```shellsession
$ python3 batch.py <batch_owner_id>
```

The command below allows you to execute a single indicator. To get the Id of your indicator go to the following URL and click on **Try it out** [http://<your_machine_name>:5000/dataquality/api/doc#!/Indicator/get_indicator](http://<your_machine_name>:5000/dataquality/api/doc#!/Indicator/get_indicator).

```shellsession
$ python3 indicator.py <indicator_id>
```