## URI

The URI property is the URI on the request line, and is only provided for request messages. The URI
is parsed into its various components [Path](Message-Property-Path) , [Query](Message-Property-Query),
and [Fragment](Message-Property-Fragment). The Path component is
further parsed into [Segments](Message-Property-Segments) and [MatrixParameters](Message-Property-MatrixParameters).
The Query component is parsed into [QueryParameters](Message-Property-QueryParameters).

