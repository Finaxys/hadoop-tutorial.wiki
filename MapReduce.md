Source: [*Hadoop: The Definitive Guide*, Fourth Edition, by Tom White (O'Reilly). Copyright 2015 Tom White, 978-1-491-90163-2](http://shop.oreilly.com/product/0636920033448.do)

---

**Table of Contents**
* [Map then Reduce](#map-then-reduce)
* [Data flow in MapReduce](#data-flow-in-mapreduce)
	- [MapReduce data flow with a single reduce task](#mapreduce-data-flow-with-a-single-reduce-task)
	- [MapReduce data flow with multiple reduce tasks](#mapreduce-data-flow-with-multiple-reduce-tasks)
	- [MapReduce data flow with zero reduce task](#mapreduce-data-flow-with-zero-reduce-task)
* [MapReduce jobs on a real cluster](#mapreduce-jobs-on-a-real-cluster)
* [Some terminology](#some-terminology)
* [Code example](#code-example)


MapReduce takes advantage of the parallel processing that Hadoop provides. It splits a given process in smaller ones and distributes it to the cluster in order to run it in a parallel manner.  



# Map then Reduce

MapReduce breaks the processing into two phases: the map phase and the reduce phase.

The map phase go through the raw data and extract what we need from it (according to our MapReduce job's goal). The map phase is generally run on a node where the input data locally resides. This is called *data locality optimization*.

The reduce phase then takes the map phase output as it's input. This phase can now process the mapped data and give us the information we want out of it.  

Here is a summary diagram of a MapReduce job:
![](media/mapreduce.png)

Note that there can be one, several or none reduce tasks. You will find just below figures that represent data flow for this three options.



    
# Data flow in MapReduce

## MapReduce data flow with a single reduce task
![](media/MR-single-reducer-data-flow.png)

## MapReduce data flow with multiple reduce tasks
![](media/MR-multiple-reducers-data-flow.png)

## MapReduce data flow with zero reduce task
![](media/MR-zero-reducers-data-flow.png)







# MapReduce jobs on a real cluster

Using Hadoop's resource management system ([[YARN]]), Hadoop can move the MapReduce processing to each machine hosting a part of the data.

# Some terminology

* A MapReduce *job* is a unit of work that the client wants to be performed. It consists on a input data, the MapReduce program and configuration information.
* Hadoop runs the job by dividing it into *tasks*, of which there are two types: *map tasks* and *reduce tasks*. The tasks are scheduled using [[YARN]] and run on the nodes in the cluster. If a task fails, it will be automatically rescheduled to run on a different node.
* Hadoop divides the input to a MapReduce job into fixed-size pieces called *input splits* or just *splits*. Hadoop creates one map task for each split, which runs the user-defined map function for each *record* in the split.


# Code example

Here is an java code example in the tutorial : the [TraceCount MapReduce job](https://github.com/Finaxys/hadoop-tutorial/blob/master/src/main/java/TraceCount.java)

