This project purpose is to present and learn about the basic features of Hadoop/HBase and [[MapReduce]] jobs and how it can be used with frameworks such as [[HBase]], [[Kafka]], [[Avro]], [[Spark]], ...


In this tutorial, we will use [ATOM](What-is-ATOM) (ArTificial Open Market) to generate market data, store it in [[HDFS]] (Hadoop Distributed FileSystem) and execute [[MapReduce]] jobs on this data. So the dataset on which you'll be working will actually simulate a stock exchange and it's major entities (agents, orders, prices, order books, ...).


You'll see that there is different ways to generate and store the data, depending on which tools you choose to use in addition to Hadoop (HBase, Kafka, Avro, Spark, ...). This part is fully explained in the *[Hadoop-tutorial - under the hood](Hadoop-tutorial---under-the-hood)* section.


Our goal here is to allow beginners to quickly apprehend the project and all its components, so they really understand the interactions between the different components. This is why you will find some theoretical sections for each tool used in this project. If you already are familiar with one or more tools, feel free to skip those pages. But if you're not, we highly encourage you to reed them.


The *Hadoop-tutorial under the hood* explains with details the different parts of the project and how components interact with each other.


And finally, you will find in the *Hands on* section instructions to download, build, run the application and experiment with map reduce jobs.
