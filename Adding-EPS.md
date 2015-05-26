There are several possibilities for integration of an Elastic Platform Service (EPS) with the management system: 

- **Standalone**: An adapter runs in a standalone process, independent from the management system.
- **Shared JVM**: An adapter may share the JVM with the management system. For this it must implements an interface and be available at the classpath for the management system's Classloader.
- **User-Managed EPS**: If an EPS is described as a cloud service e.g. in TOSCA, the entire EPS can be managed withing the management system and be instantiated on demand. However, each instance of an EPS requires at least one VM in a cloud.

We provide a generic Java adapter that requires only implementation of the EPS-specific processor. Beside that, an adapter can be implemented in any programming language as long as it adheres to the AMQP 0.9.1 and to the communication model of the management system. 

### Generic Java Adapter

1. Implement the [at.ac.tuwien.dsg.comot.m.adapter.general.IProcessor](https://github.com/tuwiendsg/COMOT-Manager/blob/master/comot-manager/comot-manager-adapter/src/main/java/at/ac/tuwien/dsg/comot/m/adapter/general/IProcessor.java) interface, which allows subscription to events.    
For sending of events use the provided [at.ac.tuwien.dsg.comot.m.adapter.general.IManager](https://github.com/tuwiendsg/COMOT-Manager/blob/master/comot-manager/comot-manager-adapter/src/main/java/at/ac/tuwien/dsg/comot/m/adapter/general/IManager.java).    
(see the [example](https://github.com/tuwiendsg/COMOT-Manager/blob/master/comot-manager/comot-manager-adapter/src/test/java/at/ac/tuwien/dsg/comot/m/adapter/example/SampleProcessor.java) of an EPS-specific processor)

3. Start adapter:

```java     
// select manager
Manager manager = context.getBean(EpsAdapterManager.class);
// start adapter
manager.start(epsInstanceId, processor);
```

***

The following three sections show the possible approaches to integration in detail:

### 1. Standalone

1. Implement the adapter on top of the Generic Java Adapter
2. Register the EPS adapter in the management system.
3. Start the adapter with the returned *participantId / epsInstanceId*

(see the [example](https://github.com/tuwiendsg/COMOT-Manager/blob/master/comot-manager/comot-manager-adapter/src/test/java/at/ac/tuwien/dsg/comot/m/adapter/example/SampleStandalone.java))
 
### 2. Shared JVM

1. Implement the adapter on top of the Generic Java Adapter
2. Implement the interface [at.ac.tuwien.dsg.comot.m.common.EpsAdapterExternal](https://github.com/tuwiendsg/COMOT-Manager/blob/master/comot-manager/comot-manager-common/src/main/java/at/ac/tuwien/dsg/comot/m/common/EpsAdapterStatic.java). (see the [example](https://github.com/tuwiendsg/COMOT-Manager/blob/master/comot-manager/comot-manager-eps/src/main/java/at/ac/tuwien/dsg/comot/m/cs/adapter/DeploymentAdapterStatic.java))
3. Make sure the code for the new adapter is at the classpath of the management system.
4. Register the EPS adapter in the management system. (the same way as in the [Standalone](https://github.com/tuwiendsg/COMOT-Manager/wiki/Developer-Guide#1-standalone))

### 3. User-managed EPS
1. Implement the adapter on top of the Generic Java Adapter.
2. Describe the new EPS in TOSCA. (see the [example](https://github.com/tuwiendsg/COMOT-Manager/blob/master/comot-manager/resources/init/mela_user_managed.xml))
3. Insert the User-managed EPS in the Information service (see the [example](https://github.com/tuwiendsg/COMOT-Manager/blob/master/comot-manager/comot-manager-core/src/main/java/at/ac/tuwien/dsg/comot/m/core/spring/AppContextCoreInsertData.java#L194))
4. Request new instance.

***

### AMQP Client

To get familiar with the concepts used in AMQP 0.9.1 such as exchange or routing key, see the [guide](https://www.rabbitmq.com/tutorials/amqp-concepts.html).

An adapter may send events to the exchange:
- **EXCHANGE_REQUESTS**, routing key: **serviceId.eventType.eventName.groupId** 

An adapter consumes at least one exclusive queue. This queue may be bound to following exchanges:  
- **EXCHANGE_LIFE_CYCLE**, routing key: **serviceId.eventName.targetLevel.change.stateBefore.stateAfter.originParticipantId**
- **EXCHANGE_CUSTOM_EVENT**, routing key: **serviceId.eventName.targetLevel.targetParticipantId**
- **EXCHANGE_EXCEPTIONS**, routing key: **serviceId.originParticipantId**

The adapters may use the whole or a part of the routing key to filter the events that they receive.

An adapter should start processing events concerning a certain cloud service, after it receives the Custom event EPS_SUPPORT_REQUESTED. It responses with the event EPS_SUPPORT_ASSIGNED. 

If an adapter receives a Custom event EPS_SUPPORT_REMOVED, it should stop processing the events concerning the cloud service.    

Meaning of the routing key:
- **serviceId**: ID of the elastic cloud service.
- **eventName**: Name of an Lifecycle or Custom event (e.g. CREATED or EPS_SUPPORT_REQUESTED)
- **targetLevel**: The level of the target group. Possible values: SERVICE, TOPOLOGY, UNIT, INSTANCE.
- **change**: Whether the event caused a change of the state at the SERVICE level of the cloud service. Possible values: TRUE, FALSE.
- **stateBefore**: State at the level SERVICE that was before the event was evaluated.
- **stateAfter**: State at the level SERVICE that is after the evaluation of the event.
- **originParticipantId**: ID of the participant that produced the event.
- **targetParticipantId**: ID of the participant, for which the event is intended 
- **eventType**: Type of the event. Possible values: LifeCycleEvent, CustomEvent.
- **groupId**: ID of the targeted group.
