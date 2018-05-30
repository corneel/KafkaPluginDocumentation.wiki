The blueprint class can be used in many ways. The most important is as example of how to use the Kafka plugin nodes. The second is to potentially reuse the code in your own blueprint, and of course, you can also create an instance of the blueprint class and call the various API's in the same way as what is used by the Kafka plugin actor. 

Here below are the various components of the blueprint class. Contained in the function **DoKafkaFunctions**:
1. The collection of Produce nodes.
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/ProduceBlueprint.PNG)

2. The collection of Consume nodes.
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/ConsumeBlueprint.PNG)

3. The ProduceAll call.
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/BlueprintClassProduceAll.PNG)

4. The ConsumeAll call. 
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/BlueprintClassConsumeAll.PNG)

Contained in the event graph:
5. The produce event triggered when the ProduceWithEvents node is used. 
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/BlueprintClassProduceEvent.PNG)

6. The consume event triggered when the ConsumeWithEvents node is used.
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/BlueprintClassConsumeEvent.PNG)