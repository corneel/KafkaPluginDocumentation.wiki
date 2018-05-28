Copyright (c) 2018

1. **[Home](https://github.com/corneel/KafkaPluginDocumentation/wiki/Unreal-Engine-Kafka-Plugin-Wiki)**
2. **[Error codes and their meanings](https://github.com/corneel/KafkaPluginDocumentation/wiki/Error-codes-and-meanings)**
3. **[Usage Levels](https://github.com/corneel/KafkaPluginDocumentation/wiki/API-Levels)**
* **[Using the Plugin Actor](https://github.com/corneel/KafkaPluginDocumentation/wiki/KafkaActor)**
* **[Using the Blueprint Class](https://github.com/corneel/KafkaPluginDocumentation/wiki/BlueprintClass)**
* **[Using the High-level API](https://github.com/corneel/KafkaPluginDocumentation/wiki/HighLevel)**
* **[Using the Low-level API](https://github.com/corneel/KafkaPluginDocumentation/wiki/LowLevel)**
***
#### Low-level Producer Functions
To create a low-level producer the following steps should be taken:
* Call the function **CreateKafkaProducer**. This function will use as input:
    - The Driver object we saved in the initialization steps. 
    - The TMap object with the configuration options that we want to use. 
* Call the function **CreateKafkaProducerTopic**. The function will use as input:
    - The Driver object we saved in the initialization steps. 
    - The Topic name that we want to produce messages to.
    - The TMap object with the configuration options that we want to use.
( This is the same configuration object that we used to create the producer )
* Next we can use one of two functions - **KafkaProduceMessage** or **KafkaProduceMessages**. Both functions will take as input:
    - The Driver object we saved in the initialization steps. 
* The **KafkaProduceMessage** function will take as input an FString that should contain the contents of the message we want to produce.
* The **KafkaProduceMessages** function will take as input an TArray of FStrings that should contain the contents of the messages we want to produce.
