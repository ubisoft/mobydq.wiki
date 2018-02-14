# Architecture Diagram
![Architecture](https://github.com/alexisrolland/data-quality/blob/master/doc/architecture.png)

# Database
The data quality framework relies on a SQLite3 database called **data_quality.db**. It contains configuration data required to execute data quality indicators. The python modules contained in the **database** folder are used to create the database structure during the installation as well as to perform database operations (create, read, update, delete).

# GraphQL API
The module **run.py** in the **api** folder starts the GraphQL API. It provides a standard interface to request create, read, update and delete operations in the database. It also includes additional mutations to trigger the execution of data quality indicators. When the API is running, it's GraphiQL documentation is accessible at the following URL:
[http://<your_machine_name>:5000/dataquality/api/graphql](http://<your_machine_name>:5000/dataquality/api/graphql)

# Web Application
**Work in progress, looking for contributors**

The module **run.py** in the **app** folder starts the web application. The application is built with AngularJS in order to provide a user-friendly interface to configure and execute data quality indicators.