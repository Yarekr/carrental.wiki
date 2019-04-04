# 1.	Layers:
 This example application is implemented using classical layer application model. It’s consists of following layers:
## •	Service layer

 Not implemented in this application. Eventually shall contain all of rest services (internal / external) which provides endpoints to communicate between client-server and external systems.
## •	Business logic layer
 It contains implementation of all business logic cases. It operates on Transfer objects while implementing business usecases.
## •	Data access layer
 Layer oriented on database operations. Contains implementation of JDBC together with all queries and mappers between entities and transport objects.
***

# 2.	Configuration
## Application is a simple maven application with basic springboot functionality. Also it includes autoconfigured H2 inmemory database which allows to implement simple persistence layer. For more information please visit carrental/carrental/src/main/resources/ and pom.xml
***
# 3.	Objects


## Business domain of this example project is pretty simple, which strictly affect data model. It’s consist of Interfaces implemented by Transport Objects. Transport Objects is used to encapsulate data, and to transfer data between layers of an application.


<a href="https://www.fotosik.pl/zdjecie/3752f425f49b8333" target="_blank"><img src="https://images91.fotosik.pl/156/3752f425f49b8333med.png" border="0" alt="" /></a>