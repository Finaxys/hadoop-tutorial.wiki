In this scenario, we will use ATOM to generate log files, manually copy this files in HDFS and then run map reduce jobs on it.


**Table of Contents**

* [Prerequisites](#prerequisites)
	* [Install Hadoop on your machine in pseudo-distributed mode](#install-hadoop-on-your-machine-in-pseudodistributed-mode)
	* [Update `properties.txt`](#update-properties.txt)
	* [Environment variable for Hadoop](#environment-variable-for-hadoop)
	* [Check that Hadoop runs](#check-that-hadoop-runs)
	* [Format HDFS](#format-hdfs)
	* [Starting Hadoop](#starting-hadoop)
	* [Check that Hadoop (HDFS and YARN) is running](#check-that-hadoop-hdfs-and-yarn-is-running)
		* [Web Interfaces](#web-interfaces)
	* [Stoping Hadoop](#stoping-hadoop)

* [Run Scenario 1 - Hadoop's HDFS and MapReduce](#run-scenario-1---hadoops-hdfs-and-mapreduce)
	* [Generate Atom files simulation into `AtomLogs/`](#generate-atom-files-simulation-into-atomlogs)
	* [Copy generated data in HDFS](#copy-generated-data-in-hdfs)
		* [Small exercice](#small-exercice)
	* [Execute MapReduce jobs](#execute-mapreduce-jobs)
		* [TraceCount](#tracecount)
		* [AgentPosition](#agentposition)
	* [MapReduce Exercices - Implement your own MapReduce jobs](#mapreduce-exercices---implement-your-own-mapreduce-jobs)
		* [Exercice 1](#exercice-1)
		* [Exercice 2](#exercice-2)

* [Stop the Application and Clean Data](#stop-the-application-and-clean-data)
	* [Clean Data](#clean-data)
	* [Stop YARN and HDFS](#stop-yarn-and-hdfs)


# Prerequisites


### Install Hadoop on your machine in pseudo-distributed mode

* [Linux](https://hadoop.apache.org/docs/r2.7.2/hadoop-project-dist/hadoop-common/SingleCluster.html)
* [OSX](https://amodernstory.com/2014/09/23/installing-hadoop-on-mac-osx-yosemite/)


### Update `properties.txt`
You need to set up the good path to Hadoop configuration files.  

Here is the properties you need to change:

* hadoop.conf.core : the conf file is core-site.xml
* hadoop.conf.hdfs : the conf file is hdfs-site.xml

Here is my settings (just an example):

```
hadoop.conf.core=/usr/local/Cellar/hadoop/2.7.2/libexec/etc/hadoop/core-site.xml
hadoop.conf.hdfs=/usr/local/Cellar/hadoop/2.7.2/libexec/etc/hadoop/hdfs-site.xml
```


### Environment variable for Hadoop
This is not mandatory but it does simplify things.  
Just set up an environment variable for your Hadoop installation folder and then add it to your path.

For example, here is mine:

``` bash
# Setting up Hadoop environment variable
export HADOOP_HOME="/usr/local/Cellar/hadoop/2.7.2"
# Adding it to the PATH
export PATH=$PATH:$HADOOP_HOME/sbin/
export PATH=$PATH:$HADOOP_HOME/bin/
```


### Check that Hadoop runs

Type the following command

```
hadoop version
```

You should have an output looking like this:

```
Hadoop 2.7.2
Subversion https://git-wip-us.apache.org/repos/asf/hadoop.git -r b165c4fe8a74265c792ce23f546c64604acf0e41
Compiled by jenkins on 2016-01-26T00:08Z
Compiled with protoc 2.5.0
From source with checksum d0fda26633fa762bff87ec759ebe689c
This command was run using /usr/local/Cellar/hadoop/2.7.2/libexec/share/hadoop/common/hadoop-common-2.7.2.jar
```


### Format HDFS

Before we can run Hadoop we first need to format the HDFS using

```
hdfs namenode -format
```


### Starting Hadoop

We just have to run shell scripts provided by Hadoop.  

If you've added $HADOOP_HOME to your PATH, just type

```
start-dfs.sh
start-yarn.sh
```

Otherwise, give the full path to the shell scrips located in the `sbin` folder.  
Example: `/usr/local/Cellar/hadoop/2.6.0/sbin/start-dfs.sh`


### Check that Hadoop (HDFS and YARN) is running
Type the `jps` command in your terminal and you should see this output

```
> jps

46516 SecondaryNameNode -- This is a HDFS component
46853 Jps
17384
46395 DataNode 			-- This is a HDFS component
46683 ResourceManager   -- This is a YARN component
46255 NameNode          -- This is a HDFS component
46783 NodeManager		-- This is a YARN component
```


#### Web Interfaces

* Hadoop 	-->  	[http://localhost:50070](http://localhost:50070)
* YARN 		--> 	[http://localhost:8088/cluster](http://localhost:8088/cluster)

### Stoping Hadoop

```
stop-yarn.sh
stop-dfs.sh
```


















# Run Scenario 1 - Hadoop's HDFS and MapReduce

### Generate Atom files simulation into `AtomLogs/`

* Update `properties.txt` to set your output choice to local file
	* `simul.output.file=true`
* You can update log4j2.xml to change output directory and rolling file strategy
	* By default, files will be written in `../AtomLogs/` directory
* Run the command (from the project directory) that generates data
	* `./atom-generate.sh`

### Copy generated data in HDFS

* Create working directories on HDFS
	* `$HADOOP_HOME/bin/hdfs dfs -mkdir /user/`
	* `$HADOOP_HOME/bin/hdfs dfs -mkdir /user/pierre`
	* `$HADOOP_HOME/bin/hdfs dfs -mkdir /user/pierre/input`
* Put Atom logs files on HDFS
	* `$HADOOP_HOME/bin/hdfs dfs -put AtomLogs/* /user/pierre/input/`

#### Small exercice

* Look through admin interface created files in HDFS
* Check allocated bloc size
* Now try to find the files in the local file system and compare file size



### Execute MapReduce jobs

MapReduce jobs java source files can be found in [/src/main/java/](https://github.com/Finaxys/hadoop-tutorial/tree/master/src/main/java)

#### TraceCount

This MapReduce job .................  
The source file path is `hadoop-tutorial/src/main/java/TraceCount.java`.


Execute the MapReduce job (the process will be logging information on itself on the terminal)

```
$HADOOP_HOME/bin/hadoop jar target/hadoop-tutorial-0.2-SNAPSHOT.jar TraceCount /user/pierre/input /user/pierre/tracecount
```

Display result

```
$HADOOP_HOME/bin/hdfs dfs -cat /user/pierre/tracecount/part-r-00000
```


#### AgentPosition

This MapReduce job .................  
The source file path is `hadoop-tutorial/src/main/java/AgentPosition.java`.

Execute the MapReduce job (the process will be logging information on itself on the terminal)

```
$HADOOP_HOME/bin/hadoop jar target/hadoop-tutorial-0.2-SNAPSHOT.jar AgentPosition /user/pierre/input/ /user/pierre/agentposition
```

Display result

```
$HADOOP_HOME/bin/hdfs dfs -cat /user/pierre/agentposition/part-r-00000
```





### MapReduce Exercices - Implement your own MapReduce jobs

#### Exercice 1
Implement a  MapReduce function which calculate the volume of order for each order book

Calculate agent position per day (Join example) [help] : c'est juste après l'exercice 1 mais à quoi ça sert ? A donner un exemple de JOIN dans MapReduce ?

```
-- Execute command
$HADOOP_HOME/bin/hadoop jar target/hadoop-tutorial-0.2-SNAPSHOT.jar LeftOrder /user/pierre/input/ /user/pierre/leftorder
-- Display result
$HADOOP_HOME/bin/hdfs dfs -cat /user/pierre/leftorder/part-r-00000
```

#### Exercice 2
Implement a  MapReduce function which calculate the volume of executed order for each order book







# Stop the Application and Clean Data

### Clean Data

```
$HADOOP_HOME/bin/hdfs dfs -rm -r /user/pierre/agentposition
$HADOOP_HOME/bin/hdfs dfs -rm -r /user/pierre/tracecount
$HADOOP_HOME/bin/hdfs dfs -rm -r /user/pierre/leftorder
```
    
### Stop YARN and HDFS

```
$HADOOP_HOME/sbin/stop-yarn.sh
$HADOOP_HOME/sbin/stop-dfs.sh
```










