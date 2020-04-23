## Logback 

In this project logging was configured using Spring Boot Logback framework and the SLF4J.

**Logback configuration**

Logback configuration was done in `Backend/src/main/resources/logback/logback-spring.xml`, where were specified next:
* The main logs path
* Appenders (**Request_Response** appender for http request and responses,  **RollingFile** appender for other logs)
* Loggers
## JMX MBean Interface

A JMX MBean was configured to have the possibility to change the logging filter content at runtime. This way, the developer can change the way Request/Response logs will look (**RequestResponseFilterConfiguration**), without restarting the backend module.