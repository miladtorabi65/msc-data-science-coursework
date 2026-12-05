# Data Management Coursework

This coursework compares relational and document database approaches using the 2023 Billionaires Statistics dataset.

## Projects

### Relational Databases

The [relational-databases](/relational-databases) project preprocesses the source data with Python and pandas, splits it into country, city, and billionaire tables, and loads it into PostgreSQL. The assignment demonstrates table creation, CSV import, primary and foreign key relationships, joins, views, materialized views, aggregation, filtering, and analytical SQL queries.

**Technologies:** PostgreSQL, SQL, Python, pandas, Jupyter Notebook, CSV

### Document Databases

The [document-databases](/document-databases) project converts the same dataset into JSON documents and works with MongoDB. It uses Docker for a local MongoDB instance, MongoDB Compass for database management, and `mongosh` for queries with MongoDB aggregation pipelines.

**Technologies:** MongoDB, Docker, MongoDB Compass, mongosh, Python, pandas, Jupyter Notebook, JSON, CSV
