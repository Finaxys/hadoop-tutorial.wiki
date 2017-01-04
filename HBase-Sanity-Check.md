Retour [[HBase KM]]

Voici les sanity check à faire sur le système pour HBase:

* Verifier que le swap est off (système)
* Vérifier ulimit (système)
* Regarder la taille de la JVM pour les regions servers - hbase-env.sh (cible 32Go -server)
* Aligner les tailles de bloc HFDS et memstore a (128 ou 256Mo selon cas)
* Vérifier l'utilisation du bonne JVM (1.7 patch...)
* Enlever le yourkit de HBase env (si installer par les dev)
* Memstore factor a 4 (default 2)
* Desable les major compactions
* Memstore factor a 4 (default 2)
* Replica à 3 (default)
* Politique de GC (ConcurrentMarkSweep)
* Verifier que les short circuits est on (default)
* RPC -> vérifier que les RPC ne sont pas tous pris sinon augmenter le nombre
* vérifier que l'algorithme de naggle est désactivé

Vérifier les perf du cluster avec un YCSB (HBase), terasort & testdfsio (Hadoop),  L'objectif est d'optimiser le taux d'ingestion (nb insert par secondes). ==> créer une base de comparaison (HP Euronext, digicube, online avec les résultats d'un cluster bien configuré)

http://www.michael-noll.com/blog/2011/04/09/benchmarking-and-stress-testing-an-hadoop-cluster-with-terasort-testdfsio-nnbench-mrbench/

http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/

http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-single-node-cluster/

Voir également [[HBase KM]] sur le perf tuning