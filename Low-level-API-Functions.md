The two main functions that can be performed with the plugin, is to produce or consume messages from Kafka. The next section will describe how to produce messages using the low-level API. 

** Low-level API Producer **
To create a low-level producer the following steps should be taken:
* Call the function **CreateKafkaProducer**. This function will use as input:
    - The Driver object we saved in the initialization steps. 
    - The TMap object with the configuration options that we want to use. 

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/CreateKafkaProducer.PNG)

* Call the function **CreateKafkaProducerTopic**. The function will use as input:
    - The Driver object we saved in the initialization steps. 
    - The Topic name that we want to produce messages to.
    - The TMap object with the configuration options that we want to use.
( This is the same configuration object that we used to create the producer )

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/CreateProducerTopic.PNG)

* Next we can use one of two functions - **KafkaProduceMessage** or **KafkaProduceMessages**. Both functions will take as input:
    - The Driver object we saved in the initialization steps. 
* The **KafkaProduceMessage** function will take as input an FString that should contain the contents of the message we want to produce.
* The **KafkaProduceMessages** function will take as input an TArray of FStrings that should contain the contents of the messages we want to produce.

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/ProduceMessages.PNG)

It is also possible to produce messages with events. The produce-with-events node is shown below.

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/ProduceMessagesWithEvents.PNG)

When this type of produce messages is used, an event will be spawned for every message that is produced. The event node is shown below.

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/ProduceEvent.PNG)

** Low-level API Consumer **
