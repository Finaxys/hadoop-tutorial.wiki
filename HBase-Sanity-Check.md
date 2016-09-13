Voici les sanity check à faire sur le système pour HBase:

* Verifier que le swap est off (système)
* Vérifier ulimit (système)
* Regarder la taille de la JVM pour les regions servers - hbase-env.sh (cible 32Go -server)
* Aligner les tailles de bloc HFDS et memstore a 256Mo
* Enlever le yourkit de HBase env
* Memstore factor a 4 (default 2)
* Desable les major compactions
* Replica à 3 (default)
* Politique de GC (ConcurrentMarkSweep)
* Verifier que les short circuits est on (default)
* RPC -> vérifier que les RPC ne sont pas tous pris sinon augmenter le nombre
* vérifier que l'algorithme de naggle est désactivé