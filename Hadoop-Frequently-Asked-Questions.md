* **Hbase vs HDFS**

Hbase is the best choise for random access. Because data is stored by timestamp, it doesnt need to scan through all of the data from last month, last year to display data of last week.

* **What are catalog tables in Hbase?**

The catalog tables in Hbase maintain the metadata information. They are named as −ROOT− and .META. The −RROT− table stores information about location of .META table and the .META table holds information about all regions and their locations.

* **Explain deletion in Hbase? Mention what are the three types of tombstone markers?**
  
When you delete the cell in Hbase, the data is not actually deleted but a tombstone marker is set, making the deleted cells invisible.  Hbase deleted are actually removed during compactions.

Three types of tombstone markers are there:
* Version delete marker: For deletion, it marks a single version of a column
* Column delete marker: For deletion, it marks all the versions of a column
* Family delete marker: For deletion, it marks of all column for a column family

* **What is Rack Awarness ?**

Rack Awarness  is the act of NOT putting replicated block in the same rak ( a set of datanodes of server).

* **what is Hadoop2 Fedaration ?**

* **What is Hadoop 2 High Availability ?**

* **RDD vs DataFrame vs DataSet**
 
 