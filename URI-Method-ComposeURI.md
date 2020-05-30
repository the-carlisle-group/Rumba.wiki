## ComposeURI Method

~~~
Z←Y ComposeURI X
~~~
Y is a URI object, X is ignored. Z is the URI string defined by Y. 

Z is composed of the [Scheme](URI-Property-Scheme), [UserInfo](URI-Property-UserInfo), [Host](URI-Property-Host), [Port](URI-Property-Port), [Segments](URI-Property-Segments), [MatrixParameters](URI-Property-MatrixParameters), [QueryParameters](URI-Property-QueryParameters), and [Fragment](URI-Property-Fragment) properties. All other properties are ignored.