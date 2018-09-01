# Architecture Diagram
![Architecture](https://github.com/alexisrolland/data-quality/blob/master/doc/architecture.png)

# Database
The database **data_quality** uses [PostgreSQL 10.4](https://www.postgresql.org). It contains configuration data required to execute indicators and stores the result of their execution. The database runs into an independent Docker container named **data-quality-db**. When running the project locally, it is accessible on **host: 0.0.0.0** and **port:5432**.

# GraphQL API
GraphQL is used as a thin layer on top of the database in order to facilitate CRUD operations. It is powered by the excellent [Postgraphile](https://www.graphile.org/postgraphile) which introspects the database schema to create queries and mutations. The GraphQL API runs into an independent Docker container named **data-quality-graphql**. When running the project locally, the GraphiQL interactive documentation is accessible from **[http://0.0.0.0:5433/graphiql](http://0.0.0.0:5433/graphiql)**.

# Flask API
The Flask API is built on top of GraphQL in order to centralize custom operations performed by the application. For instance to manage permissions, encryption, trigger the execution of indicators, etc. It is built using [Python 3.6.6](https://www.python.org) and is powered by [Flask](http://flask.pocoo.org) and [Flask-Restplus](https://flask-restplus.readthedocs.io). The API runs into an independent Docker container named **data-quality-api**. When running the project locally, it is accessible on **[http://0.0.0.0:5434/data-quality/api/doc](http://0.0.0.0:5434/data-quality/api/doc)**.

# Web Application
The web application provides a user-friendly interface to configure and monitor indicators. It is built using [React JS](https://reactjs.org/) and runs into an independent Docker container named **data-quality-app**. When running the project locally, it is accessible on **http://your_ip_address**.