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

# Clone Repository
Clone the data quality framework repository on your local machine and create your personal branch:
```shellsession
$ git clone https://github.com/alexisrolland/data-quality.git
$ git checkout -b your_branch_name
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

Change your directory to the data quality framework folder and install requirements with pip:

```shellsession
$ cd data-quality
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

# Start the GraphQL API
The source code of the data quality framework includes a GraphQL API to perform CRUD operations on its database. You can start the API with the following command:

```shellsession
$ python3 api/run.py &
```

You will notice the `&` at the end of the command. It is there to make sure the API continues to run once you close your terminal window. You can access the GraphiQL documentation at the following URL: [http://<your_machine_name>:5000/dataquality/api/graphql](http://<your_machine_name>:5000/dataquality/api/graphql)

# Start the Web Application
**Work in progress**

The source code of the data quality framework includes a web application to provide a user-friendly interface to configure and execute indicators. You can start the app with the following command:

```shellsession
$ python3 app/run.py &
```
You will notice the `&` at the end of the command. It is there to make sure the app continues to run once you close your terminal window. You can access the web interface at the following URL: [http://<your_machine_name>:5001/dataquality/index.html](http://<your_machine_name>:5001/dataquality/index.html)

# Create a Data Source
**Work in progress**

# Create a Batch Owner
**Work in progress**

# Create an Indicator
**Work in progress**

# Execute Indicator
**Work in progress**