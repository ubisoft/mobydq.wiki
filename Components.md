# Architecture Diagram
![Architecture](https://github.com/alexisrolland/data-quality/blob/master/doc/architecture.png)

# Database
The data quality framework relies on a SQLite3 database called **data_quality.db**. It contains configuration data required to execute data quality indicators. The python modules contained in the database package are used to create the database structure during the installation as well as to perform database operations (create, read, update, delete).

# RESTful API
The module **run_api.py** starts the RESTful API. It provides a standard interface to request create (POST), read (GET), update (PUT) and delete (DELETE) operations in the database. It also includes additional endpoints to trigger the execution of data quality indicators. It relies on the database package mentioned above. When the API is running, it's swagger documentation is accessible at the following URL:
[http://<your_machine_name>:5000/dataquality/api/doc](http://<your_machine_name>:5000/dataquality/api/doc)

# Web Application
The module **run_app.py** starts the web application. The application is built with AngularJS in order to provide an accessible user interface to perform database operations and execute data quality indicators. It relies on the RESTful API mentioned above.