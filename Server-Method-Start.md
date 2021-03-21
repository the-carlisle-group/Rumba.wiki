## Start Method

~~~
R←[X] Start Y
~~~

The Start method starts up a server. X is an optional [Server](Server-Object) object. If X is provided, then Y is ignored, and should be 0 or an empty vector.  If X is not provided, then a new server is created, and Y is the [Folder](Server-Property-Folder) property.

R is X or the newly created server object if X is omitted.

