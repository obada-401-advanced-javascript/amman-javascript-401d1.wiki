# Data Modeling With NoSQL Data

## What is NoSQL?
SQL
“Normal” or “Traditional” databases like Postgres, SQL Server, Oracle and the like are “Relational”, in that they store data in rows and columns and link related records through a system of keys and pointers (Foreign Keys).

These databases are known for being highly structured. You create tables by identifying the columns, their data types, and rules. You Query the data using a special language (SQL - Structured Query Language) designed to bring all of that data together.

SQL Databases (RDS) are great for reporting or tabular data.

## NoSQL
A “NoSQL” database is based on document storage. For example, rather than have information about a user, their order history, etc in many tables that you have to join together, a Document database puts all of that information into One Record that you can retrieve very quickly, having all of the data you want at your disposal.

Typically, Document data is keyed by an ID, so it acts like an Object, letting you find records in O(1) time. Documents are not structure. They are pure JSON, storing and retrieving any data that you put into your JSON objects. This makes them Flexible, but unstructured, hence the name.

Document databases are great for “Read-Heavy” usage and frequent aggregations.

We will be using Mongo in this course to dive into NoSQL Systems.