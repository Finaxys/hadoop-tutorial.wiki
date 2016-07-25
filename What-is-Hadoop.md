![](media/Apache_Hadoop_Elephant.jpg)

---  

**We strongly encourage you to read [*Hadoop: The Definitive Guide*](http://shop.oreilly.com/product/0636920033448.do) to get a complete understanding of Hadoop.**  
**You may also go to the [Official documentation](https://hadoop.apache.org/docs/r2.7.2/index.html) for all informations and details.**  
**And here is an interesting post: [Hadoop architectural overview](https://www.datadoghq.com/blog/hadoop-architecture-overview/).**

---

**Apache Hadoop** is an open-source software framework for **distributed storage** and **distributed processing** of very large data sets on computer clusters built from [commodity hardware](https://en.wikipedia.org/wiki/Commodity_computing). All the modules in Hadoop are designed with a fundamental assumption that **hardware failures are common and should be automatically handled by the framework**.

The core of Apache Hadoop consists of a **storage part**, known as **Hadoop Distributed File System ([[HDFS]])**, and a **processing part** called **[[MapReduce]]**.  
Hadoop splits files into large blocks and distributes them across nodes in a cluster. To process data, Hadoop transfers packaged code for nodes to process in parallel based on the data that needs to be processed. This approach takes advantage of data locality — nodes manipulating the data they have access to — to allow the dataset to be processed faster and more efficiently than it would be in a more conventional supercomputer architecture that relies on a parallel file system where computation and data are distributed via high-speed networking.

The base Apache Hadoop framework is composed of the following modules:

* Hadoop Common – contains libraries and utilities needed by other Hadoop modules
* Hadoop Distributed File System ([[HDFS]]) – a distributed file-system that stores data on commodity machines, providing very high aggregate bandwidth across the cluster
* Hadoop [[YARN]] – a resource-management platform responsible for managing computing resources in clusters and using them for scheduling of users' applications;
* Hadoop [[MapReduce]] – an implementation of the MapReduce programming model for large scale data processing.


# Hadoop ecosystem
The term Hadoop has come to refer not just to the base modules above, but also to the ecosystem, or collection of additional software packages that can be installed on top of or alongside Hadoop.

Here is a non exhaustive list:

* [Apache Pig](https://en.wikipedia.org/wiki/Pig_(programming_tool))
* [Apache Hive](https://en.wikipedia.org/wiki/Apache_Hive)
* [Apache HBase](https://en.wikipedia.org/wiki/Apache_HBase)
* [Apache Phoenix](https://en.wikipedia.org/wiki/Apache_Phoenix)
* [Apache Spark](https://en.wikipedia.org/wiki/Apache_Spark)
* [Apache ZooKeeper](https://en.wikipedia.org/wiki/Apache_ZooKeeper)
* [Cloudera Impala](https://en.wikipedia.org/wiki/Cloudera_Impala)
* [Apache Flume](https://en.wikipedia.org/wiki/Apache_Flume)
* [Apache Sqoop](https://en.wikipedia.org/wiki/Sqoop)
* [Apache Oozie](https://en.wikipedia.org/wiki/Apache_Oozie)
* [Apache Storm](https://en.wikipedia.org/wiki/Storm_(event_processor))
* [Apache Flink](https://flink.apache.org/)



---
Source : https://en.wikipedia.org/wiki/Apache_Hadoop