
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

| Property | Signification | Default value |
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

As you will see later on in the scenarios sections, you will need to install each tool you want to use as output (additionally to what's described as needed in the [[Prerequisites and Build]] section).
 

Questions : à quoi sert les commentés ? on peut les enlever ?
	#simul.output.file=simul.out



### Simulation ????

| Property | Signification | Default value |
|---|---|---|
| simul.worker | ATOM ceux qui vont générer els données de façon parralele | 10 |
| simul.flushRatio | Après combien de messages ATOM envoie les données | 1000 |
| simul.bufferSize | Combien de temps il garde les données en buffer avant de les flusher | 1000 |


### Configuration file location for Hadoop and HBase

| Property | Signification | Default value |
|---|---|---|
| hadoop.conf.core | The location of the Hadoop's configuration file `core-site.xml` | Not important |
| hadoop.conf.hdfs | The location of the Hadoop's configuration file `hdfs-site.xml` | Not important |
| hbase.conf.hbase | The location of the HBase's configuration file `hbase-site.xml` | Not important |

The default values are not important because you need to write the path of the files according to your local installations of Hadoop and HBase.

### HBase options

| Property | Signification | Default value |
|---|---|---|
| hbase.autoflush | Permet de gérer dans le code l'accumulation de données avant de flusher | false |
| hbase.stackputs | taille du buffer | 1000 |
| hbase.table | nom de la table | trace |
| hbase.cf | cf pour culumn family | cf |
| hbase.table.spark.result | Nom de la table qui contient le résultat des analyses de Spark (toujours avec le nom de la column family égal à cf) | SparkResult |


### Avro storage file location

| Property | Signification | Default value |
|---|---|---|
| dest.hdfs.avro | The default location where Avro format generated files will be stored in HDFS | /avro |



### Parquet storage file location

| Property | Signification | Default value |
|---|---|---|
| dest.hdfs.parquet | The default location where Parquet format generated files will be stored in HDFS | /parquet |


### Kafka option

| Property | Signification | Default value |
|---|---|---|
| kafka.topic | The name of the Kafka topic where Atom will publish the simulations data and from which any stream processing framework will read | atomTopic |
| kafka.quorum | ZooKeeper quorum pour Kafka | localhost:2181 |
| bootstrap.kafka.servers | Machines où il y a des instances de Kafka broker qui tournent | localhost:9092 |




