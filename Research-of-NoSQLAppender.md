Back to [home](https://github.com/Technolords/library-log4j2-elasticsearch/wiki) or [research](Research)

# Research: of NoSQLAppender

#### Index
- [Introduction](Research-of-NoSQLAppender#introduction)
- [Research](Research-of-NoSQLAppender#research)

## Introduction

As Elasticsearch falls under the category of NoSQL databases, this research is about using the existing support
of NoSQLAppenders.

See also:
- https://www.elastic.co/blog/found-elasticsearch-as-nosql
- https://logging.apache.org/log4j/2.x/manual/appenders.html#NoSQLAppender

## Research

A snippet of the *NoSQLAppender* section states:

> The NoSQLAppender writes log events to a NoSQL database using an internal lightweight provider interface. Provider implementations currently exist for MongoDB and Apache CouchDB, and writing a custom provider is quite simple.

A reference implementation is available:
- https://github.com/apache/logging-log4j2/blob/master/log4j-couchdb/src/main/java/org/apache/logging/log4j/couchdb/CouchDbProvider.java