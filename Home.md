# FAQ Big Data :

### Question: 
Ambari ne fonctionne plus ( les services ne se lancent plus ) après le formatage du namenode, pourquoi ?

### Réponse: 
Le formatage du namenode est insuffisant, il faut aussi formater tous les composants déjà déployés et qui dépendent du namenode (datanodes, zookeeper et HBase) .

Après la commande : 
     `sudo -u hdfs hdfs namenode -format` 

1-Arrêter tous les services lancés via Ambari 

2-Taper les commandes suivantes :

     sudo rm -r /data01/hadoop/hdfs/namenode /data02/hadoop/hdfs/namenode

     sudo rm -r /data01/hadoop/hdfs/data /data02/hadoop/hdfs/data

     sudo rm -r /data01/hadoop/hbase/zookeeper/

3-Lancer les services de HDFS et Zookeeper à partir de Ambari (sans lancer HBase)

4-Formater HBase, en tapant : 
    `sudo -u hbase hbase clean  --cleanAll`

5-Lancer les autres services.
    