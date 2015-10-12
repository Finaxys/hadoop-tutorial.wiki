# FAQ Big Data :

### Question: 
Ambari ne fonctionne plus ( les services ne se lancent plus ) après de le formatage du namenode, pourquoi ?

### Réponse: 
Le formatage du namenode est insuffisant, il faut aussi formater tous les composants déjà déployés et qui dépendent du namenode (datanodes, zookeeper et HBase) .

Après la commande : 
     `sudo -u hdfs hdfs namenode -format` 

1-Taper les commandes suivantes :

     sudo rm -r /data01/hadoop/hdfs/namenode /data02/hadoop/hdfs/namenode

     sudo rm -r /data01/hadoop/hdfs/data /data02/hadoop/hdfs/data

     sudo rm -r /data01/hadoop/hbase/zookeeper/

2-Lancer les services de HDFS et Zookeeper à partir de Ambari (sans lancer HBase)

3-Formater HBase, en tapant : 
    `sudo -u hbase hbase clean  --cleanAll`

4-Lancer les autres services.
    