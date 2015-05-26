## Adding EPSs


There are several possibilities for integration of an Elastic Platform Service (EPS) with the management system. An adapter for an EPS can be characterized in 2 dimensions as:

***

- **AMQP**: The adapter can be implemented in any programming language as long as it adheres to the AMQP and to the communication model of the Management system. 
- **Java**: We provide a generic adapter that requires only implementation of the EPS-specific processor.

***

- **Standalone**: The adapter runs in an standalone process.
- **JVM**: An adapter may share the JVM with the Management system. For this it must implements an interface and be available at the classpath for the Management system's Classloader.
- **User-Managed**: If an EPS is described as a cloud service e.g. in TOSCA, the entire EPS can be managed withing the management system and be instantiated on demand. However, each instance of an EPS requires at least one VM in a cloud.

***


                  | AMQP | Java
------------------|:----:|:----:
**Standalone**    |   A  |  B
**JVM**           |   C  |  D
**User-Managed**  |   E  |  F

### 1. AMQP Client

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

### 2. Generic Adapter in Java

1. Implement the [at.ac.tuwien.dsg.comot.m.adapter.general.IProcessor](https://github.com/tuwiendsg/COMOT-Manager/blob/master/comot-manager/comot-manager-adapter/src/main/java/at/ac/tuwien/dsg/comot/m/adapter/general/IProcessor.java) interface. 

### 3. External or User-managed EPS

## Analytics