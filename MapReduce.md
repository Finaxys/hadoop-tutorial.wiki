**Table of Contents**
* [Map then Reduce](#map-then-reduce)
    * [Data flow in MapReduce](#data-flow-in-mapreduce)
    * [Code example](#code-example)  
* [Scale MapReduce jobs on a cluster](#scale-mapreduce-jobs-on-a-cluster)
    * [Some terminology](#some-terminology)
    * [Map phase](#map-phase)
    * [Reduce phase](#reduce-phase) 

MapReduce takes advantage of the parallel processing that Hadoop provides. It splits a given process in smaller ones and distributes it to the cluster in order to run it in a parallel manner.
  



# Map then Reduce

MapReduce breaks the processing into two phases: the map phase and the reduce phase.

The map phase go through the raw data and extract what we need from it (according to our MapReduce job's goal). The map phase is generally run on a node where the input data locally resides. This is called *data locality optimization*.

The reduce phase then takes the map phase output as it's input. This phase can now process the mapped data and give us the information we want out of it.  
Note that there can be one, several or none reduce tasks. You will find just below figures that represent data flow for this three options.
  
    
### Data flow in MapReduce

![](media/mapreduce.png)

We clearly see here the different phases :

* Far left we have the raw data we give to the map function
* We then see that the map phase transforms a full incomprehensible line in a key-value pair (here, its years and temperatures)
* The shuffle phase will group temperatures (values) by years (keys) and give this sorted data to the reduce function
* Finally, the reduce function does its job - get the maximum temperature for each year in this example - and produce its output


![](media/MR-single-reducer-data-flow.png)
*MapReduce data flow with a single reduce task*

![](media/MR-zero-reducers-data-flow.png)
*MapReduce data flow with a no reduce tasks*

### Code example

Here is an java code example in the tutorial : the [TraceCount MapReduce job](https://github.com/Finaxys/hadoop-tutorial/blob/master/src/main/java/TraceCount.java)



# Scale MapReduce jobs on a cluster

To scale out, we need to store the data in a distributed filesystem (typically [[HDFS]]). This allows Hadoop to move the MapReduce computation to each machine hosting a part of the data, using Hadoop's resource management system ([[YARN]]).

## Some terminology

* A MapReduce *job* is a unit of work that the client wants to be performed. It consists on a input data, the MapReduce program and configuration information.
* Hadoop runs the job by dividing it into *tasks*, of which there are two types: *map tasks* and *reduce tasks*. The tasks are scheduled using [[YARN]] and run on the nodes in the cluster. If a task fails, it will be automatically rescheduled to run on a different node.
* Hadoop divides the input to a MapReduce job into fixed-size pieces called *input splits* or just *splits*. Hadoop creates one map task for each split, which runs the user-defined map function for each *record* in the split.



## Reduce phase

Reduce tasks don"t have the advantage of data locality: the input to a single reduce task is normally the output from all mappers. Therefore, the sorted map outputs have to be transferred across the network to the node where the reduce task is running. There, they are merged and the passed to the user-defined reduce function, whose output is normally stored in HDFS for reliability.

The figure just below illustrates the data flow with a single reduce task. The dotted box indicate nodes, the dotted arrows show data transfers on a node and the solid arrows show data transfers between nodes.




The number of reduce tasks is not governed by the size of the input, but instead is specified independently.  
When there multiple reducers, the map tasks partition their output, each creating one partition for each reduce task. There can be many keys (and their associated values) in each partition, but the records for any given key are **all** in a single partition.

The data flow for the general case of multiple reduce tasks is illustrated by the figure just below.  

![](media/MR-multiple-reducers-data-flow.png)
*MapReduce data flow with a multiple reduce tasks*



Finally, it's also possible to have zero reduce tasks. This can be appropriated when the processing can be carried out entirely in parallel without the shuffle phase. In this case, the only off-node data transfert is when the map task write to HDFS (see figure just below).






---
Source: [*Hadoop: The Definitive Guide*, Fourth Edition, by Tom White (O'Reilly). Copyright 2015 Tom White, 978-1-491-90163-2](http://shop.oreilly.com/product/0636920033448.do)