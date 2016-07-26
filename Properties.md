
It's important to understand what's been done in the [`properties.txt`](https://github.com/Finaxys/hadoop-tutorial/blob/master/properties.txt) file and why the properties are there for. 

Lots of the lines on the file refer to the simulation parameters. The signification of those lines are explained in [this section](Atom-simulation-parameters).



**The rest of the hadoop-tutorial properties are explained just below:**

* [Simulation output choice](#simulation-output-choice)
* [Simulation ????](#simulation-)
* [Configuration file location for Hadoop and HBase](#configuration-file-location-for-hadoop-and-hbase)
* [HBase options](#hbase-options)
* [Avro storage file location](#avro-storage-file-location)
* [Parquet storage file location](#parquet-storage-file-location)
* [Kafka options](#kafka-options)

### Simulation output choice

| Propertie | Signification | Default value |
|---|---|---|
| simul.output.file | Boolean value to whether or not enable the local .log file output for the simulation | false |
| simul.output.kafka | Boolean value to whether or not enable Kafka output for the simulation | false |
| simul.output.hbase | Boolean value to whether or not enable HBase output for the simulation | false |
| simul.output.avro | Boolean value to whether or not enable Avro output for the simulation | false |

You need to set at least one to true to get a result or use parameters directly in the command interface when running `./atom-generate.sh`:

+ -file for local `.log` files
+ -kafka for Kafka
+ -hbase for HBase
+ -avro for Avro

As you will see later on in the scenarios sections, you will need to install each tool you want to use as output (additionnally to what's described as needed in the [[Prerequisites and Build]] section).
 

Questions : à quoi sert les commentés ? on peut les enlever ?
	#simul.output.file=simul.out



### Simulation ????

| Propertie | Signification | Default value |
|---|---|---|
| simul.worker | ???? | 10 |
| simul.flushRatio | ???? | 1000 |
| simul.bufferSize | ???? | 1000 |


### Configuration file location for Hadoop and HBase

| Propertie | Signification | Default value |
|---|---|---|
| hadoop.conf.core | The location of the Hadoop's configuration file `core-site.xml` | Not important |
| hadoop.conf.hdfs | The location of the Hadoop's configuration file `hdfs-site.xml` | Not important |
| hbase.conf.hbase | The location of the HBase's configuration file `hbase-site.xml` | Not important |

The default values are not important because you need to write the path of the files according to your local installations of Hadoop and HBase.

### HBase options

| Propertie | Signification | Default value |
|---|---|---|
| hbase.autoflush | ??? | false |
| hbase.stackputs | ??? | 1000 |
| hbase.table | ??? | trace |
| hbase.cf | ??? | cf |
| hbase.table.spark.result | ??? | SparkResult |


### Avro storage file location

| Propertie | Signification | Default value |
|---|---|---|
| dest.hdfs.avro | The default location where Avro format generated files will be stored in HDFS | /avro |



### Parquet storage file location

| Propertie | Signification | Default value |
|---|---|---|
| dest.hdfs.parquet | The default location where Parquet format generated files will be stored in HDFS | /parquet |


### Kafka option

| Propertie | Signification | Default value |
|---|---|---|
| kafka.topic | The name of the Kafka topic where Atom will publish the simulations data and from which any stream processing framework will read | atomTopic |
| kafka.quorum | ??? | localhost:2181 |
| bootstrap.kafka.servers | ??? | localhost:9092 |




