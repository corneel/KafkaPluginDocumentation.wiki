# Unreal Engine Kafka Plugin Wiki
Copyright (c) 2018

## Overview
The Unreal Engine Kafka Plugin is a product by Augmented Enterprise. It is available on the Unreal Engine Marketplace. The plugin makes use of the [Librdkafka](https://github.com/edenhill/librdkafka) C/C++ library provided by [Magnus Edenhill](https://github.com/edenhill). However, it is not just a simple wrapper but a product that can be used for serious messaging work in Unreal engine. To that end the plugin provides various layers of abstraction that will fit just about any messaging requirement in a gaming scenario. 

At this stage he plugin has been tested with a Kafka broker running with ZooKeeper. Multiple brokers can also be used. 

## Project Contents
This Github project contains this Wiki as well as Blueprint coding examples for Kafka Plugin. 

### Brief Kafka Overview
From the [Kafka](https://kafka.apache.org/) website - "_Kafka® is used for building real-time data pipelines and streaming apps. It is horizontally scalable, fault-tolerant, wicked fast, and runs in production in thousands of companies._"

Clients read or write to streams by identifying the stream by topic. Clients also reside in one or more partitions and are grouped into consumer groups. Clients that create messages on a topic/stream are called producers and clients that access or subscribe to topics are called consumers. For more detail, refer to the Kafka website. 

### What the Kafka Plugin is and isn't
* The plugin wraps **some** of the Librdkafka API's. 
* The focus in this version is on the streaming API. It does not implement messaging.
* It doesn't wrap API's related to partition management. 
* The consumer API that is wrapped is the high-level KafkaConsumer class. 
* The low-level Consumer class has not been wrapped at this stage. 
* The emphasis in this version is to provide several levels of abstraction to the Unreal Blueprint developer.
* The C++ interface is not public at this stage. 

##API Levels
The plugin provides different levels of abstraction

### High-level API
The high-level API is for the Unreal developer that knows very little about Kafka and just want to produce (publish) a set (array) of messages to a specific topic, or consume (subscribe/read) all messages from a topic. All API's needed to achieve these two tasks are wrapped and exposed as two Blueprint functions - **KafkaProduceAll** and **KafkaConsumeAll**.





