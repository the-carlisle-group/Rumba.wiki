
## Properties
* [CongaTimeout](Server-Property-CongaTimeout) 
* [Context](Server-Property-Context)
* [DisplayRequests](Server-Property-Context)
* [Folder](Server-Property-Context)
* [IdleTimeout](Server-Property-Context)
* [LogConga](Server-Property-Context)
* [Context](Server-Property-Context)
* [Context](Server-Property-Context)
* [Context](Server-Property-Context)
* [Context](Server-Property-Context)
* [Context](Server-Property-Context)
* [Context](Server-Property-Context)
* [Context](Server-Property-Context)
   
## Methods
* [NewServer](Server-Method-NewServer)
* [Start](Server-Method-Start)
* [ClearCache](Server-Method-ClearCache) 
 
The server object represents a server.

A server object is created using the static `NewServer` method. Various properties may
then be specified. The `OnRequest` property specifies the function to be called for
each request received by the server. The `Start` method starts up the server, listening
on the specified port.


