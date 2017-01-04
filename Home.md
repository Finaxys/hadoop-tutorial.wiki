This project purpose is to present how some of the most popular big data technologies work, but most importantly how they work together.  

This wiki is here to guide you and facilitate your learning.





### General overview of this wiki:


#### [[ATOM Presentation]]

Section that introduces ATOM, the tool we use to generate artificial market data.


#### [[Hadoop Presentation]]

This section is here to present the Hadoop core and some of the librairies currently used. On each page, you will find a quick introduction and links to external documentation.

#### [[Hadoop-Tutorial]]

This section presents the project itself and the different scenarios you can play with.

Here is a short explanation :

* We will use [ATOM](What-is-ATOM) (ArTificial Open Market) to generate market data
	- The dataset on which you'll be working actually simulate a stock exchange and it's major entities (agents, orders, prices, order books, ...)
	- One of the benefits of using [ATOM](What-is-ATOM) is that it gives us [semistructured data](https://en.wikipedia.org/wiki/Semi-structured_data)
* This data will be stored (or streamed) it in different formats and with different technologies
	- We will store it using [[HDFS]] or [[HBase]]
	- We will also store it in different format using [[Avro]] and [[Parquet]] formats
	- Finally, we will see how to implement a stream of data with [[Kafka]]
* We will see different ways of processing data once it is store or while it is streamed
	* [[MapReduce]]
	* [[Spark]] batching
	* [[Spark]] streaming


Our goal here is to allow beginners to quickly apprehend the tutorial and all its components, so they really understand the interactions between them.


#### It is with this goal in mind that we structured this wiki as follows:

* The first section, [[Hadoop Presentation]], is a theoretical one and its purpose is to briefly introduce the Hadoop ecosystem to you.  
If you already are familiar with one or more of this tools, feel free to skip those pages. But if you're not, we highly encourage you to reed them.
* The next section, [[Hadoop-Tutorial]], is dedicated to explain in details this tutorial (especially its internal operating) and guide you through running it and experimenting with it.
