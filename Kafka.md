# Apache Kafka 

## Introduction

### History and Purpose 

Apache Kafka was created at LinkedIn with a specific purpose in mind. That purpose was to serve as a central hub of data streams. There were several reasons why LinkedIn created this framework. The two main reasons were to solve issues in building real-time applications and managing data flows within a given system. 

In considering real-time application development, LinkedIn had a Representative State Transfer(REST) layer for building request-response services, but found that there were a substantial number of applications for which this REST layer approach did not work properly or at all. One type of applications that had especially poor utilization of REST were applications that triggered asynchronously off of activity elsewhere in the system. These services were data-driven services, such as news feeds. The reason this was so was because their core work was decoupled from the UI actions that triggered them. This was not possible to implement was transient REST calls. An alternative was to use a generic messaging service like ActiveMQ, but this wasn't sufficient for a large system. 

The second raison d'entre for Apache Kafka was to do with data flow. That is, the piping of data between systems. LinkedIn needed reliable feeds of data in a geographically distributed environment between its disparate systems. Such issue is referred to as "Data Integration". 

![Things Got out of control at LinkedIn!](https://www.confluent.io/wp-content/uploads/data-flow-ugly-1-1024x570.png)

### The Solution
Eventually, LinkedIn decided to do something about these two problems. In 2010, they decided to steam ahead with building a system that would be a framework for modeling streams of data. This would allow for a twofold achievement. It be that both transport disparate stream of data to all the corners of the system that needed them and to build complex and powerful real-time applications on top of those streams of data. The solution was eventually known as Apache Kafka. 

![How Apache Kafka was remembered before it happened...](https://www.confluent.io/wp-content/uploads/streaming-platform-2-980x1024.png)

Using their new framework, here is the "After" of the LinkedIn System. 

![LinkedIn- After Kafka!](https://www.confluent.io/wp-content/uploads/data-flow-1024x778.png)

## How Kafka Works 

### Streaming Data 

The first thing to understand about Kafka is that it replaces the database table paradigm with the stream based paradigm. Traditional table databases actually do have "events" and a "stream" of past states but the shift to stream allows data to be stored in not only what the data is but also how and when it changes. The notion of streaming data allows for two primary things. Those things are stream processing and data integration. Stream processing enables continuous, real-time applications built to react to, process, or transform streams. This is the natural evolution of the world of Enterprise Messaging which focused on single message delivery. Data Integration captures streams of events or data changes and feeds these to other data systems such as relational databases, key-value stores, Hadoop, or the data warehouse. This is a 
streaming version of existing data movement technologies.

In order to be able to perform a lot of this work, data streaming should be comprised of three functionalities. Those are publish-Subscribe, process, and store. Publish-subscribe is where a streaming platform enables real-time publishing and subscribing to data streams at scale. In particular, it must provide single-digit latency so it is usable by real-time applications, be able to handle high volume data streams such as are common for log data or other usage across many applications, and enable integration with passive data systems such as databases as well as applications that actively publish events. The process functionality enables the real-time stream processing of streams at scale. Store functionality enables the reliable storage of streams of data to scale. This storage must scale cheaply enough to make the platform viable at scale. 


### What Exactly is Kafka? 

Apache Kafka is a distributed system designed for streams. It is built to be fault-tolerant, high-throughput, horizontally scalable, and allows geographically distributing data streams and stream processing applications. Kafka is often categorized as a messaging system, and that is true but it also provides a fundamentally different abstraction. The key abstraction in Kafka is a structured commit log of updates. The log can be sharded and spread over a cluster of machines, and each shard is replicated for fault-tolerance. This gives a model for parallel, ordered consumption which is key to Kafka’s use as a change capture system for database updates. A major feature of Kafka is that it handles persistence well. A Kafka broker can store many Terabytes of data. 


## Applications/ other similar frameworks 

Some similar systems that Kafka resembles and can help with include messaging, data integration tools, enterprise service buses, change capture systems, data warehousing, and stream processing systems. 

### Messaging

One thing that Kafka gets compared to are messaging frameworks. In a sense Kafka functions as a messaging framework, but allows for more functionality above and beyond messaging by working with persistent data and allows for messaging in a scalable way. 

### Data Integration Tools  

A data streaming platform does a lot to make integration between systems easier. However, a streaming platform is a true platform that any other system can choose to tap into and many applications can build around. An area of overlap with Data Integration tools are that by making data available in a uniform format in a single place with a common stream abstraction, many of the routine data clean-up tasks can be avoided entirely.


### Enterprise Service Bus (ESB)

Kafka uses a lot of the same principles that an ESB would, but with better implementation. The challenges of Enterprise Service Bus adoption has been the coupling of transformations of data with the bus itself. Some of the challenges of Enterprise Service Bus adoption are that much of the logic required for transformation are baked into the message bus itself without a good model for multi-tenant cloud like deployment and operation of this logic.

The advantage of a stream platform such as Kafka is that transformation is fundamentally decoupled from the stream itself. Code can then be run in applications or stream processing tasks, allowing teams to iterate at their own pace without a central bottleneck in development.

### Change Capture System

Databases have long had similar login mechanisms. However these mechanisms are limited to database changes only and are not a general purpose event capture platform. 

### Data Warehouses 

Apache Kafka is pretty much the opposite of a Data Warehouse. Where are Data Warehouse holds all your data in place, Kafka will move your data to where you need it to go. 


### Stream Processing System 

External stream processing frameworks  can be used to provide the processing capability of a streaming platform. They attempt to add additional processing semantics for building real-time transformations. When used in this way they would be combined with a system like Apache Kafka that provides the storage and the publish-subscribe part of the streaming platform. 

## References 
1)[Putting Apache Kafka To Use: A Practical Guide to Building a Streaming Platform Part 1](https://www.confluent.io/blog/stream-data-platform-1/)

---

Michael Barlow

Quite the overview, but I imagine that the myriad features that Kafka offers demand such a treatment. It's fascinating to see how a problem can change at an almost fundamental level as a result of massive scaling. Is it correct that this would be useful for any scenario where there is a large amount of data flowing into the system and a variety of different services, routines, applications, etc... may need to access/manipulate it? It seems like a pretty novel solution. I'd also be curious about its adoption in recent years as it seems highly relevant to a number of apps/businesses today. Great writing!

---

Chih-Wei Lin:

I really like the topic and essay because Kafka is a really smart solution for big data. It also interesting to learn the history and the first problem that LinkedIn has been through using Kafka. It is amazing to see the huge difference between before and after architecture of LinkedIn service. Kafka helps integrate the components really well. After reading the essay, I am able to learn how Kafka works and some of the use cases. The essay could be improved by discussing more detailed techniques Kafka used and how it is implemented, and why. Overall, it is an informative essay. Thanks for sharing!

---

Chi Chen:

This is an good essay, clear and easy to understand, I have heard Kafka a while for didn't know the insight of this. You use lots of figures to help explain the idea of Kafka, and also include the history and problems can be solved by this. But I think it will be better if you can compared Kafka to some other distributed system like Strom, any difference between them and what's the best feature for Kafka but not other distributed system. Anyway, this is still a impressive essay. Thanks for sharing.