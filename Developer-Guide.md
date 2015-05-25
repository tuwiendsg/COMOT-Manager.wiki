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

### 1. RabbitMQ Client

To get familiar with the concepts used in AMQP 0.9.1 such as exchange or routing key, see the [guide](https://www.rabbitmq.com/tutorials/amqp-concepts.html).

An adapter may send events to the exchange:
- name: **EXCHANGE_REQUESTS**
- routing key: **serviceId.EventType.eventName.groupId** (where EventType has value either "LifeCycleEvent" or "CustomEvent")

An adapter has at least one exclusive queue. This queue may be bound to following exchanges:  
- name: **EXCHANGE_LIFE_CYCLE** 
- routing key: **serviceId.eventName.targetLevel.changeTRUE/FALSE.stateBefore.stateAfter.originId**

- name: **EXCHANGE_CUSTOM_EVENT** 
- routing key: **serviceId.eventName.targetLevel.targetParticipantId**

- name: **EXCHANGE_EXCEPTIONS** 
- routing key: **serviceId.originId**

- serviceId:
- : 
- : 
- : 
- : 
- : 
aaa

### 2. Generic Adapter in Java

### 3. External or User-managed EPS

## Analytics