It's important to understand what's been done in the [`properties.txt`](https://github.com/Finaxys/hadoop-tutorial/blob/master/properties.txt) file and why the properties are there for. 

Lots of the lines on the file refer to the simulation parameters. The signification of those lines are explained in [this section](Atom-simulation-parameters).



The rest of the hadoop-tutorial properties are explained just below.


### Simulation output choice

| Propertie | Signification | Default value |
|---|---|---|
| simul.output.file | Boolean value to whether or not enable the local .log file output for the simulation | false |
| simul.output.kafka | Boolean value to whether or not enable Kafka output for the simulation | false |
| simul.output.hbase | Boolean value to whether or not enable HBase output for the simulation | false |
| simul.output.avro | Boolean value to whether or not enable Avro output for the simulation | false |

You need to set at least one to true to get a result or use parameters directly in the command interface when running `./atom-generate.sh`:
	- -file for local `.log` files
	- -kafka for Kafka
	- -hbase for HBase
	- -avro for Avro

As you will see later on in the scenarios sections, you will need to install each tool you want to use as output additionnally to what's described as needed in the [[Prerequisites]] section.


simul.output.file=false
simul.output.kafka=true
simul.output.hbase=false
simul.output.avro=false
 



Questions : à quoi sert les commentés ? on peut les enlever ?
	#simul.output.file=simul.out



### Simulation ????
simul.worker=10
simul.flushRatio=1000
simul.bufferSize=1000

### Configuration file location for Hadoop and HBase
hadoop.conf.core=/usr/local/Cellar/hadoop/2.7.2/libexec/etc/hadoop/core-site.xml
hadoop.conf.hdfs=/usr/local/Cellar/hadoop/2.7.2/libexec/etc/hadoop/hdfs-site.xml
hbase.conf.hbase=/usr/local/Cellar/hbase/1.2.2/conf/hbase-site.xml
hbase.table=trace
hbase.table.spark.result=SparkResult
hbase.cf=cf

### HBase options
hbase.autoflush=false
hbase.stackputs=1000

### Avro storage file location
dest.hdfs.avro=/avro

### Parquet storage file location
dest.hdfs.parquet=/parquet

### Kafka option
kafka.topic=atomTopic
kafka.quorum=localhost:2181
bootstrap.kafka.servers=localhost:9092


| Propertie | Signification | Default value |
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |