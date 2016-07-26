Has explained in the [[Home]] page we use ATOM to generate a semi-structured market dataset.  
This dataset will then be used in different big data framework for storage, streaming and processing (both batch and streaming processing).


####Here is a diagram summarizing the different scenarios workflows:

![](media/hadoop-tutorial-overview.png)



As you can see, there is four different scenarios depending on which choice you make in the *Data Production and Storage* phase.

* The first scenario allows you to generate and store data manually
	- ATOM will generate `.log` files that are plain text files
	- You will then need to manually copy this files in your HDFS directory
	- And finally, you'll be able to run MapReduce jobs on it
* In the second scenario, we use different formats with AVRO and PARQUET
	- We show you how to generate data in AVRO format
	- There is also a Map job that translate AVRO formatted data into PARQUET formatted data
	- You'll then be able to run Spark batch on the PARQUET formatted data
* The third scenario uses HBase
	- ATOM data is directly stored by HBase which uses HDFS as its underlying storage system
	- You'll be able to test MapReduce jobs, Spark batch and Spark streaming on HBase
* The fourth scenario is meant to introduce stream processing
	- Kafka is there to ingest ATOM data as soon as it is produced
	- Spark streaming will read the data from Kafka and process it as it is produced by ATOM





#### These four scenarios are covered with more details in the following sections:

* [HDFS and MapReduce](scenario-1-–-hdfs-and-mapreduce)
* [Avro, Parquet and Spark](Scenario-2-–-Avro-–-Parquet-–-Spark)
* [HBase with MapReduce, Spark and Spark streaming](Scenario-3-–-Hbase-–-MapReduce-–-Spark-batch-and-streaming)
* [Kafka and Spark streaming](Scenario-4-–-Kafka-and-Spark-streaming)
