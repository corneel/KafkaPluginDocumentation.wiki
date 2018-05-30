The blueprint class can be used in many ways. The most important is as example of how to use the Kafka plugin nodes. The second is to potentially reuse the code in your own blueprint, and of course, you can also create an instance of the blueprint class and call the various API's in the same way as what is used by the Kafka plugin actor. 

Here below are the various components of the blueprint class. Contained in the function **DoKafkaFunctions**:
1. The collection of Produce nodes. (Click to enlarge)
[![a|1400x500,100% ](https://github.com/corneel/KafkaPluginDocumentation/blob/master/ProduceBlueprint.PNG)](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/ProduceBlueprint.PNG?token=AAVw37G5XTgaCm2NvcbkZhRhvc5ye43Qks5bFzoCwA%3D%3D)

2. The collection of Consume nodes. (Click to enlarge)
[![a|1400x500,100% ](https://github.com/corneel/KafkaPluginDocumentation/blob/master/ConsumeBlueprint.PNG)](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/ConsumeBlueprint.PNG?token=AAVw34TmPGZJWo_1GeX1OSzupzBPzS39ks5bFzp9wA%3D%3D)

3. The ProduceAll call.
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/BlueprintClassProduceAll.PNG)

4. The ConsumeAll call. 
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/BlueprintClassConsumeAll.PNG)

Contained in the event graph:
5. The produce event triggered when the ProduceWithEvents node is used. (Click to enlarge)
[![a|1400x500,100% ](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/BlueprintClassProduceEvent.PNG)](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/BlueprintClassProduceEvent.PNG?token=AAVw3-TsY7b1oDwdT5m3zelSQDRApCWFks5bFzd-wA%3D%3D)

6. The consume event triggered when the ConsumeWithEvents node is used. (Click to enlarge)
[![a|1400x500,100% ](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/BlueprintClassConsumeEvent.PNG)](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/BlueprintClassConsumeEvent.PNG?token=AAVw39DRG1hVlfvBnN1aXswYJKtxSx8wks5bFzeAwA%3D%3D)