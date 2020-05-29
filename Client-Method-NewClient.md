## NewClient Method

Creates a new client object.

~~~
R←NewClient X
~~~

The NewClient method creates a new client object. This is a static method requiring no left
argument.  If X is a URI string or [URI](URI-Object) object, then the [Host](Client-Property-Host), [Port](Client-Property-Port) and [Secure](Client-Property-Secure) properties are initialized as appropriate. R is a client object. A client is not connected until the [Connect](Client-Method-Connect) method is called.

