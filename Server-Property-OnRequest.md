## OnRequest Property

The OnRequest property specifies a call back function to be called on each request to the server.
This function is expected to exist in the namespace or object instance defined by the [Context](Server-Property-Context)
property. This callback may be the name of a method of some class.

The right argument to the function is a [Message](Message-Object) object provided by the server. The result
of the callback must be a [Response](Response-Object) object.

The default value is `ServeStaticSite`, which is the name of a function in the Rumba Core namespace that simply servers up static files
found in the sites primary folder in response to get requests.
