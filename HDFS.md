Source: [*Hadoop: The Definitive Guide*, Fourth Edition, by Tom White (O'Reilly). Copyright 2015 Tom White, 978-1-491-90163-2](http://shop.oreilly.com/product/0636920033448.do)

---



**Table of Contents**
* [HDFS: pros and cons](#hdfs-pros-and-cons)
* [HDFS Concepts](#hdfs-concepts)  
    * [Blocks](#blocks)
    * [Namenodes and Datanodes](#namenodes-and-datanodes)
* [Hadoop FileSystems](#hadoop-filesystems)  
* [Data Flow in HDFS](#data-flow-in-hdfs)
    * [Anatomy of a File Read](#anatomy-of-a-file-read)
    * [Anatomy of a File Write](#anatomy-of-a-file-write)

Filesystems that manage the storage across a network of machines are called distributed filesystems.  
HDFS is the distributed filesystem that comes with Hadoop and it stands for Hadoop Distributed Filesystem.

# HDFS: pros and cons

* Very large files  
* Streaming data access  
HDFS is built arround  the idea that the most efficient data processing pattern is a *write once, read many times* pattern. The time to read the whole dataset (for analysis, say) is more important than the latency in reading the first record
* Commodity Hardware  
Hadoop is designed to run on commodity hardware for which the chance of failure across the cluster is high.


These are areas where HDFS is not a good fit as of today:

* Low-latency data access  
* List of small files  
Because the [namenode](#namenode) holds filesystem metadata in memory, the limit of the number of files in a filesystem is governed by the amount of memory on the namenode.
* Multiple writers, arbitrary file modifications  
Files in HDFS may be written to by a single writer. Writes are always at the end of the file, in append-only fashion. There are no support for multiple writers or for modifications at arbitrary offsets in the file.


# HDFS Concepts

## Blocks

A block size is the minimum amount of data that a disk can read or write. HDFS too has the concept of a block, but unlike regular filesystems, Hadoop's blocks are large: 128 MB by default.
In HDFS, files are splitted in small parts to fit in the 128MB sized-blocks. This parts of the files are the stored as independant units.

**Why is a block in HDFS so large?**  
The reason to large blocks in HDFS is to minimize the cost of seeks. If the block is large enough, the time it takes to transfer the data from the disk can be significantly longer than the time to seek to the start of the block. Thus, transferring a large file made of multiple blocks operates at the disk transfer rate.


## Namenodes and Datanodes

A HDFS cluster has two types of nodes operating in a master-worker pattern : a namenode (the master) and a number of datanodes (workers).


The **namenode** manages the filesystem namespace.  
Only it knows the filesystem tree and metadata for all the files and directories. It stores this information in two files : the namespace image and the edit log.

**Datanodes** are the workers. They store and retrieve blocks when they are told to and they report back to the namenode periodically with lists of blocks they are storing.

Namenode and Datanodes in picture:
![](media/hadoop-namenode-datanodes-summary.png)

The namenode is the single point of failure of the system: without it, the filesystem can't be used. Furthermore, if the namenode fails, all the data is lost because it would be impossible to reconstruc the files from the blocks stored as independant units in the datanodes. Know that Hadoop has mechanisms to make the namenode resilient to failure. And furthermore, there is (since Hadoop 2), what's called [HDFS High Availability](https://hadoop.apache.org/docs/r2.7.1/hadoop-project-dist/hadoop-hdfs/HDFSHighAvailabilityWithQJM.html)
Without the namenode, the filesystem cannot be used. In fact, if the machine running the namenode fails, all the files in the system would be lost since there would be no way of knowing how to reconstruct the files from the blocks on the datanodes. For this reason it's important to make the namenode resilient to failure, and Hadoop provides two mechanisms for this.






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
