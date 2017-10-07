# Getting Started
Skip the bla bla and run your data quality indicators immediately by following the [Getting Started](https://github.com/alexisrolland/data-quality/wiki/Getting-Started) tutorial. Or for a better understanding of the framework concepts and how it works you can refer to the documentation below.

* [Introduction](https://github.com/alexisrolland/data-quality/wiki#introduction)
* [Concepts & Definitions](https://github.com/alexisrolland/data-quality/wiki#concepts--definitions)
  * [Data Model](https://github.com/alexisrolland/data-quality/wiki#data-model)
  * [Definitions](https://github.com/alexisrolland/data-quality/wiki#definitions)
    * [Indicator](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#indicator)
    * [Data Source](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#data-source)
    * [Batch](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#batch)
    * [Session](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#session)
    * [Event](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#event)
    * [Status](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#status)
* [Components & Architecture](https://github.com/alexisrolland/data-quality/wiki#components--architecture)
  * [Architecture Diagram](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#architecture-diagram)
  * [Python Modules](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture)
    * [Database Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#database-module)
    * [Indicator Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#indicator-module)
    * [Event Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#event-module)
    * [Data Quality Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#data-quality-module)
* [Examples](https://github.com/alexisrolland/data-quality/wiki/Examples)
  * [Completeness](https://github.com/alexisrolland/data-quality/wiki/Examples#completeness)
  * [Freshness](https://github.com/alexisrolland/data-quality/wiki/Examples#freshness)
  * [Latency](https://github.com/alexisrolland/data-quality/wiki/Examples#latency)
  * [Validity](https://github.com/alexisrolland/data-quality/wiki/Examples#validity)

# Introduction
The objective of this framework is to provide a solution for data engineering teams to automate data quality checks on their data pipeline, capture data quality issues and trigger alerts in case of anomaly, regardless of the data sources they use.

![Data pipeline](https://github.com/alexisrolland/data-quality/blob/master/documentation/data_pipeline.png)

This framework has been developed as an internal project at [Ubisoft Entertainment](https://www.ubisoft.com) in order to measure and improve the data quality level of its Enterprise Data Platform. Its open source version has been reworked to remove technical dependencies with commercial softwares.

> A considerable amount of data quality research involves investigating and describing various categories of desirable attributes of data. These dimensions commonly include accuracy, correctness, currency, completeness and relevance. Nearly 200 such terms have been identified and there is little agreement in their nature [...] source: [Wikipedia](https://en.wikipedia.org/wiki/data_quality)

The data quality indicators computed by this framework aim to answer the following questions:
* Is all the necessary data present in the system?
* Is the data available at the time needed for its usage?
* Is the data compliant with expectations?
* Does the data reflect real world objects?

This translates into the following types of indicators:
<table><tr><th>Indicator Type</th><th>Description</th></tr>
<tr><td>Accuracy</td><td>Machine learning algorithms to detect outlying values. To be defined.</td></tr>
<tr><td>Completeness</td><td>Difference in percentage between a measure computed in the source system and the same measure computed in the target system.</td></tr>
<tr><td>Freshness</td><td>Difference in minutes between the current time stamp and the last updated time stamp in the target system.</td></tr>
<tr><td>Latency</td><td>Difference in minutes between the last updated time stamp in the source system and the last updated time stamp in the target system.</td></tr>
<tr><td>Validity</td><td>Number of records which are not compliant with business rules.</td></tr>
</table>

# Concepts & Definitions
## Data Model
![Data model](https://github.com/alexisrolland/data-quality/blob/master/documentation/data_model.png)

## Definitions
* [Indicator](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#indicator)
* [Data Source](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#data-source)
* [Batch](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#batch)
* [Session](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#session)
* [Event](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#event)
* [Status](https://github.com/alexisrolland/data-quality/wiki/Concepts-&-Definitions#status)

# Components & Architecture
## Architecture Diagram
![Architecture](https://github.com/alexisrolland/data-quality/blob/master/documentation/architecture.png)

## Python Modules
* [Database Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#database-module)
* [Indicator Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#indicator-module)
* [Event Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#event-module)
* [Data Quality Module](https://github.com/alexisrolland/data-quality/wiki/Components-&-Architecture#data-quality-module)