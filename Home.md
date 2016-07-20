This project purpose is to present how some of the most popular big data technologies work, but most importantely how they work together.


We will use [ATOM](What-is-ATOM) (ArTificial Open Market) to generate market data and store it locally, in [[HDFS]], [[HBase]], [[Kafka]], ... We will then process this data with different frameworks such as [[MapReduce]], [[Spark]], ...

The dataset on which you'll be working will actually simulate a stock exchange and it's major entities (agents, orders, prices, order books, ...).  
One of the benefits of using ATOM is that it gives us [semistructured data](https://en.wikipedia.org/wiki/Semi-structured_data).


You'll see that there is different ways to generate and store the data, depending on which tools you choose to use in addition to Hadoop (HBase, Kafka, Avro, Spark, ...). This part is fully explained in the *[Hadoop-tutorial - under the hood](Hadoop-tutorial---under-the-hood)* section.


Our goal here is to allow beginners to quickly apprehend the tutorial and all its components, so they really understand the interactions between them. This is why you will find some theoretical sections for each tool we use. If you already are familiar with one or more of this tools, feel free to skip those pages. But if you're not, we highly encourage you to reed them.


And finally, you will find in the *Hands on* section instructions to download, build, run the application and experiment with it.
