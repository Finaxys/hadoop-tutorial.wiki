This project purpose is to present how some of the most popular big data technologies work, but most importantly how they work together.


**General overview of the tutorial:**

* We will use [ATOM](What-is-ATOM) (ArTificial Open Market) to generate market data
	- The dataset on which you'll be working actually simulate a stock exchange and it's major entities (agents, orders, prices, order books, ...)
	- One of the benefits of using [[ATOM]] is that it gives us [semistructured data](https://en.wikipedia.org/wiki/Semi-structured_data)
* This data will be stored (or streamed) it in different formats and with different technologies
	- We will store it using [[HDFS]] or [[HBase]]
	- We will also store it in different format using [[Avro]] and [[Parquet]] formats
	- Finally, we will see how to implement a stream of data with [[Kafka]]
* We will see different ways of processing data once it is store or while it is streamed
	* [[MapReduce]]
	* [[Spark]] batching
	* [[Spark]] streaming


Our goal here is to allow beginners to quickly apprehend the tutorial and all its components, so they really understand the interactions between them.

It is with this goal in mind that we structured this wiki as follows:

* The first section, [[Hadoop Presentation]], is a theoretical one and its purpose is to briefly introduce the Hadoop ecosystem to you.  
If you already are familiar with one or more of this tools, feel free to skip those pages. But if you're not, we highly encourage you to reed them.
* 

This is why you will find some theoretical sections for each tool we use. If you already are familiar with one or more of this tools, feel free to skip those pages. But if you're not, we highly encourage you to reed them.

More details on the 

And finally, you will find in the *Hands on* section instructions to download, build, run the application and experiment with it.
