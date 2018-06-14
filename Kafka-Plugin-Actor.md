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

The plugin will merge your config with this config. So if you override one element it will still generate the other elements but will use the element you provided instead of the default value. There is one very common parameter called topic.auto.offset.reset. It is common for consumers to read a topic once with this parameter set at the value of "earliest". This will return all the records that have been written to the topic. The other possible value is "latest". Typically, consumers would want to use that after the first interaction, in order to only read the records they have not read before. Because this is a very common pattern, a shortcut has been built into the config of the Kafka plugin actor. The option is "Read All Records". The recommendation is to tick this value as true, run the actor once and then set it off, to only return the latest records after that. 

For the record - here are the default Kafka parameters that are used. Be sure to study these carefully before changing any values.

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/DefaultKafkaConfiguration.PNG)

* Contents: Should contain the messages that you want to produce, or will contain the messages that you want to consume.
* Last error code & last event code will contain information about the request once it has completed.
* Success will show you whether the request was a success. 
The Kafka actor makes all this easy by displaying it on the screen while it is running. 

Here is an easier way to visualize what a request looks like:

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/KafkaActorRequestStructure.PNG)

2. Run on Begin Play: Whether the actor should immediately start running when the game is started. If this value is set as false, the actor will initialize but won't run. The actor can then be triggered from the main level blueprint as shown here.

![](https://github.com/corneel/KafkaPluginDocumentation/blob/master/TriggerKafkaActor.PNG)

3. Repeat: Whether the actor should remain active and repeat the list of requests.
4. Delay: Value in seconds to wait before repeating the requests (Minimum value 0.5 seconds).

**Warning: Setting the repeat delay at a a low value like 0.5 - will consume a lot of CPU, not only by Unreal engine, but also by Kafka as it is writing the new records or reading new records from a topic**