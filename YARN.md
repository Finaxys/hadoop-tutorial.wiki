**Table of Contents**
* [Anatomy of a YARN Application Run](#anatomy-of-a-yarn-application-run)
* [Scheduling in YARN - Quick Overview](#scheduling-in-yarn---quick-overview)

Apache YARN (Yet Another Ressource Negotiator) is Hadoop's cluster ressource management system.  
YARN works well with the MapReduce framework but is general enough to support other distributed computing frameworks.

YARN usually works directlly with distributed computing framework such as MapReduce, Spark, ... Those framework use YARN to manage cluster ressource and the ressource management details are hidden from the user.

The situation is illustrated by the figure below:
![](media/yarn-basics.png)

There can also be another layer of abstraction: Pig, Hive or Crunch are processing frameworks that run on MapReduce, Spark, ... They don't interect with YARN directly and delegate this to the frameworks below them.




# How does a YARN application runs ?
YARN provides two daemon:
* The *ressource manager* - one per cluster - who's in charge to manage the use of the ressource in the cluster
* And *node managers* for every node in the cluster. This is the node managers that are in charge of lauching and monitoring the *containers*
* A *container* executes an application-specific process with a constrained set of ressources (memory, CPU, ...)


Here is a figure that summarize YARN core services:
![](media/YARN-detailled-process.png)




# Scheduling in YARN - Quick Overview

In an ideal world, the requests that YARN application makes would be granted immediately. In te real world, however, ressources are limited, and on a busy cluster, an application will often have to wait to have some of its requests fulfilled.  
Its the job of the YARN scheduler to allocate ressource to application according to some defined policy. Scheduling in general is a difficult task and there is no one "best" policy, which is why YARN provides a choice of schedulers and configurable policies.

Three schedulers are available in YARN:

* The FIFO scheduler places applications in a queue and runs them in the order of submission (first in, first out). Requests for the first application in the queue are allocated first. Once its requests have been satisfied, the next application in the queue is served, and so on.
* The [Capacity scheduler](https://hadoop.apache.org/docs/r2.7.2/hadoop-yarn/hadoop-yarn-site/CapacityScheduler.html) has a separated dedicated queue that allows small jobs to start as soon as it is submitted, although this is at the cost of overall cluster utilization since the queue capacity is reserved for jobs in that queue. That means that large jobs finish later than when using the FIFO scheduler.
* The [Fair Scheduler](https://hadoop.apache.org/docs/r2.7.2/hadoop-yarn/hadoop-yarn-site/FairScheduler.html). With this scheduler, there is no need to reserve a set amount of capacity, since it will dynamically balance ressources between all running jobs. Note that there is a lag between the time a umpteenth job starts and when it receives its fair share, since it has to wait for ressources to free up as containers used by other jobs complete. The Fair Scheduler allows both high cluster utilization and timely small job completion.





---
Source: [*Hadoop: The Definitive Guide*, Fourth Edition, by Tom White (O'Reilly). Copyright 2015 Tom White, 978-1-491-90163-2](http://shop.oreilly.com/product/0636920033448.do)
