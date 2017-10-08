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

# Getting Started
Skip the bla bla and run your data quality indicators immediately by following the [getting started tutorial](https://github.com/alexisrolland/data-quality/wiki/Getting-Started). However, for a better understanding of the framework, its concepts and how it works, we recommend you refer to the documentation below.

# Concepts
## Data Model
![Data model](https://github.com/alexisrolland/data-quality/blob/master/documentation/data_model.png)

## Definitions
* [Indicator](https://github.com/alexisrolland/data-quality/wiki/Concepts#indicator)
* [Data Source](https://github.com/alexisrolland/data-quality/wiki/Concepts#data-source)
* [Batch](https://github.com/alexisrolland/data-quality/wiki/Concepts#batch)
* [Session](https://github.com/alexisrolland/data-quality/wiki/Concepts#session)
* [Event](https://github.com/alexisrolland/data-quality/wiki/Concepts#event)
* [Status](https://github.com/alexisrolland/data-quality/wiki/Concepts#status)

# Components
## Architecture Diagram
![Architecture](https://github.com/alexisrolland/data-quality/blob/master/documentation/architecture.png)

## Python Modules
* [Database Module](https://github.com/alexisrolland/data-quality/wiki/Components#database-module)
* [Data Source Module](https://github.com/alexisrolland/data-quality/wiki/Components#data-source-module)
* [Batch Owner Module](https://github.com/alexisrolland/data-quality/wiki/Components#batch-owner-module)
* [Indicator Module](https://github.com/alexisrolland/data-quality/wiki/Components#indicator-module)
* [Event Module](https://github.com/alexisrolland/data-quality/wiki/Components#event-module)
* [Data Quality Module](https://github.com/alexisrolland/data-quality/wiki/Components#data-quality-module)

# Examples