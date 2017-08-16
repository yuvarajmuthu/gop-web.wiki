**CERTIFICATE ISSUE WITH GOVTRACK**

govtrack changed ssl certificate and that certificate was not there in my jdk (jre\lib\security\cacerts)

So installed that certificate, restarted the server and it worked.

STEPS
-------------------
hit this location in a browser
https://gis.govtrack.us/boundaries/cd-2014/?contains=34.539,-81.020&format=apibrowser

export the certificate to the following location from the browser after hitting the above url
C:\Users\OPSKY\Documents\Project\govtrack\www.govtrack.us.der

import the certificate to the jre security location (keytool can be found under jre/bin)
keytool -import -alias example -keystore  ..\lib\security\cacerts -file C:\Users\OPSKY\Documents\Project\govtrack\www.govtrack.us.der
password: changeit

Reference:
----------------
http://magicmonster.com/kb/prg/java/ssl/pkix_path_building_failed.html



Troubleshooting: 
-----------------

When connect to Neo4J from Spring, you may encounter Unauthroized exception. For this, set the below in neo4j-server.properties. You can find this file in Run Neo4J Community Edition -> options (It's on the left bottom in pop up) ->

dbms.security.auth_enabled=false