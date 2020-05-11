
## Properties
* [CongaTimeout] (Server-CongaTimeout-Property) 
* [Context] (Server-Context-Property)   
## Methods
* [NewServer](Server-NewServer-Method)
* [Start](Server-Start-Method)
* [ClearCache](Server-Method-ClearCache) 
 
[ClearCache](Server-Method-ClearCache)


The server object represents a server.

A server object is created using the static `NewServer` method. Various properties may
then be specified. The `OnRequest` property specifies the function to be called for
each request received by the server. The `Start` method starts up the server, listening
on the specified port.


