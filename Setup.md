*Preconditions:* Running instances of [SALSA](https://github.com/tuwiendsg/SALSA), [MELA](https://github.com/tuwiendsg/MELA), [rSYBL](https://github.com/tuwiendsg/rSYBL).

1. Build with Apache Maven:

    - run `mvn clean install` at the root of the project

2. Install the message broker [**RabbitMQ**](https://www.rabbitmq.com/) (tested with version 3.4.4)

3. Start the **Information service**:  
    - provided as an executable JAR *comot-manager-info-service-mock\target\infoServiceMock.jar*
    - run with `java -jar infoServiceMock.jar` or as a Linux service using the script TODO LINK
    - by default binds to port 8080 

4. Start the **Management system** 
    - provided as an executable JAR *comot-manager-ui\target\comot-manager.jar*
    - `java -jar -XX:MaxPermSize=256m comot-manager.jar -httpPort 8380`
    - configure IP of the external MELA, SALSA, rSYBL, the Information service, RabbitMQ broker in *comot-manager-ui\target\config\application.properties*

5. **(optional)** If you want to use the User-managed EPSs in OpenStack
    - information service and RabbitMQ broker must be started on a VM with a public IP