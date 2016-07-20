**Table of Contents**
* [HDFS: pros and cons](#hdfs-pros-and-cons)
* [HDFS Concepts](#hdfs-concepts)  
    * [Blocks](#blocks)
    * [Namenodes and Datanodes](#namenodes-and-datanodes)
    * [HDFS High Avaibility](#hdfs-high-avaibility)
    * [Block Caching](#block-caching)
    * [HDFS Federation](#hdfs-federation)  
* [Hadoop FileSystems](#hadoop-filesystems)  
* [Data Flow in HDFS](#data-flow-in-hdfs)
    * [Anatomy of a File Read](#anatomy-of-a-file-read)
    * [Anatomy of a File Write](#anatomy-of-a-file-write)

When a dataset outgrows capacity of a single physical machine, it becomes necessary to partition it across a number of separate machines. Filesystems that manage the storage across a network of machines are called distributed filesystems.  
Hadoop comes with a distributed filesystem called HDFS (Hadoop Distributed Filesystem). Note that Hadoop has a general purpose filesystem abstraction and can integrates with other storage systems such as the local filesystem or Amazon S3.

# HDFS: pros and cons

HDFS is a filesystem designed for storing very large files with streaming data access patters, running in clusters of commodity hardware:

* Very large files  
Files that are hundreds of megabytes, gigabytes or terabytes in size.
* Streaming data access  
HDFS is built arround  the idea that the most efficient data processing pattern is a *write once, read many times* pattern. The time to read the whole dataset (for analysis, say) is more important than the latency in reading the first record
* Commodity Hardware  
Hadoop is designed to run on commodity hardware for which the chance of failure across the cluster is high. HDFS is designed to carry on working without a noticeable interruption to the user in the face of such failure.



These are areas where HDFS is not a good fit as of today:

* Low-latency data access  
HDFS is optimized for delivering a high throughput of data and this may be at the expense of latency. HBase is currently a better choice for low-latency access.
* List of small files  
Because the [namenode](#namenode) holds filesystem metadata in memory, the limit of the number of files in a filesystem is governed by the amount of memory on the namenode.
* Multiple writers, arbitrary file modifications  
Files in HDFS may be written to by a single writer. Writes are always at the end of the file, in append-only fashion. There are no support for multiple writers or for modifications at arbitrary offsets in the file.


#HDFS Concepts

## Blocks

A disk has a block size, which is the minimum amount of data that it can read or write. HDFS too has the concept of a block, but it is much a larger unit (128 MB by default) than the regular filesystems.  
Like in a filesystem for a single disk, files in HDFS are broken into block-size chunks, which are stored as independent units. But unlike a filesystem for a single disk, a file in HDFS that is smaller than a single block does not occupy a full block's worth of underlying storage. For example, a 1 MB file stored with a 128 MB block uses 1 MB of disk space, not 128 MB.

**Why is a block in HDFS so large?**  
The reason to large blocks in HDFS is to minimize the cost of seeks. If the block is large enough, the time it takes to transfer the data from the disk can be significantly longer than the time to seek to the start of the block. Thus, transferring a large file made of multiple blocks operates at the disk transfer rate.

**Benefits of having a block abstraction for a distributed filesystem:**  

* A file can be large than any given disk in the network  
The is nothing that requires the blocks from a file to be stored on the same disk.
* Block abstraction simplifies the storage subsystem  
	* Dealing with block simplifies the storage management: because blocks are a fixed size, it's easy to calculate how many can be stored on a given disk
	* Dealing with blocks eliminate the metadata concerns : because blocks are just chunks of data to be stored, file metadata such as permission informations does not need to be stored with the blocks, so another system can handle metadata separately






























## Namenodes and Datanodes


A HDFS cluster has two types of nodes operating in a master-worker pattern : a namenode (the master) and a number of datanodes (workers).


The **namenode** manages the filesystem namespace. It maintains the filesystem tree and the metadata for all the files and directories in the tree. This information is stored persistently ont the local disk in the form of two files: the namespace image and the edit log.  
The namenode also knows the datanodes on which all the blocks for a given file are located. However, it does not store block locations persistently because this information is reconstructed from datanodes when the system starts.

**Datanodes** are the workers. They store and retrieve blocks when they are told to and they report back to the namenode periodically with lists of blocks they are storing.

Namenode and Datanodes in picture:
![](media/hadoop-namenode-datanodes-summary.png)

Without the namenode, the filesystem cannot be used. In fact, if the machine running the namenode fails, all the files in the system would be lost since there would be no way of knowing how to reconstruct the files from the blocks on the datanodes. For this reason it's important to make the namenode resilient to failure, and Hadoop provides two mechanisms for this.

The first way is to backup the files that macke up the persistent state of the filesystem metadata. Hadoop can be configured so that the namenode write its persistent state to multiple filesystems. Theses writes are synchronous and atomic. The usual configuration choice is to write to local disk as well as a remote [NFS](https://fr.wikipedia.org/wiki/Network_File_System) mount.

It is also possible to run a *secondary namenode* that **does not act** as a namenode. Its role is to periodically merge the namespace image with the edit log to prevent the edit log from becoming too large.  
The namenode stores the HDFS filesystem information in a file named `fsimage`. Updates to the file system (add/remove blocks) are not updating the `fsimage` file, but instead are logged into a file, so the I/O is fast append only streaming as opposed to random file writes. When restarting, the namenode reads the `fsimage` and then applies all the changes from the log file to bring the filesystem state up to date in memory. This process takes time.  
The secondary namenode job is not to be a secondary to the name node, but only to periodically read the filesystem changes log and apply them into the fsimage file, thus bringing it up to date. This allows the namenode to start up faster next time.

The combination of replicating namenode metadata on multiple filesystems and using the secondary namenode to create checkpoints protects against dataloss, but it does not provide [high availability](https://en.wikipedia.org/wiki/High_availability) of the filesystem. The namenode is still a *single point of failure*.

Hadoop 2 remedied this situation by adding support for HDFS High Availability (HA).


## HDFS High Availability

In this implementation, there is a pair of namenodes in a active-standby configuration. In the event of the failure of the active namenode, the standby takes over its duties to continue servicing clients requests without a significant interruption.

A few architectural changes are needed to allow this to happen:

* The namenodes must use highly available shared storage to share the edit log. When a standby namenode comes up, it reads up to the end of the share edit log file to synchronise it state with the active namenode, and then continues to read new entries as they are added by the active namenode.
* Datanode must send block reports to both namenodes because the block mappings are stored in a namenode's memory, and not on disk.
* Clients must be configured to handle namenode failover, using a mechanism that is transparent to users
* The secondary namenode's role is subsumed by the standby namenode, which takes periodic checkpoints of the active namenode's namespace.


The transition from the active namenode to the standby is manages by a new entity called the *failover controller*. There are various failover controller, but the default implementation uses ZooKeeper to ensure that only one namenode is active.Each namenode runs a lightweight failover controller process whose job is to monitor its namenode for failure (using simple heart-beating mechanism) and trigger a failover should a namenode fail.




## Block Caching

Normally, a datanode reads block from disk, but for frequently accessed files the blocks may be explicitly cached in the datanode's memory, in an off-heap block cache. Job schedulers (for MapReduce, Spark and other frameworks) can take advantage of cached blocks by running tasks on the datanode where a block is cached, for increase read performance.

## HDFS Federation

The namenode keeps a reference to every file and block in the filesystem in memory, which means that on very large clusters with many files, memory becomes the limiting factor for scaling.  
HDFS Federation, introduced in the 2.x release series, allows a cluster to scale by adding namenodes, each of which manages a portion of the filesystem namespace.

Under federation, each namenode manages a namespace volume, which is made up of the metadata for the namespace and a *block pool* containing all the blocks for the files in the namespace.

Different namenodes do not communicate with each other and furthermore, the failure of one namenode does not affect the availability of the namespaces managed by other namenodes.  
Block pool storage, however, is **not** partitioned. So datanodes register with each namenode in the cluster and store blocks from multiple block pools.




# Hadoop FileSystems

Hadoop has an abstract notion of filesystems, of which HDFS is just one implementation. The Java abstract class `org.apache.hadoop.fs.FileSystem` represents the client interface to a filesystem in Hadoop, and there are several concrete implementations.

The main ones that ship with Hadoop are described in the table below:

| FileSystem  | URI scheme  | Java implementation <br/>(all under org.apache.hadoop)  | Description |
|---|---|---|---|
| Local  | `file`  | `fs.LocalFileSystem`  | A filesystem for a locally connected disk whith client-dise checksums. Use `RawLocalFileSystem` for a local filesystem with no checksums.  |
| HDFS  | `hdfs`  | `hdfs.DistributedFileSystem`  | Hadoop's distributed filesystem. HDFS is designed to work efficiently in conjunction with MapReduce  |
| WebHDFS  | `webhdfs`  | `hdfs.web.WebHdfsFileSystem`  | A filesystem providing authenticated read/write access to HDFS over HTTP.  |
| Secure WebHDFS  | `swebhdfs`  | `hdfs.web.SWebHdfsFileSystem`  | The HTTPS version of WenHDFS  |
| HAR  | `har`  |  `fs.HarFileSystem` | A filesystem layered on another filesystem for archiving files. Hadoop archives are used for packing lots of files in HDFS into a single archive file to reduce the namenode's memory usage. Use the `hadoop archive` command to create HAR files.  |
| View  | `viewfs`  |  `viewfs.ViewFileSystem` | A client-side mount table for other Hadoop filesystems. Commonly used to create mount point for federated namenodes.  |
| FTP  | `ftp`  |  `fs.ftp.FTPFileSystem` | A filesystem backed by an FTP server.  |
| S3  | `s3a`  |  `fs.s3a.S3AFileSystem` | A filesystem backed by Amazon S3. Replaces the older s3n (S3 native) implementation.  |
| Azure | `wasb`  |  `fs.azure.NativeAzureFileSystel` | A filesystem backed by Microsoft Azure  |
| Swift  | `swift`  |  `fs.swift.snative.SwiftNativeFileSystem` | A filesystem backed by OpenStack Swift  |


Hadoop provides many interfaces to its filesystems, and it generally use the URI scheme to pick the correct filesystem instance to communicate with.  
For instance, the shell (command line) interface operates with all Hadoop filesystems.

Note that Hadoop is written in Java, so most Hadoop filesystems interactions are mediated through the Java API. The filesystem shell, for example, is a Java application that uses Java `FileSystem` class to provide filesystem operations. But there is other interfaces. The WebHDFS protocol that expose the HTTP REST API makes it easier for other languages to interact with HDFS. There is also a C library (`libhdfs`) that mirrors the Java `FileSystem` interface.


# Data Flow in HDFS

## Anatomy of a File Read

The figure below shows the main sequence of events when reading a file:
![](media/HDFS_Client_Read_File.jpg)

* Step 1: the client opens the file it wants to read by calling `open()` on the `FileSystem` object, which for HDFS is an instance of `DistributedFileSystem`.
* Step 2: `DistributedFileSystem` calls  the namenode, using remote procedure calls (RPCs) to create a new file in the namespace, with no blocks associated with it.  
* Between step 2 and step 3: for each block, the namenode returns the address of the datanodes that have a copy of that block. Furthermore the datanodes are sorted according to their proximity to the client. 
The `DistributedFileSystem` returns an `FSDataInputStream` (an input stream that supports file seeks) to the client for it to read data from. `FSDataInputStream` in turn wraps a `DFSInputStream`, which manages the datanode and namenode I/O.
* Step 3: the client calls `read()` on the stream.
* Step 4: `DFSInputStream` (which has stored the datanode adresses for the first few blocks in the file) connects to the closest datanode for the first block in the file and data is streamed from the datanode back to the client, which calls `read()` repeatedly on the stream.
* Step 5: when the end of the block is reached, `DFSInputStream` will close the connection to the datanode, then find the best datanode for the next block. This happen transparently to the client, which from his point of view is just reading a continuous stream.
* Step 6: when the client has finished reading, it calls `close()` on the `FSDataInputStream`.

## Anatomy of a File Write

The figure below shows the main sequence of events when writing a file:
![](media/HDFS_Client_Write_File.png)

* Step 1: the client create a file by calling `create()` on the `FileSystem` object, which for HDFS is an instance of `DistributedFileSystem`.
* Step 2: `DistributedFileSystem` calls  the namenode, using remote procedure calls (RPCs) to determine the location of the first few blocks in the file.  
* Between step 2 and step 3: the namenode performs various checks to make sure the file doesn't already exists and that the client has the right permissions to create the file.  
The `DistributedFileSystem` returns an `FSDataOutputStream` for the client to start writing data to. Just as in the read case, `FSDataOutputStream` wraps a `DFSOutputStream`, which handles communications with the namenode and the datanodes.
* Step 3: the client calls `write()` on the stream.
* Step 4: As the client writes data (step 3), the `DFSOutputStream` splits it into packets, which it writes to an internal queue called the *data queue*. The data queue is consumed by the `DataStreamer` which is responsible for asking the namenode to allocate new blocks by picking a list of suitable datanodes to store replicas. The list of datanodes forms a pipeline, and here we assume the replication level is three, so there are three nodes in the pipeline.  
The `DataStreamer` streams the packets to the first datanode in the pipeline, which stores each packet and forwards it to the second datanode in the pipeline and etc.
* Step 5: The `DFSOutputStream` also maintains an internal queue of paquets that are waiting to be acknowledged by datanodes, called the `ack queue`. A packet is removed from the ack queue only when it has been acknowledged by all the datanodes in the pipeline.
* Step 6: when the client has finished writing data, it calls `close()` on the `FSDataOutputStream`.
* Step 7: calling `close()` flushes all the remaining packets to the datanode pipeline and wait for acknowledgement before contacting the namenode to signal that the file is complete. The namenode already knows which blocks the file is made up of (because `DataStreamer` asks for block allocations), so it only has to wait for blocks to be minimally replicated before returning successfully.

---
Source: [*Hadoop: The Definitive Guide*, Fourth Edition, by Tom White (O'Reilly). Copyright 2015 Tom White, 978-1-491-90163-2](http://shop.oreilly.com/product/0636920033448.do)
