Copyright (c) 2018

* **[Home](https://github.com/corneel/KafkaPluginDocumentation/wiki/Unreal-Engine-Kafka-Plugin-Wiki)**
* **[Error codes and their meanings](https://github.com/corneel/KafkaPluginDocumentation/wiki/Error-codes-and-meanings)**
* **[Usage Levels](https://github.com/corneel/KafkaPluginDocumentation/wiki/API-Levels)**
1. **[Using the Plugin Actor](https://github.com/corneel/KafkaPluginDocumentation/wiki/KafkaActor)**
2. **[Using the Blueprint Class](https://github.com/corneel/KafkaPluginDocumentation/wiki/BlueprintClass)**
3. **[Using the High-level API](https://github.com/corneel/KafkaPluginDocumentation/wiki/HighLevel)**
4. **[Using the Low-level API](https://github.com/corneel/KafkaPluginDocumentation/wiki/LowLevel)**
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

## Kafka Plugin Actor
The easiest way to get started is to drag a Kafka Plugin Actor into the scene. 

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/KafkaPluginActor.PNG)

This gives you a variety of configuration options. You will see a few configurations options on the Kafka actor:

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/KafkaActorRequest.PNG)

Here is how you configure these options:
1. Requests: A structure of requests that will be executed in order.
Each request consists of:
* Topic: This is the stream that Kafka will use to produce or consume messages.
* Configuration: Kafka configuration.These are name/value pairs that are configured exactly like in Librdkafka ( https://github.com/edenhill/librdkafka/blob/master/CONFIGURATION.md )
If you don't have a contents for configuration a default configuration will be generated for you. The default configuration looks like this. Keep these values in mind when you set up Kafka, so that it will be easier to use the plugin.

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/DefaultConfiguration.PNG)

The plugin will merge your config with this config. So if you override one element it will still generate the other elements but will use the element you provided instead of the default value. 

* Contents: Should contain the messages that you want to produce, or will contain the messages that you want to consume.
* Last Errorcode & last event code will contain information about the request once it has completed.
* Success will show you whether the request was a success. 
The Kafka actor makes all this easy by displaying it on the screen while it is running. 

Here is an easier way to visualize what a request looks like:

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/KafkaActorRequestStructure.PNG)

2. Run on Begin Play: Whether the actor should immediately start running when the game is started. If this value is set as false, the actor will initialize but won't run. The actor can then be triggered from the main level blueprint as shown here.

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/TriggerKafkaActor.PNG)

3. Repeat: Whether the actor should remain active and repeat the list of requests.
4. Delay: Value in seconds to wait before repeating the requests (Minimum value 3 seconds).

## High-level API
The high-level API is for the Unreal developer that knows very little about Kafka and just want to produce (publish) a set (array) of messages to a specific topic, or consume (subscribe/read) all messages from a topic. All API's needed to achieve these two tasks are wrapped and exposed as two Blueprint functions - **KafkaProduceAll** and **KafkaConsumeAll**. There are examples of blueprints in the provided map blueprint that will be shown below. 

#### Common Initialization
When using any API, the first function should always be **MakeDriver**. 
* **MakeDriver** will create a new driver object and pass that to the caller. 
* The object created by MakeDriver should first be cast to a UKafkaDriver. 
* It makes sense to save the resulting UKafkaDriver object to a variable.

When using functions from the KafkaBlueprint Blueprint Class, we also sometimes need an instance of the Kafka Blueprint to be created. The map blueprint does this as part of the BeginPlay event.

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/CommonInitialization.PNG)

The **KafkaProduceAll** function will use as input:
* The Topic name that we want to produce messages to.
* An TArray of FStrings that should contain the contents of the messages we want to produce.
* The TMap object with the configuration options that we want to use. 

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/ProduceAll.PNG)

The **ProduceAll** node requires a couple of inputs. These inputs are the same the Kafka Actor requires. A great way to get started is to create a variable of type KafkaPluginRequestStructure. Drag the variable onto the blueprint, select Set. Then right click both blue dots and select "Split". 

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/RequestVariable.PNG)

The request structure will need input from other types of variables. Some of those can be hard-coded in the structure. The best way to create these variables is to right-click the input nodes and select Promote to Variable. Here is an example of invoking **ProduceAll* with a request structure. **(Click image to enlarge)**

[![a|1400x500,100% ](https://github.com/corneel/KafkaPluginDocumentation/blob/master/ExampleProduceAllBlueprint.PNG)](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/ExampleProduceAllBlueprint.PNG?token=AAVw3_Q5B55RrOPfKQqtH7LnNcV_N6aMks5bFbLZwA%3D%3D)

The **KafkaConsumeAll** function will use as input:
* The Topic name that we want to consume messages from.
* The TMap object with the configuration options that we want to use.
* The function will output a TMap of FString that will contain the message that was retrieved.

## Low-level API functions
You can choose to use the low-level API functions. These functions allow parts of the consume or produce processes to be controlled. 

#### Common Initialization
When using the low-level API, the first function should always be **MakeDriver**. 
* **MakeDriver** will create a new driver object and pass that to the caller. 
* The object created by MakeDriver should first be cast to a UKafkaDriver. 
* It makes sense to save the resulting UKafkaDriver object to a variable.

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



 




