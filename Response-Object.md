## Properties
[Chunked](Response-Property-Chunked),
[Compress](Response-Property-Compress),
[Content](Response-Property-Content),
[ContentType](Response-Property-ContentType),
[ETag](Response-Property-ETag),
[Headers](Response-Property-Headers),
[LastModified](Response-Property-LastModified),
[ReasonPhrase](Response-Property-ReasonPhrase),
[StatusCode](Response-Property-StatusCode),
[UTF8](Response-Property-UTF8)

## Methods
[NewResponse](Response-Method-NewResponse),
[PutChunk](Response-Method-PutChunk)

## About
The Response object is a server-side object that represents an HTTP response that the server will
send back to the client.

A response object is created using the static [NewResponse](Response-Method-NewResponse) method. The result of the
[OnRequest](Server-Property-OnRequest) call back function must be a response object. It is the
responsibility of this call back function to create a response object, specify its properties
appropriately and return it as the result.

