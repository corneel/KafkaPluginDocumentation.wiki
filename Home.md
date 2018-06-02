
`<!-- blank line -->
<figure class="video_container">
  <iframe src="https://github.com/corneel/KafkaPluginDocumentation/blob/master/OpeningScene.mp4" frameborder="0" allowfullscreen="true"> </iframe>
</figure>
<!-- blank line -->

<!-- blank line -->
<figure class="video_container">
  <video controls="true" allowfullscreen="true" poster="https://github.com/corneel/KafkaPluginDocumentation/blob/master/KafkaPluginActors.PNG">
    <source src="https://github.com/corneel/KafkaPluginDocumentation/blob/master/OpeningScene.mp4" type="video/mp4">
  </video>
</figure>
<!-- blank line -->`


![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/KafkaPluginActors.PNG)
Copyright (c) 2018

## Overview
The Unreal Engine Kafka Plugin is a product by Augmented Enterprise. It provides native access to the Kafka streaming platform for Unreal users.  It is available on the Unreal Engine Marketplace. The plugin makes use of the [Librdkafka](https://github.com/edenhill/librdkafka) C/C++ library provided by [Magnus Edenhill](https://github.com/edenhill). However, it is not just a simple wrapper but a product that can be used for serious messaging work in Unreal engine. To that end the plugin provides various layers of abstraction that will fit just about any messaging requirement in a gaming scenario. 

At this stage he plugin has been tested with a Kafka broker running with ZooKeeper. Multiple brokers can also be used. 

## Brief Kafka Overview
From the [Kafka](https://kafka.apache.org/) website - "_Kafka® is used for building real-time data pipelines and streaming apps. It is horizontally scalable, fault-tolerant, wicked fast, and runs in production in thousands of companies._"

Clients read or write to streams by identifying the stream by topic. Clients also reside in one or more partitions and are grouped into consumer groups. Clients that create messages on a topic/stream are called producers and clients that access or subscribe to topics are called consumers. For more detail, refer to the Kafka website. 

### Plugin Features
* Provides access to Kafka streaming platform.
* Provides an actor that can be used to access Kafka without coding.
* Provides a blueprint class that can be used in any component.
* Provides blueprint accessible wrapping of the C++ functions that access Kafka.

### What the Kafka Plugin is and isn't
* The plugin wraps **some** of the Librdkafka API's. 
* The focus in this version is on the streaming API. It does not implement messaging.
* It doesn't wrap API's related to partition management. 
* The consumer API that is wrapped is the high-level KafkaConsumer class. 
* The low-level Consumer class has not been wrapped at this stage. 
* The emphasis in this version is to provide several levels of abstraction to the Unreal Blueprint developer.
* The C++ interface is not public at this stage. 
* Callbacks are only "virtually" implemented in order to provide a low-level Blueprint event interface. The reason for this is that the KafkaConsumer class does not implement callbacks at this stage. 




 




