This project purpose is to present how some of the most popular big data technologies work, but most importantly how they work together.  

This wiki is here to guide you and facilitate your learning.





## General overview of this wiki:


### [[ATOM Presentation]]

Section that introduces ATOM, the tool we use to generate artificial market data.


### [[Hadoop Presentation]]

This section is here to present the Hadoop core and some of the librairies currently used. On each page, you will find a quick introduction and links to external documentation.

### [[Finaxys-Hadoop-Tutorial]]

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



### [[RoadMap]]

This section lists the technologies yet to be implemented and explained in this tutorial.

### [[Bugs and Fixes]]

Found bugs and known fixes.

### [[Knowledge Management]]

Continuous reading and learning about different topics (blog posts, videos, ...).


### [[Finaxys R&D Projects]]

List of all current and past Finaxys R&D projects in Big Data.
