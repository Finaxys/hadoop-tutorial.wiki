[[FAQ Hadoop](FAQ Hadoop)]

# FAQ Big Data :

### Question: 
Ambari ne fonctionne plus ( les services ne se lancent plus ) après le formatage du namenode, pourquoi ?

### Erreurs:
`2015-10-09 17:23:14,726 [CRITICAL] [AMBARI_METRICS] [ams_metrics_collector_process] (Metrics Collector Process) Connection failed: [Errno 111] Connection refused to 0.0.0.0:6188`

`2015-10-09 17:23:17,254 [CRITICAL] [ZOOKEEPER] [zookeeper_server_process] (ZooKeeper Server Process) Connection failed: [Errno 111] Connection refused to master01.cl02.sr.private:2181`

`2015-10-09 17:23:17,255 [CRITICAL] [AMBARI_METRICS] [ams_metrics_monitor_process] (Metrics Monitor Status) Ambari Monitor is NOT running on master01.cl02.sr.private`

`2015-10-09 17:23:17,280 [CRITICAL] [AMBARI_METRICS] [metrics_monitor_process_percent] (Percent Metrics Monitors Available) affected: [1], total: [3]`

`2015-10-09 17:23:31,476 [CRITICAL] [YARN] [yarn_app_timeline_server_webui] (App Timeline Web UI) Connection failed to http://worker01.cl02.sr.private:8188 (<urlopen error [Errno 111] Connection refused>)`

`2015-10-09 17:23:31,476 [CRITICAL] [HDFS] [secondary_namenode_process] (Secondary NameNode Process) Connection failed to http://worker01.cl02.sr.private:50090 (<urlopen error [Errno 111] Connection refused>)`

`2015-10-09 17:23:31,477 [CRITICAL] [YARN] [yarn_resourcemanager_webui] (ResourceManager Web UI) Connection failed to http://worker01.cl02.sr.private:8088 (<urlopen error [Errno 111] Connection refused>)`

`2015-10-09 17:23:31,477 [UNKNOWN] [YARN] [nodemanager_health_summary] (NodeManager Health Summary) <urlopen error [Errno 111] Connection refused>`

`2015-10-09 17:23:51,579 [CRITICAL] [AMBARI_METRICS] [ams_metrics_monitor_process] (Metrics Monitor Status) Ambari Monitor is NOT running on worker01.cl02.sr.private`

`2015-10-09 17:23:51,580 [CRITICAL] [ZOOKEEPER] [zookeeper_server_process] (ZooKeeper Server Process) Connection failed: [Errno 111] Connection refused to worker01.cl02.sr.private:2181`

`2015-10-09 17:23:51,595 [WARNING] [ZOOKEEPER] [zookeeper_server_process_percent] (Percent ZooKeeper Servers Available) affected: [2], total: [3]`

`2015-10-09 17:24:11,516 [CRITICAL] [AMBARI_METRICS] [ams_metrics_monitor_process] (Metrics Monitor Status) Ambari Monitor is NOT running on worker02.cl02.sr.private`

`2015-10-09 17:24:11,516 [CRITICAL] [AMBARI_METRICS] [ams_metrics_collector_hbase_master_process] (Metrics Collector - HBase Master Process) Connection failed: [Errno 111] Connection refused to worker02.cl02.sr.private:61310`

`2015-10-09 17:24:11,517 [CRITICAL] [ZOOKEEPER] [zookeeper_server_process] (ZooKeeper Server Process) Connection failed: [Errno 111] Connection refused to worker02.cl02.sr.private:2181`

`2015-10-09 17:24:11,517 [CRITICAL] [AMBARI_METRICS] [ams_metrics_collector_zookeeper_server_process] (Metrics Collector - ZooKeeper Server Process) Connection failed: [Errno 111] Connection refused to worker02.cl02.sr.private:61181`

`2015-10-09 17:24:11,540 [CRITICAL] [ZOOKEEPER] [zookeeper_server_process_percent] (Percent ZooKeeper Servers Available) affected: [3], total: [3]`

`2015-10-09 17:24:24,104 [UNKNOWN] [HDFS] [namenode_directory_status] (NameNode Directory Status) [Alert][namenode_directory_status] Unable to extract JSON from JMX response`

### Réponse: 
Le formatage du namenode est insuffisant, il faut aussi formater tous les composants déjà déployés et qui dépendent du namenode (datanodes, zookeeper et HBase) .

Après la commande : 
     `sudo -u hdfs hdfs namenode -format` 

1-Arrêter tous les services lancés via Ambari 

2-Taper les commandes suivantes :

     sudo rm -r /data01/hadoop/hdfs/namenode /data02/hadoop/hdfs/namenode

     sudo rm -r /data01/hadoop/hdfs/data /data02/hadoop/hdfs/data

     sudo rm -r /data01/hadoop/zookeeper/

3-Lancer les services de HDFS et Zookeeper à partir de Ambari (sans lancer HBase)

4-Formater HBase, en tapant : 
    `sudo -u hbase hbase clean  --cleanAll`

5-Lancer les autres services.
    