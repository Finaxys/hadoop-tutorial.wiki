In this scenario, we see how to generate data in Avro format, translate this data into Parquet format and run Spark analisys on the Parquet formatted data.

the application will use the `fr.finaxys.tutorials.utils.avro.AvroInjector` class to write data in Avro format.  
The output will be stored 


**Table of Contents**



# Avro

In the first step of this scenarion, the application generates data, translates it into Avro format and stores it in HDFS.  

To enable it, you must update `properties.txt` and set your output choice to Avro : `simul.output.avro=true`.  
The data will be stored in HDFS according to the path specified by the parameter `dest.hdfs.avro` (still in the `properties.txt` file). By default, it's set to `/avro`.
