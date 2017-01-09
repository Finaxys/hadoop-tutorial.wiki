In this section, we talk about stream processing:  
* Kafka is there to ingest ATOM data as soon as it is produced
* Spark streaming will read the data from Kafka and process it as it is produced by ATOM
* Processed data is injected into HBase


Set Kafka as an output when launching the data generation (command line argument or parameter in the properties file).

Before launching data generation, be sure to run the Spark Streaming job in the [fr.finaxys.tutorials.utils.spark.streaming.KafkaStreamingRequester](https://github.com/Finaxys/hadoop-tutorial/blob/master/src/main/java/fr/finaxys/tutorials/utils/spark/streaming/KafkaStreamingRequester.java) class.