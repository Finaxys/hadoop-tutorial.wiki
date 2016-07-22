![](media/zookeeper-logo.png)



**Table of Contents**
* [Quick Introduction](#quick-introduction)
* [Further Reading](#further-reading)
	- [ZooKeeper Official Documentation](https://zookeeper.apache.org/doc/trunk/index.html)
	- [ZooKeeper Tutorial on TutorialsPoint](http://www.tutorialspoint.com/zookeeper)
	- [YARN and ZooKeeper Relationship](https://www.quora.com/What-is-the-relationship-between-YARN-and-ZooKeeper-which-both-manage-a-cluster-of-nodes)

# Quick Introduction
[Apache ZooKeeper](http://avro.apache.org/) is a high-performance coordination service for distributed applications.

Indispensible to:

* [[HBase]]
* [Storm](http://storm.apache.org/)
* [[Kafka]]


ZooKeeper is very fast, very simple and provides a set of guarantees that are as follows:

* Sequential Consistency - Updates from a client will be applied in the order that they were sent
* Atomicity - Updates either succeed or fail. No partial results.
* Single System Image - A client will see the same view of the service regardless of the server that it connects to.
* Reliability - Once an update has been applied, it will persist from that time forward until a client overwrites the update.
* Timeliness - The clients view of the system is guaranteed to be up-to-date within a certain time bound.



# Further Reading

* [ZooKeeper Official Documentation](https://zookeeper.apache.org/doc/trunk/index.html)
* [ZooKeeper Tutorial on TutorialsPoint](http://www.tutorialspoint.com/zookeeper)

