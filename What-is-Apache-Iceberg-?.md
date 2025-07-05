Welcome to the What-is-Apache-Iceberg-And-why-is-everyone-talking-about-it- wiki!

At its core, Apache Iceberg is an open table format for huge analytic datasets.

Think of it as a set of rules and a library that brings the reliability and structure of a traditional database to the massive, low-cost world of data lakes (like Amazon S3, Google Cloud Storage, or HDFS).

Historically, we had two extremes:

Data Warehouse: Highly structured, reliable, and easy to query, but expensive and rigid.
Data Lake: Incredibly scalable and cheap for storing vast amounts of data, but often became a "data swamp"—chaotic, unreliable, and difficult to manage. Simple tasks like updating a record or changing a table's schema were nearly impossible to do safely.
Iceberg was created at Netflix to fix the problems of the data lake. It doesn't replace your storage (like S3) or your query engines (like Spark or Flink); it sits in the middle and manages your data on the storage, making it behave like a proper database table.

It achieves this through a clever metadata system that tracks every file in the table. Its key features are:

ACID Transactions: Iceberg allows you to safely perform atomic commits. This means a write operation (like adding, deleting, or updating data) either succeeds completely or fails completely, never leaving your table in a corrupt or inconsistent state.
Full Schema Evolution: You can safely add, drop, rename, or reorder columns in a table without rewriting all the data files. Old queries will still work on old data, and new queries will see the new schema.
Time Travel and Versioning: Every change to an Iceberg table creates a new "snapshot." This allows you to query the exact state of your table from a previous point in time, which is invaluable for rollbacks, debugging, and reproducible reports.
Performance Optimization: Iceberg's metadata tracks statistics about the data in each file (e.g., min/max values for columns). Query engines can use this information to skip reading irrelevant files, dramatically speeding up queries.
