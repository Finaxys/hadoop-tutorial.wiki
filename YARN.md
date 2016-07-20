**Table of Contents**
* [Anatomy of a YARN Application Run](#anatomy-of-a-yarn-application-run)
* [Scheduling in YARN - Quick Overview](#scheduling-in-yarn---quick-overview)

Apache YARN (Yet Another Ressource Negotiator) is Hadoop's cluster ressource management system. It was introduced in Hadoop 2 to improve the MapReduce implementation **but it is general enough to support other distributed computing paradigms as well**.  

YARN provides APIs for requesting and working with cluster ressources, but these APIs are not typically used directly by user code. Instead, user write to higher-level APIs, provided by distributed computing frameworks, which themselves are built in YARN and hide the ressource management details from the user.  

The situation is illustrated by the figure below:
![](media/yarn-basics.png)

There is also a layer of applications that build on the frameworks shown in the figure just above. Pig, Hive and Crunch are all examples of precessing frameworks that run on MapReduce, Spark or Tez (or on all three or others), and don't interact with YARN directly.


















# Anatomy of a YARN Application Run
YARN provides its core services via two types of long-running daemon: a *ressource manager* (one per cluster) to manage the use of ressources across the cluster, and *node managers* running on all the nodes in the cluster to launch and monitor *containers*.  
A *container* executes an application-specific process with a constrained set of ressources (memory, CPU, ...).

To run application on Yarn, a client contact the ressource manager and asks it to run a *application master* process. The ressource manager then find a node manager that can launch the application master un a container. Precisely what the application master does once it is running depends on the application? It could simply run a computation in the container and return the result to the client. Or it could request more containers from the ressource manager and use them to run a distributed computation. The latter is what MapReduce YARN application does.

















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
