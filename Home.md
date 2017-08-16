###**Technologies used**

Java version => 1.7
Spring framework / Spring Boot / Spring Data
Mongo database (used Neo4j earlier)

###**Tools:**
Eclipse for Java development / similar
Maven for build management - Java
Github for source control - TortoiseGit or GitHub as client
Mongo server for database - community edition (used Neo4j server earlier)



**To run the application**

mvn spring-boot:run

TO RUN in DEBUG MODE

mvn spring-boot:run -Drun.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=5005"

**Run the following using Restclient**

http://localhost:8080/user/addUser

post operation : {"userName":"yuvaraj001","firstName":"yuvaraj","lastName":"muthu","emailId":"yuvaraj001@test.com"}


get operation

http://localhost:8080/user/getUser/yuvaraj001 


**GET request**

http://localhost:8080/getDistrict

http://localhost:8080/getDistrict?directions=40.397695,-80.057621

http://localhost:8080/getShape

http://localhost:8080/getLatAndLong

http://localhost:8080/sunlight/getBoundaryId

http://localhost:8080/sunlight/getBoundaries

http://localhost:8080/party/getParty/{partyName}

http://localhost:8080/group/getGroup/{groupName}

http://localhost:8080/position/getPosition/{positionName}

http://localhost:8080/person/getPerson/{firstName}
http://localhost:8080/user/getUser/yuvaraj001

**POST request**

http://localhost:8080/party/addParty

**Sample data:**

{"partyName":"","ideology":"","establishedDate":"","registeredAddress":""}

http://localhost:8080/group/addGroup

http://localhost:8080/position/addPosition

http://localhost:8080/person/addPerson
http://localhost:8080/user/addUser
{"userName":"yuvaraj001","firstName":"yuvaraj","lastName":"muthu","emailId":"yuvaraj001@test.com"}

**Troubleshooting:**
When connect to Neo4J from Spring, you may encounter Unauthroized exception. For this, set the below in neo4j-server.properties. You can find this file in Run Neo4J Community Edition -> options (It's on the left bottom in pop up) ->

dbms.security.auth_enabled=false
