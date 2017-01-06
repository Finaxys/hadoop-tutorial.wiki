Tutorial / Formation Hadoop

Introduction

Ce document a pour objectif de réaliser une formation sur les principaux composants d’Hadoop en effectuant des exercices pratiques sur ces technos (Hand’s On).

Une introduction à Hadoop et son écosystème est disponible sur des supports dédiés dans un répertoire partagé Finaxys. (Demandez à la Direction Technique pour y avoir accès).  

Le site Apache Hadoop est une excellente source d’informations sur la plateforme Big Data. Vous y trouverez l’ensemble de la documentation des différents composants de la solution open-source.

Les sites et blogs des distributions Hadoop Hortonworks et Cloudera contiennent également nombreuses informations essentielles.

Pour ce tutorial, nous travaillons avec les versions suivantes :
* HDFS & YARN : 2.7.1
* HBase : 1.1.1
* Hive : 1.2.1
* Spark : 1.3.1

Vidéos et tutoriaux complémentaires à la formation :

Hadoop tutorial for beginners
https://www.youtube.com/watch?v=A02SRdyoshM

Basic Introduction to Apache Hadoop
https://www.youtube.com/watch?v=OoEpfb6yga8

Hadoop – Just the basic for Big Data Rookies
https://www.youtube.com/watch?v=xYnS9PQRXTg

Hadoop Tutorial - http://www.tutorialspoint.com/hadoop/index.htm
HBase Tutorial - http://www.tutorialspoint.com/hbase/index.htm

Hadoop Default Ports Quick Reference (Cloudera) - http://blog.cloudera.com/blog/2009/08/hadoop-default-ports-quick-reference/

Préliminaire : Installation des outils

Hadoop est compatible avec les systèmes GNU/Linux et Unix (MacOs). Vous devez disposer d’un JDK 1.7 (http://wiki.apache.org/hadoop/HadoopJavaVersions). Java 8 n’est pas actuellement supporté. Windows est également supporté par Hadoop. Ce document considère l’utilisation d’un Unix.

Vous devez disposer de maven (3.2.1) et d’un client git. Vous pouvez utiliser l’IDE qui a votre préférence (Eclipse, IntelliJ, etc…).

Le code source du tutorial est disponible sur le GitHub de Finaxys. Vous devez disposer d’un compte sur github et demander une autorisation pour accéder au repo.

Récupérez le jar d’atom sur le site de l’université de Lille 1 qui nous servira à générer des transactions boursières.

Récupérez le projet hadoop-tutorial depuis GitHub, copiez le jar d’atom à la racine du projet et compilez le projet avec maven : $> mvn clean compile package

Vérifiez que cela fonctionne en générant une première simulation : $> ./atom-generate.sh
Vous devriez avoir un fichier « ../AtomLogs/atom.log ».
Les paramètres du simulateur sont dans le fichier de configuration properties.txt.

Petit rappel sur git : http://rogerdudler.github.io/git-guide/index.fr.html

Petit rappel sur maven : https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html


Hand’s on #1 : HDFS / YARN / MapReduce

Etape 1 : Installation en mode Single Node

Installer Hadoop et le configurer en mode pseudo-distribué à partir de la distribution apache sur votre ordinateur (http://hadoop.apache.org).

Vérifiez que les variables d’environnement $HADOOP_HOME et $JAVA_HOME sont correctement définies et que vous avez le bon programme java dans votre $PATH (celui référencé par la variable $JAVA_HOME)

Vous pouvez suivre le tutorial sur le site d’Hadoop : Setting up a Single Node Cluster.

Vérifier que le cluster est opérationnel en jouant avec le shell hdfs :
* Copier des fichiers sur le système de fichier et réalisez les actions suivantes : 
** Créer un répertoire $> bin/hdfs dfs –mkdir …
** Placer des fichiers sur hdfs $> bin/hdfs dfs –put …
** Chercher les fichiers
** Déplacer les fichiers
** Regarder la taille d’un dossier
** Rapatrier des fichiers d’hdfs en local $> bin/hdfs dfs –get …
** Supprimer des fichiers $> bin/hdfs dfs –rm …
** Etc...

Commandes à retenir :
 
#formatage d’HDFS
$> $HADOOP_HOME/bin/hdfs namenode –format
# démarrage d’HDFS
$> $HADOOP_HOME/sbin/start-dfs.sh
# arrêt d’HDFS
$> $HADOOP_HOME/sbin/stop-dfs.sh

URL à retenir :
Web Interface d’HDFS - http://localhost:50070
Web Interface de YARN - http://localhost:8088/cluster

Etape 2 : Exercices MapReduce

Récupérer le projet hadoop-tutorial sur le GitHub de Finaxys.

Réalisez les exercices MapReduce du Readme sur la page github du projet GitHub.

Extensions du Hand’s on #1

Paramétrages et fonctionnements d’Hadoop

Parcourir l'ensemble des fichiers de paramétrages et identifier les paramètres suivants : nombre de réplications, etc..
* core-site.xml
* yarn-site.xml
* hdfs-site.xml

http://fr.hortonworks.com/blog/hdfs-metadata-directories-explained/

Stratégie de reprise suite à la perte d un nœud
http://blog.cloudera.com/blog/2015/02/understanding-hdfs-recovery-processes-part-1/
http://blog.cloudera.com/blog/2015/02/understanding-hdfs-recovery-processes-part-1/
http://blog.cloudera.com/blog/2015/03/understanding-hdfs-recovery-processes-part-2/
http://blog.cloudera.com/blog/2015/03/understanding-hdfs-recovery-processes-part-2/

Comprendre l’architecture sous-jacente d’HDFS
* NameNode et DataNode
* Réplication et Résilience
* Data blocks
* Stratégie d’écriture et de reprise suite à la perte d’un nœud (voir ci dessous)

Comprendre le fonctionnement des check points d’Hadoop au travers de l'« edit log » : 
http://blog.cloudera.com/blog/2014/03/a-guide-to-checkpointing-in-hadoop/http://blog.cloudera.com/blog/2014/03/a-guide-to-checkpointing-in-hadoop/
http://fr.hortonworks.com/blog/hdfs-metadata-directories-explained/http://fr.hortonworks.com/blog/hdfs-metadata-directories-explained/

Configuration en mode cluster

Suivez le tutorial Hadoop Cluster Setup et configurer un cluster de 3 noeuds.

Yarn – Map Reduce – Job Scheduling et Resource Management

Voir l’architecture et les paramètres de Yarn et comprendre les concepts sous jacents.
