
## Properties
[CertType](Server-Property-CertType),
[CongaTimeout](Server-Property-CongaTimeout), 
[Context](Server-Property-Context),
[DisplayRequests](Server-Property-DislayRequests),
[Folder](Server-Property-Folder),
[IdleTimeout](Server-Property-IdleTimeout),
[LogConga](Server-Property-LogConga),
[LogHTTP](Server-Property-LogHTTP),
[LogRumba](Server-Property-LogRumba),
[OnCongaTimeout](Server-Property-OnCongaTimeout),
[OnContinueSCM](Server-Property-OnContinueSCM),
[OnHeader](Server-Property-OnHeader),
[OnPauseSCM](Server-Property-OnPause),
[OnRequest](Server-Property-OnRequest),
[OnStart](Server-Property-OnStart),
[OnStopSCM](Server-Property-OnStopSCM),
[Port](Server-Property-Port),
[PrivateKeyFile](Server-Property-PrivateKeyFile), 
[PublicCertFile](Server-Property-PublicCertFile),
[Secure](Server-Property-Secure),
[Trap](Server-Property-Trap),
[UpstreamServers](Server-Property-UpstreamServers)
[UseCongaHTTP](Server-Property-UseCongaHTTP)


## Methods
[NewServer](Server-Method-NewServer), 
[Start](Server-Method-Start), 
[ClearCache](Server-Method-ClearCache) 

## About 
The server object represents a server.

A server object is created using the static [NewServer](Server-Method-NewServer) method. Various properties may
then be specified. The [OnRequest](Server-Property-OnRequest) property specifies the function to be called for
each request received by the server. The [Start](Server-Method-Start) method starts up the server, listening
on the specified port.


