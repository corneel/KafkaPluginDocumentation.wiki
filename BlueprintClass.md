The blueprint class can be used in many ways. The most important is as example of how to use the Kafka plugin nodes. The second is to potentially reuse the code in your own blueprint, and of course, you can also create an instance of the blueprint class and call the various API's in the same way as what is used by the Kafka plugin actor. 

Here below are the various components of the blueprint class. Contained in the function **DoKafkaFunctions**:
1. The collection of Produce nodes.
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/ProduceBlueprint.PNG)
[![a|1400x500,100% ](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/ProduceBlueprint.PNG)](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/ProduceBlueprint.PNG?token=AAVw30L2C_RGT2CwiAY2Wu1HAOo-Kx2bks5bFzdzwA%3D%3D)

2. The collection of Consume nodes.
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/ConsumeBlueprint.PNG)
[![a|1400x500,100% ](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/ConsumeBlueprint.PNG)](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/ConsumeBlueprint.PNG?token=AAVw3y6W9pR3ezAb2-JckMAzVgNBjOwtks5bFzd2wA%3D%3D)

3. The ProduceAll call.
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/BlueprintClassProduceAll.PNG)

4. The ConsumeAll call. 
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/BlueprintClassConsumeAll.PNG)

Contained in the event graph:
5. The produce event triggered when the ProduceWithEvents node is used. 
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/BlueprintClassProduceEvent.PNG)
[![a|1400x500,100% ](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/BlueprintClassProduceEvent.PNG)](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/BlueprintClassProduceEvent.PNG?token=AAVw3-TsY7b1oDwdT5m3zelSQDRApCWFks5bFzd-wA%3D%3D)

6. The consume event triggered when the ConsumeWithEvents node is used.
![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/BlueprintClassConsumeEvent.PNG)
[![a|1400x500,100% ](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/BlueprintClassConsumeEvent.PNG)](https://raw.githubusercontent.com/corneel/KafkaPluginDocumentation/master/BlueprintClassConsumeEvent.PNG?token=AAVw39DRG1hVlfvBnN1aXswYJKtxSx8wks5bFzeAwA%3D%3D)