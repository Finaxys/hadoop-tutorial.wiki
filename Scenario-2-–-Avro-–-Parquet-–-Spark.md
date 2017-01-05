In this scenario, we see how to generate data in Avro format, translate this data into Parquet format and run Spark analysis on the Parquet formatted data.




**Table of Contents**



# Avro

### Overview

In the first step of this scenario, the application generates data, translates it into Avro format and stores it in HDFS.  

To enable it, you must update `properties.txt` and set your output choice to Avro : `simul.output.avro=true`.  
The data will be stored in HDFS according to the path specified by the parameter `dest.hdfs.avro` (still in the `properties.txt` file). By default, it's set to `/avro`.  

The application uses the `fr.finaxys.tutorials.utils.avro.AvroInjector` class to write data in Avro format.



### Avro and its Schemas

As you know, Avro relies on its schema-based system and uses JSON format to declare the data structures.  
Those stuctures are declared in the `avro/` folder at the project root: each structure has a dedicated `.avsc` file.  

Then, the application must be able to read the schemas. Here, we use Avro to translate the schemas in auto-generated classes.  
Those classes are already generated for you and are located in the `src/main/java/fr/finaxys/tutorials/utils/avro/models` folder.  

We generated them using the following command

```
java -jar ~/.m2/repository/org/apache/avro/avro-tools/1.7.7/avro-tools-1.7.7.jar compile schema avro/* src/main/java/
```

The `~/.m2` directory is the default location for the Maven local repository. This is a local folder that is used to store all your project’s dependencies (plugin jars and other files which are downloaded by Maven). When you build a Maven project, all dependency files will be stored in your Maven local repository.

As you can see in the `pom.xml` file, we've included the `avro-tools` dependency to the project, dependency that is used here to generated one java class for each Avro schema.


# Parquet

Once Avro data is generated, we can translate it into Parquet format using a Map job (whithout the reduce phase).

Like with Avro, you will find the `dest.hdfs.parquet` property in the `properties.txt` file that is here to define the path were Parquet formatted data will be stored in HDFS. By default, it is set to `/parquet`.


To generate Parquet data from Avro files, run the following command [ERROR see this file](Bugs-and-Fixes)

```
$HADOOP_HOME/bin/hadoop jar target/hadoop-tutorial-0.2-SNAPSHOT.jar fr.finaxys.tutorials.utils.parquet.AvroParquetConverter
```

If you get this bug : Exception in thread "main" java.lang.SecurityException: Invalid signature file digest for Manifest main attributes

You can add this configuration in pom.xml 

 `<configuration>`
   `  <filters>`
         `<filter>`
             `<artifact>*:*</artifact>`
             `<excludes>`
                `<exclude>META-INF/*.SF</exclude>`
                `<exclude>META-INF/*.DSA</exclude>`
                 `<exclude>META-INF/*.RSA</exclude>`
             `</excludes>`
         `</filter>`
     `</filters>`
     `<!-- Additional configuration. -->`
 `</configuration>`




We use `$HADOOP_HOME/bin/hadoop` so that the command is run from the HDFS root path allowing the `/avro` path to be valid. Othewise, it will look at `/avro` in the local filesystem and throw an exception.


Solution : essayer de mettre mapreduce.tar.gz sur HDFS pour que YARN puisse trouver la dépendance MapReduce

exemple
`hdfs dfs -copyFromLocal /usr/hdp/2.3.2.0-2950/hadoop/mapreduce.tar.gz /hdp/apps/2.3.2.0-2950/mapreduce/`


---
WHAT IS THIS FOR ???? Is it needed to run the command above ??

to launch or compile the Avro Parquet Converter (MapReduce Job)

cp ~/.m2/repository/org/apache/avro/avro-mapred/1.7.7/avro-mapred-1.7.7-hadoop2.jar ~/.m2/repository/org/apache/avro/avro-mapred/1.7.7/avro-mapred-1.7.7.jar

Sert a rien peut être

---
