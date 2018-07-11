# Install UnixODBC
This framework has been developed on **Linux Ubuntu**. It opens ODBC connections to query data on the different databases on which you want to perform data quality checks. For this reason it requires to install [UnixODBC](http://www.unixodbc.org/) on your machine. Open a terminal window and execute the following command:

`$ sudo apt-get install unixodbc-dev`

Note that for each type of database engine you wish to connect, it requires to install the corresponding ODBC drivers on your machine.

# Create a New Python Virtual Environment
A virtual environment is an isolated working copy of Python which allows you to work on a specific project without affecting other projects. You can install the **venv** package, create and activate your virtual environment by typing the following commands in a terminal window. In the example below, the virtual environment is name `dq`:

```shellsession
$ sudo apt-get install python3-venv
$ python3 -m venv path_to_your_venv/dq
$ source path_to_your_venv/dq/bin/activate
```

# Install Python Packages
The data quality framework has been developed on **Python 3.5** and is powered by the following third party packages:
* [cryptography](https://cryptography.io) (2.1.3)
* [flask](http://flask.pocoo.org) (0.12.2)
* [flask_cors](http://flask-cors.readthedocs.io) (3.0.3)
* [flask_graphql](https://pypi.python.org/pypi/Flask-GraphQL) (1.4.1)
* [graphene](http://graphene-python.org/) (2.0.1)
* [graphene_sqlalchemy](https://pypi.python.org/pypi/graphene-sqlalchemy/2.0.0) (2.0.0)
* [jinja2](https://pypi.python.org/pypi/Jinja2) (2.10)
* [nose2](http://nose2.readthedocs.io) (0.7.0)
* [pandas](http://pandas.pydata.org) (0.21.0)
* [pyodbc](https://github.com/mkleehammer/pyodbc) (4.0.21)
* [requests](http://docs.python-requests.org) (2.9.1)
* [sqlalchemy](https://www.sqlalchemy.org) (1.1.14)

Clone the data quality framework repository on your local machine. You can create your personal branch if you're planning to contribute to the project:

```shellsession
$ git clone https://github.com/alexisrolland/data-quality.git
$ git checkout -b your_branch_name
```

Change your directory to the data quality framework folder and install requirements with pip:

```shellsession
$ cd data-quality
$ pip3 install --upgrade pip
$ pip3 install -r requirements.txt
```

# Setup Your Instance
To setup your instance of the data quality framework, type the following command in your terminal window. It will generate the configuration files, create the database and populate it with default list of values.

```shellsession
$ python3 setup.py
```
    
You will notice the following files are created:

```
data-quality/
├── api/
│   ├── api.cfg
│   ├── ...
│   └── database/
│       ├── database.cfg
│       ├── database.db
│       └── ...
└── app/
│   ├── app.cfg
│   └── ...
└── ...
```

In order to receive e-mail alerts from the data quality indicators, the file `api/api.cfg` must be updated to provide your **smtp server and port**:
```
[api]
host = your_machine_name  # Automatically set when running setup.py
port = 5000  # Default port used by Flask for the GraphQL API

[mail]
host = change_me  # To be replaced by your smtp server name, ex: smtp-server.company.org
port = change_me  # To be replaced by your smtp server port, ex: 25
sender = change_me  # Sender of the e-mail notification, ex: Your Name <your.name@company.com>
```

# Start the GraphQL API
The source code of the data quality framework includes a GraphQL API to perform CRUD operations on its database. You can start the API with the following command:

```shellsession
$ python3 api/run.py &
```

You will notice the `&` at the end of the command. It is there to make sure the API continues to run once you close your terminal window. You can access the GraphiQL documentation at the following URL: [http://your_machine_name:5000/dataquality/api/graphql](http://your_machine_name:5000/dataquality/api/graphql)

# Start the Web Application
**Work in progress, application is not fully functional yet**

# Configure your Indicator
The web application is not fully functional yet but you can create data directly from the API's GraphiQL interface. To do so, navigate to [http://your_machine_name:5000/dataquality/api/graphql](http://your_machine_name:5000/dataquality/api/graphql) and execute queries and mutations similar to the examples below.

## Create a Data Source
In this example we will create a data source of type **SQLite** to connect to the data quality framework database itself. First we need to retrieve the Id of the SQLite data source type. In the GraphiQL interface, execute the following query:

```
query {
  dataSourceTypes {
    edges {
      node {
        id
        name
      }
    }
  }
}
```
In the response object, we can see the Id for SQLite data source type is `U2NoZW1hRGF0YVNvdXJjZVR5cGU6Ng==`. Here is a reference table with the Ids of all data source types:

<table><tr><th>global id</th><th>name</th><th>parentType</th></tr>
<tr><td>U2NoZW1hRGF0YVNvdXJjZVR5cGU6MQ==</td><td>Hive</td><td>Database</td></tr>
<tr><td>U2NoZW1hRGF0YVNvdXJjZVR5cGU6Mg==</td><td>Impala</td><td>Database</td></tr>
<tr><td>U2NoZW1hRGF0YVNvdXJjZVR5cGU6Mw==</td><td>Microsoft SQL Server</td><td>Database</td></tr>
<tr><td>U2NoZW1hRGF0YVNvdXJjZVR5cGU6NA==</td><td>MySQL</td><td>Database</td></tr>
<tr><td>U2NoZW1hRGF0YVNvdXJjZVR5cGU6NQ==</td><td>PostgreSQL</td><td>Database</td></tr>
<tr><td>U2NoZW1hRGF0YVNvdXJjZVR5cGU6Ng==</td><td>SQLite</td><td>Database</td></tr>
<tr><td>U2NoZW1hRGF0YVNvdXJjZVR5cGU6Nw==</td><td>Teradata</td><td>Database</td></tr>
<tr><td>U2NoZW1hRGF0YVNvdXJjZVR5cGU6OA==</td><td>CSV File</td><td>File</td></tr>
<tr><td>U2NoZW1hRGF0YVNvdXJjZVR5cGU6OQ==</td><td>Excel File</td><td>File</td></tr>
<tr><td>U2NoZW1hRGF0YVNvdXJjZVR5cGU6MTA=</td><td>RESTful API</td><td>API</td></tr>
</table>

Next we create the data source itself reusing the data source type Id above. In the GraphiQL interface, execute the following mutation (note the connection string must be changed to reflect the path of the database on your machine):

```
mutation {
  createDataSource(input: {
    name: "Data Quality Framework"
    dataSourceTypeId: "U2NoZW1hRGF0YVNvdXJjZVR5cGU6Ng=="
    connectionString: "/home/alexis/data-quality/api/database/data_quality.db"
    login: ""
    password: ""
  }) {
    dataSource {
      id
      name
      connectionString
      login
      password
      dataSourceType {
        id
        name
      }
    }
  }
}
```

## Create a Batch Owner
Next we create a new batch owner which will be the owner of the data quality indicator. In the GraphiQL interface, execute the following mutation:

```
mutation {
  createBatchOwner(input: {
    name: "Test Batch Owner"
  }) {
    batchOwner {
      id
      name
      createdDate
      updatedDate
    }
  }
}
```
Note you should keep track of the batch owner Id returned in the response object. We will need it when creating the indicator. If this is your first batch owner, its Id is `U2NoZW1hQmF0Y2hPd25lcjox`.

## Create an Indicator
Let's create a completeness indicator. First we need to retrieve the Id of the completeness indicator type. In the GraphiQL interface, execute the following query:

```
query {
  indicatorTypes{
    edges{
      node {
        id
        name
        function
      }
    }
  }
}
```
In the response object, we can see the Id for completeness indicator type is `U2NoZW1hSW5kaWNhdG9yVHlwZTox`. Here is a reference table with the Ids of all indicator types:

<table><tr><th>global id</th><th>name</th><th>function</th></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yVHlwZTox</td><td>Completeness</td><td>evaluate_completeness</td></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yVHlwZToy</td><td>Freshness</td><td>evaluate_freshness</td></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yVHlwZToz</td><td>Latency</td><td>evaluate_latency</td></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yVHlwZTo0</td><td>Validity</td><td>evaluate_validity</td></tr>
</table>

Next we create the data quality indicator itself. In the GraphiQL interface, execute the following mutation:

```
mutation {
  createIndicator(input: {
    name: "Test Completeness Indicator"
    description: "Test indicator created for demo purpose."
    indicatorTypeId: "U2NoZW1hSW5kaWNhdG9yVHlwZTox"
    batchOwnerId: "U2NoZW1hQmF0Y2hPd25lcjox"
    executionOrder: 0
    active: true
  }) {
    indicator {
      id
      name
      description
      indicatorType {
        name
      }
      batchOwner {
        name
      }
      executionOrder
      active
    }
  }
}
```
Note you should keep track of the indicator Id returned in the response object. We will need it when creating indicator parameters. If this is your first indicator, its Id is `U2NoZW1hSW5kaWNhdG9yOjE=`.

## Create Indicator Parameters
Let's create the indicator parameters. First we need to retrieve the Id of the parameter types. In the GraphiQL interface, execute the following query:

```
query {
  indicatorParameterTypes {
    edges {
      node {
        id
        name
      }
    }
  }
}
```
Here is a reference table with the Ids of all indicator parameter types:
<table><tr><th>global id</th><th>name</th></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTox</td><td>Alert operator</td></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZToy</td><td>Alert threshold</td></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZToz</td><td>Measure</td></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo0</td><td>Dimension</td></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo1</td><td>Target</td></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo2</td><td>Target request</td></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo3</td><td>Source</td></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo4</td><td>Source request</td></tr>
<tr><td>U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo5</td><td>Distribution list</td></tr>
</table>

```
mutation AlertOperator{
  createIndicatorParameter(input: {
    indicatorId: "U2NoZW1hSW5kaWNhdG9yOjE="
    parameterTypeId: "U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTox"
    value: ">"
  }) {
    parameter {
      id
      parameterType {
        name
      }
      value
    }
  }
}

mutation AlertThreshold{
  createIndicatorParameter(input: {
    indicatorId: "U2NoZW1hSW5kaWNhdG9yOjE="
    parameterTypeId: "U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZToy"
    value: "0"
  }) {
    parameter {
      id
      parameterType {
        name
      }
      value
    }
  }
}

mutation Measure{
  createIndicatorParameter(input: {
    indicatorId: "U2NoZW1hSW5kaWNhdG9yOjE="
    parameterTypeId: "U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZToz"
    value: "['nb_records']"
  }) {
    parameter {
      id
      parameterType {
        name
      }
      value
    }
  }
}

mutation Dimension{
  createIndicatorParameter(input: {
    indicatorId: "U2NoZW1hSW5kaWNhdG9yOjE="
    parameterTypeId: "U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo0"
    value: "['table_name']"
  }) {
    parameter {
      id
      parameterType {
        name
      }
      value
    }
  }
}

mutation Target{
  createIndicatorParameter(input: {
    indicatorId: "U2NoZW1hSW5kaWNhdG9yOjE="
    parameterTypeId: "U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo1"
    value: "Data Quality Framework"
  }) {
    parameter {
      id
      parameterType {
        name
      }
      value
    }
  }
}

mutation TargetRequest{
  createIndicatorParameter(input: {
    indicatorId: "U2NoZW1hSW5kaWNhdG9yOjE="
    parameterTypeId: "U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo2"
    value: "select 'status', count(*)-1 from status"
  }) {
    parameter {
      id
      parameterType {
        name
      }
      value
    }
  }
}

mutation Source{
  createIndicatorParameter(input: {
    indicatorId: "U2NoZW1hSW5kaWNhdG9yOjE="
    parameterTypeId: "U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo3"
    value: "Data Quality Framework"
  }) {
    parameter {
      id
      parameterType {
        name
      }
      value
    }
  }
}

mutation SourceRequest{
  createIndicatorParameter(input: {
    indicatorId: "U2NoZW1hSW5kaWNhdG9yOjE="
    parameterTypeId: "U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo4"
    value: "select 'status', count(*) from status"
  }) {
    parameter {
      id
      parameterType {
        name
      }
      value
    }
  }
}

mutation DisributionList{
  createIndicatorParameter(input: {
    indicatorId: "U2NoZW1hSW5kaWNhdG9yOjE="
    parameterTypeId: "U2NoZW1hSW5kaWNhdG9yUGFyYW1ldGVyVHlwZTo5"
    value: "['your_email@domain.com']"
  }) {
    parameter {
      id
      parameterType {
        name
      }
      value
    }
  }
}
```
## Execute Indicator
**Work in progress**
```
mutation {
  executeBatch(input: {
    batchOwnerId: "U2NoZW1hQmF0Y2hPd25lcjox"
    indicatorId: "U2NoZW1hSW5kaWNhdG9yOjE="
  }) {
    batch {
      id
      batchOwner {
        name
      }
      status {
        name
      }
    }
  }
}
```