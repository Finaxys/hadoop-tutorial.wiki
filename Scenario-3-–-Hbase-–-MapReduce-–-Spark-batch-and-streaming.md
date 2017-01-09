In this section, we store generated data directly in HBase.  
To do this, just specify HBase as an output when launching the data generation (command line argument or parameter in the properties file).


Once the data is in HBase, several actions are possible.

**MapReduce job on HBase**  
Run the [fr.finaxys.tutorials.utils.hbase.AgentPosition](https://github.com/Finaxys/hadoop-tutorial/blob/master/src/main/java/fr/finaxys/tutorials/utils/hbase/AgentPosition.java) class.

**Spark batch job**  
Run the [fr.finaxys.tutorials.utils.spark.batch.HBaseSparkRequester](https://github.com/Finaxys/hadoop-tutorial/blob/master/src/main/java/fr/finaxys/tutorials/utils/spark/batch/HBaseSparkRequester.java) class.


**Spark streaming job**  
Run the [fr.finaxys.tutorials.utils.spark.streaming.HBaseStreamingRequester](https://github.com/Finaxys/hadoop-tutorial/blob/master/src/main/java/fr/finaxys/tutorials/utils/spark/streaming/HBaseStreamingRequester.java) class.


