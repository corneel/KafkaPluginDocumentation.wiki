Copyright (c) 2018

* **[Home](https://github.com/corneel/KafkaPluginDocumentation/wiki/Unreal-Engine-Kafka-Plugin-Wiki)**
* **[Error codes and their meanings](https://github.com/corneel/KafkaPluginDocumentation/wiki/Error-codes-and-meanings)**

## API Levels
The plugin provides different levels of abstraction

### Configuration
Configuration works by providing an Unreal TMap (Name, Value pairs) as one of the arguments into the functions. The format of configuration options remain the same. Global options follow the pattern as documented on the Librdkafka website: https://github.com/edenhill/librdkafka/blob/master/CONFIGURATION.md

Just like the Librdkafka implementation, Topic configuration options are expected to be prefixed with the letters, "topic."The code will look for this prefix and strip it off before seeding the Topic object with the configuration options. See the specific API documentation for more detail. 

### High-level API
The high-level API is for the Unreal developer that knows very little about Kafka and just want to produce (publish) a set (array) of messages to a specific topic, or consume (subscribe/read) all messages from a topic. All API's needed to achieve these two tasks are wrapped and exposed as two Blueprint functions - **KafkaProduceAll** and **KafkaConsumeAll**.

### Low-level API functions
You can choose to use the low-level API functions. These functions allow parts of the consume or produce processes to be controlled. 

#### Common Initialization
When using the low-level API, the first function should always be **MakeDriver**. 
1. **MakeDriver** will create a new driver object and pass that to the caller. 
2. The object created by MakeDriver should be case to a UKafkaDriver. 




 




