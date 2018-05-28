The high-level API is for the Unreal developer that knows very little about Kafka and just want to produce (publish) a set (array) of messages to a specific topic, or consume (subscribe/read) all messages from a topic. All API's needed to achieve these two tasks are wrapped and exposed as two Blueprint functions - **KafkaProduceAll** and **KafkaConsumeAll**. There are examples of blueprints in the provided map blueprint that will be shown below. 


***
<pre>Note: The High-level API uses the Kafka Blueprint class and therefore an instance 
of the Blueprint class needs to be created. Refer to the following section that shows 
how to do it:
</pre>
> [Configuration](https://github.com/corneel/KafkaPluginDocumentation/wiki/API-Levels#common-initialization)
***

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