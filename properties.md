It's important to understand what's been done in the [`properties.txt`]((https://github.com/Finaxys/hadoop-tutorial/blob/master/properties.txt)) file and why the properties are there for. 

Lots of the lines on the file refer to the simulation parameters. The signification of those lines are explained in [this section](Atom-simulation-parameters).



The rest of the hadoop-tutorial properties are explained just below


### Simulation output choice
simul.output.file=false
simul.output.kafka=true
simul.output.hbase=false
simul.output.avro=false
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