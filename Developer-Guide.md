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

### 2. Generic Adapter in Java

### 3. External or User-managed EPS

## Analytics