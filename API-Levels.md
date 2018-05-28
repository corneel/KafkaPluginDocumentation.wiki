Copyright (c) 2018

1. **[Home](https://github.com/corneel/KafkaPluginDocumentation/wiki/Unreal-Engine-Kafka-Plugin-Wiki)**
2. **[Error codes and their meanings](https://github.com/corneel/KafkaPluginDocumentation/wiki/Error-codes-and-meanings)**
3. **[Usage Levels](https://github.com/corneel/KafkaPluginDocumentation/wiki/API-Levels)**
* **[Using the Plugin Actor](https://github.com/corneel/KafkaPluginDocumentation/wiki/KafkaActor)**
* **[Using the Blueprint Class](https://github.com/corneel/KafkaPluginDocumentation/wiki/BlueprintClass)**
* **[Using the High-level API](https://github.com/corneel/KafkaPluginDocumentation/wiki/HighLevel)**
* **[Using the Low-level API](https://github.com/corneel/KafkaPluginDocumentation/wiki/LowLevel)**
***
## API Levels
The plugin provides or facilitates different levels or methods of use. 

<img src="https://github.com/corneel/KafkaPluginDocumentation/blob/master/PluginResources.PNG" width="1400">

1. The KafkaPluginActor is a quick way to get introduced to Kafka processing. 
2. The KafkaBlueprint class contains examples of how to implement various forms of Kafka access. 
3. The Kafka plugin Blueprint API, will be documented here to some level of detail. However, it is worthwhile to review the code in the blueprint class to see how to use the API calls. 
* The API provides a flexible approach. There is a high-level API that does everything in one blueprint node. There is also a lower level API that allows for more flexible programming. 

## Configuration
Configuration works by providing an Unreal TMap (Name, Value pairs) as one of the arguments into the functions. The format of configuration options remains the same. Global options follow the pattern as documented on the Librdkafka website: https://github.com/edenhill/librdkafka/blob/master/CONFIGURATION.md

Just like the Librdkafka implementation, Topic configuration options are expected to be prefixed with the letters, "topic."The code will look for this prefix and strip it off before seeding the Topic object with the configuration options. See the specific API documentation for more detail. 


#### Common Initialization
When using any API, the first function should always be **MakeDriver**. 
* **MakeDriver** will create a new driver object and pass that to the caller. 
* The object created by MakeDriver should first be cast to a UKafkaDriver. 
* It makes sense to save the resulting UKafkaDriver object to a variable.

When using functions from the KafkaBlueprint Blueprint Class, we also sometimes need an instance of the Kafka Blueprint to be created. The map blueprint does this as part of the BeginPlay event.

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/CommonInitialization.PNG)





## Low-level API functions
You can choose to use the low-level API functions. These functions allow parts of the consume or produce processes to be controlled. 

#### Common Initialization
When using the low-level API, the first function should always be **MakeDriver**. 
* **MakeDriver** will create a new driver object and pass that to the caller. 
* The object created by MakeDriver should first be cast to a UKafkaDriver. 
* It makes sense to save the resulting UKafkaDriver object to a variable.




 




