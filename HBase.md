![](media/hbase_logo.png)

Source: [*Hadoop: The Definitive Guide*, Fourth Edition, by Tom White (O'Reilly). Copyright 2015 Tom White, 978-1-491-90163-2](http://shop.oreilly.com/product/0636920033448.do)

---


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

**Writing Policies**

* Client put request
* Data written at the end of **write-ahead log** wal which is used for recovering if server crashes.
* Once the data is written to the WAL, it is placed in the **MemStore**. Then, the put request acknowledgement returns to the client. The MemStore stores updates in memory as **sorted KeyValues**, the same as it would be stored in an HFile. There is one MemStore per column family. The updates are sorted per column family.
* When the MemStore accumulates enough data, the entire sorted set is written to a new **HFile** in HDFS. 
HBase uses multiple HFiles per column family, which contain the actual cells, or KeyValue instances.


**Delete policy in Hbase**

The Delete command doesn’t delete the value immediately. Instead, it marks the record for deletion. That is, a new  **tombstone** record is written for that value, marking it as deleted. The tombstone is used to indicate that the deleted value should no longer be included in Get or Scan results. 
Because **HFiles are immutable**, it’s not until a major compaction runs that these tombstone records are reconciled and space is truly recovered from deleted records.

**Compaction Types: Minor and Major Compaction**
* Minor Compaction
A minor compaction folds HFiles together, creating a larger HFile from multiple smaller HFiles.
* Major Compaction 
When a compaction operates over all HFiles in a column family in a given region, it’s called a major compaction. Upon completion of a major compaction, all HFiles in the column family are merged into a single file.

Major compactions are the only chance HBase has to clean up deleted records. Resolving a delete requires removing both the deleted record and the deletion marker. There’s no guarantee that both the record and marker are in the same HFile. A major compaction is the only time when HBase is guaranteed to have access to both of these entries at the same time.

Every time you perform an operation on a cell, HBase implicitly stores a new version.
Creating, modifying, and deleting a cell are all treated identically; they’re all new versions. By default, HBase stores only the last three versions: this is configurable per column family.
When a cell exceeds the maximum number of versions, the extra records are dropped during the next major compaction.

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