In this scenario, we will use ATOM to generate log files, manually copy this files in HDFS and then run map reduce jobs on it.



## Prerequisites


#### Install Hadoop on your machine:

* [Linux](https://hadoop.apache.org/docs/r2.7.2/hadoop-project-dist/hadoop-common/SingleCluster.html)
* [OSX](https://amodernstory.com/2014/09/23/installing-hadoop-on-mac-osx-yosemite/)


#### Update `properties.txt`
You need to set up the good path to Hadoop configuration files.  
Here is the properties you need to change:

* hadoop.conf.core : the conf file is core-site.xml
* hadoop.conf.hdfs : the conf file is hdfs-site.xml

Here is my settings (just an example):
```
hadoop.conf.core=/usr/local/Cellar/hadoop/2.7.2/libexec/etc/hadoop/core-site.xml
hadoop.conf.hdfs=/usr/local/Cellar/hadoop/2.7.2/libexec/etc/hadoop/hdfs-site.xml
```




## Run Scenario 1 - Hadoop's HDFS and MapReduce

#### Generate Atom files simulation into AtomLogs/

* Update properties.txt to set your output choice to local file
	* `simul.output.file=true`
* You can update log4j2.xml to change output directory and rolling file strategy
* Run the command (from the project directory) that generates data
	* `./atom-generate.sh`

##### Copy generated data in HDFS

* Create working directories on HDFS
	* `$HADOOP_HOME/bin/hdfs dfs -mkdir /user/`
	* `$HADOOP_HOME/bin/hdfs dfs -mkdir /user/pierre`
	* `$HADOOP_HOME/bin/hdfs dfs -mkdir /user/pierre/input`
* Put Atom logs files on HDFS
	* `$HADOOP_HOME/bin/hdfs dfs -put AtomLogs/* /user/pierre/input/`

##### Small exercice :

* Look through admin interface created files in HDFS
* Check allocated bloc size
* Now try to find the files in the local file system and compare file size



