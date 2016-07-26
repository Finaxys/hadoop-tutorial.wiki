![](media/apache-avro.png)

Source: [*Hadoop: The Definitive Guide*, Fourth Edition, by Tom White (O'Reilly). Copyright 2015 Tom White, 978-1-491-90163-2](http://shop.oreilly.com/product/0636920033448.do)

---

**Table of Contents**
* [Quick Introduction](#quick-introduction)
* [General Use of Avro](#general-use-of-avro)
* [Highly Recommended Reading](#highly-recommended-reading)
	- [AVRO - Overview](http://www.tutorialspoint.com/avro/avro_overview.htm)
	- [AVRO - Serialization](http://www.tutorialspoint.com/avro/avro_serialization.htm)
* [Further Reading](#further-reading)
	- [AVRO Official WebSite](http://avro.apache.org/)
	- [AVRO Tutorial on TutorialsPoint](http://www.tutorialspoint.com/avro/)

# Quick Introduction
[Apache Avro](http://avro.apache.org/) is a **language-neutral data serialization system**.  
Hadoop uses [not sure] its Writable interface to serialize data and writes it to files in HDFS. But this interface lacks language portability.  
This is where Avro comes in, as it deals with data format that can be serialized and deserialized by multiple languages.

To achieve this, Avro relies on its schema-based system and uses JSON format to declare the data structures.  
Avro serializes fast in a binary structured format that is both compressible and splittable, which is a real advantage for a distributed file system. Furthermore, Avro stores its schema along the data in the files it creates for any further processing.



# General Use of Avro

* Create schemas according to your data
* Read the schemas in your program
	* You can use Avro to auto-generate classes corresponding to your schemas
	* Or you can directly read the schema using parsers library
* Serialize the data using Avro serialization API
* Deserialize the data using Avro deserialization API



# Highly Recommended Reading

* [AVRO - Overview](http://www.tutorialspoint.com/avro/avro_overview.htm)
* [AVRO - Serialization](http://www.tutorialspoint.com/avro/avro_serialization.htm)


# Further Reading

* [AVRO Official WebSite](http://avro.apache.org/)
* [AVRO Tutorial on TutorialsPoint](http://www.tutorialspoint.com/avro/)
* [Data Interoperability with Apache Avro](http://blog.cloudera.com/blog/2011/07/avro-data-interop/)
* [Improve Apache HBase Performance via Data Serialization with Apache Avro](http://blog.cloudera.com/blog/2016/05/how-to-improve-apache-hbase-performance-via-data-serialization-with-apache-avro/)

