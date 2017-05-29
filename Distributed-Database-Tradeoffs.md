# Overview
Like most theoretical implementations, dbs have tradeoffs. The CAP theorem states that any db solution cannot represent more than two elements of:
- consistency: all dbs have the same data
- availability: all dbs can read and write
- partition tolerance: all dbs can work despite disconnectivity

![ddb tradeoffs](https://github.com/eldritchabstraction/ddb/blob/master/docs/images/ddb_tradeoff_triangle.png?raw=true)

# Motivation: NoSQL versus SQL

Conventionally, SQL dbs have poor horizontal scaling. SQL dbs don't have mechanics to deal with network partitioning. NoSQL dbs improve horizontal scalability, but as a result need to give up consistency (by responding with poor or erroneous data) or give up availability (by not responding until all dbs are reconnected).

# Motivation: Data models

- relational: support ACID (atomicity, consistency, isolation, durability)
- key-value: everything is based on key pairs
- column-oriented: still use tables, no joins (ELDR: needs work here)
- document-oriented: store structured documents, no joins, good for mapping to OOP (ELDR: needs work here)

# References
<http://blog.nahurst.com/visual-guide-to-nosql-systems>

# TOREAD

<https://www.tutorialspoint.com/cassandra/cassandra_data_model.htm>