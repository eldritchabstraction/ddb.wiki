# Overview
Like most theoretical implementations, dbs have tradeoffs. The CAP theorem states that any db solution cannot represent more than two elements of:
- consistency: all dbs have the same data
- availability: all dbs can read and write
- partition tolerance: all dbs can work despite disconnectivity

![ddb tradeoffs](https://github.com/eldritchabstraction/ddb/blob/master/docs/images/ddb_tradeoff_triangle.png?raw=true)

# Motivation: NoSQL versus SQL

Conventionally, SQL dbs have poor horizontal scaling. NoSQL dbs improve horizontal scalability.