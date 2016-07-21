![](media/hbase_logo.png)


**Table of Contents**
* [Quick Introduction](#quick-introduction)
* [HBase Key Concepts](#hbase-key-concepts)
* [Understanding With Figures](#understanding-with-figures)
	* [HBase Physical Architecture](#hbase-physical-architecture)
	* [HBase Logical Architecture](#hbase-logical-architecture)
	* [HBase Logical Data Model](#hbase-logical-data-model)
* [Further Reading](#further-reading)
	* [HBase Official Documentation](https://hbase.apache.org/book.html)
	* [HBase Presentation and Tutorial by TutorialsPoint](http://www.tutorialspoint.com/hbase/)
	* [HBase Presentation and Tutorial by HortonWorks](http://hortonworks.com/apache/hbase/)

# Quick Introduction

HBase is a distributed column-oriented database built on top of HDFS. HBase is the Hadoop application to use when you require real-time read/write random access to very large datasets.

HBase is built from the ground up to scale linearly just by adding nodes. HBase is not relational and does not support SQL, but given the proper problem space, it is able to do what an RDBMS cannot: host very large, sparsely populated tables on clusters made from commodity hardware.



# HBase Key Concepts
**« Wide-Column » store: every row contains a set of key/value pairs**
* Tables are namespaces
* Row columns are grouped into *column families*. All column family members have a common prefix (the name of the column family)

**Each row is identified by a RowKey**
* Row keys are byte arrays (theoretically, anything can serve as a row key)
* Table rows are sorted by row key (aka the table's primary key)
* All table accesses are via the primary key
* Guarantees low-latency access to data

**Each cell is versioned**
* By default, their version is a timestamp auto-assigned by HBase at the time of the cell insertion




**Four main action in the API**
* Get --> used to retrieve a row
* Put --> used to put values in cells
* Delete --> used to perform Delete operations on a single row
* Scan --> used to scan all rows in a table (you can specify where to start and where to end the scan)

**Master <-> Slave architecture**
* Master is *HMaster*
* Slaves are known as *RegionServer*
* RegionServers store multiple regions
* Tables are distributed on multiple regions in *HFiles*


# Understanding With Figures

## HBase Physical Architecture
![](media/hbase-physical-architecture.png)

## HBase Logical Architecture
![](media/hbase-logical-architecture.png)

## HBase Logical Data Model
![](media/hbase-logical-data-model.png)


# Further Reading
* [HBase Official Documentation](https://hbase.apache.org/book.html)
* [HBase Presentation and Tutorial by TutorialsPoint](http://www.tutorialspoint.com/hbase/)
* [HBase Presentation and Tutorial by HortonWorks](http://hortonworks.com/apache/hbase/)


---
Source: [*Hadoop: The Definitive Guide*, Fourth Edition, by Tom White (O'Reilly). Copyright 2015 Tom White, 978-1-491-90163-2](http://shop.oreilly.com/product/0636920033448.do)