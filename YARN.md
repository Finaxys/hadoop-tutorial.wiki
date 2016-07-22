Source: [*Hadoop: The Definitive Guide*, Fourth Edition, by Tom White (O'Reilly). Copyright 2015 Tom White, 978-1-491-90163-2](http://shop.oreilly.com/product/0636920033448.do)

---

**Table of Contents**
* [Quick Introduction](#quick-introduction)
* [How does a YARN Application Runs?](#how-does-a-yarn-application-runs)
* [Scheduling in YARN - Quick Overview](#scheduling-in-yarn---quick-overview)
* [Further Reading](#further-reading)
     * [YARN Official Documentation](https://hadoop.apache.org/docs/r2.7.1/hadoop-yarn/hadoop-yarn-site/index.html)
     * [YARN and ZooKeeper Relationship](https://www.quora.com/What-is-the-relationship-between-YARN-and-ZooKeeper-which-both-manage-a-cluster-of-nodes)


# Quick Overview
Apache YARN (Yet Another Ressource Negotiator) is Hadoop's cluster ressource management system.  
YARN works well with the MapReduce framework but is general enough to support other distributed computing frameworks.

YARN usually works directlly with distributed computing framework such as MapReduce, Spark, ... Those framework use YARN to manage cluster ressource and the ressource management details are hidden from the user.

The situation is illustrated by the figure below:
![](media/yarn-basics.png)

There can also be another layer of abstraction: Pig, Hive or Crunch are processing frameworks that run on MapReduce, Spark, ... They don't interect with YARN directly and delegate this to the frameworks below them.




# How does a YARN Application Runs?
YARN provides two types of daemon:
* The *ressource manager* - one per cluster - who's in charge to manage the use of the ressource in the cluster
* And *node managers* for every node in the cluster. This is the node managers that are in charge of lauching and monitoring the *containers*

A *container* executes an application-specific process with a constrained set of ressources (memory, CPU, ...)


Here is a figure that summarize YARN core services:
![](media/YARN-detailled-process.png)




# Scheduling in YARN - Quick Overview

YARN provides different scheduling policies : 
* The FIFO Scheduler that allows ressources in a first in first out manner: the first one to ask is the first to get its ressources
* The [Capacity Scheduler](https://hadoop.apache.org/docs/r2.7.2/hadoop-yarn/hadoop-yarn-site/CapacityScheduler.html)
* The [Fair Scheduler](https://hadoop.apache.org/docs/r2.7.2/hadoop-yarn/hadoop-yarn-site/FairScheduler.html)



# Further Reading

* [YARN Official Documentation](https://hadoop.apache.org/docs/r2.7.1/hadoop-yarn/hadoop-yarn-site/index.html)
* [YARN and ZooKeeper Relationship](https://www.quora.com/What-is-the-relationship-between-YARN-and-ZooKeeper-which-both-manage-a-cluster-of-nodes)
