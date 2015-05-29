The management system is designed to be easily integrated with any Elastic Platform Service (EPS), but for the purpose of demonstration we include steps for a sample setup, where we utilize the current EPSs of the CoMoT platform: deployment service [SALSA](https://github.com/tuwiendsg/SALSA), monitoring service [MELA](https://github.com/tuwiendsg/MELA) and elasticity controller service [rSYBL](https://github.com/tuwiendsg/rSYBL)


1. Build with Apache Maven:
    - run `mvn clean install` at the root of the project
     
2. Install the message broker [**RabbitMQ**](https://www.rabbitmq.com/) (tested with the version 3.4.4)
    - make sure the [user](https://www.rabbitmq.com/access-control.html) is configured correctly, especially, if the comot-manager is on a different host than the broker:
        - a) allow the default user "guest" to connect remotely, or
        - b) create new user in the broker and 

3. Start the **Information service**:  
    - provided as an executable JAR *comot-manager-info-service-mock\target\infoServiceMock.jar*
    - run with:
        - a) `java -jar infoServiceMock.jar -httpPort 8480` 
        - b) or as a Linux service using the script *comot-manager-info-service-mock\target\info-daemon.sh*

4. Start the **Management system**: 
    - noteice these artifacts in the directory *comot-manager-ui\target* :
        - *comot-manager.jar*: executable JAR with an embedded Tomcat
        - *config/application.properties* : configuration file
        - *config/init/* : directory containing configuration and TOSCA files for the CoMoT EPSs
    - configure the URI of the Information service, as well as the URI and the user of the RabbitMQ broker in *application.properties*
    - A) Start with **custom EPSs**
        - follow the [developer guide](https://github.com/tuwiendsg/COMOT-Manager/wiki/Adding-EPS) to provide a custom EPS
        - run with:
            - a) `java -jar -XX:MaxPermSize=256m comot-manager.jar -httpPort 8580`
            - b) or as a Linux service using the script *comot-manager-ui\target\manager-daemon.sh*
        - insert new EPSs into the management system through the REST API 
    - B) Start with **CoMot EPSs**
        - make sure to have an instance of SALSA, MELA, rSYBL available
        - configure the respective URIs in the *comot-manager-ui\target\config\init\init.properties* file
        - run with:
            - a) `java -jar -XX:MaxPermSize=256m -Dspring.profiles.active=EMBEDDED_NEO4J_DB,INSERT_INIT_DATA comot-manager.jar -httpPort 8580`
            - b) or as a Linux service using the script *comot-manager-ui\target\manager-daemon-init.sh*

5. **(optional)** If you want to use the User-managed EPSs in OpenStack
    - information service and RabbitMQ broker must be running on a VM that can be accessed from the management system, as well as from all VMs that host the User-managed EPSs 