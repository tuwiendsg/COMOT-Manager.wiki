The management system is designed to be easily integrated with any EPS, but for the purpose of demonstration we point out also steps for a sample setup, where we utilize the current EPSs of the CoMoT platform: deployment service [SALSA](https://github.com/tuwiendsg/SALSA), monitoring service [MELA](https://github.com/tuwiendsg/MELA) and elasticity controller service [rSYBL](https://github.com/tuwiendsg/rSYBL). 

1. Build with Apache Maven:

    - run `mvn clean install` at the root of the project
    - note these resulting artifacts in the directory *comot-manager-ui\target* :
        - *comot-manager.jar*: executable JAR with an embedded Tomcat
        - *config/application.properties* : configuration file
        - *config/init/* : directory containing 
     
2. Install the message broker [**RabbitMQ**](https://www.rabbitmq.com/) (tested with the version 3.4.4)
    - make sure the [user](https://www.rabbitmq.com/access-control.html) is configured correctly, especially, if the comot-manager is on a different host than the broker:
        - a) allow the default user "guest" to connect remotely, or
        - b) create new user in the broker and 

3. Start the **Information service**:  
    - provided as an executable JAR *comot-manager-info-service-mock\target\infoServiceMock.jar*
    - run with:
        - a) `java -jar infoServiceMock.jar -httpPort 8480` 
        - b) or as a Linux service using the script *comot-manager-info-service-mock\target\info-service-daemon.sh*


4. Start the **Management system**: 
    - provided as an executable JAR *comot-manager-ui\target\comot-manager.jar*
    - configure IP of the external MELA, SALSA, rSYBL, the Information service, RabbitMQ broker in *comot-manager-ui\target\config\application.properties*
    - run with:
        - a) `java -jar -XX:MaxPermSize=256m comot-manager.jar -httpPort 8580`
        - b) or as a Linux service using the script *comot-manager-ui\target\manager-service-daemon.sh*

5. **(optional)** If you want to use the User-managed EPSs in OpenStack
    - information service and RabbitMQ broker must be started on a VM with a public IP