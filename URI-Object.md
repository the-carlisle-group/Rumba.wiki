## Properties

[URI](URI-Property-URI),
[Authority](URI-Property-Authority),
[UserInfo](URI-Property-UserInfo),
[Host](URI-Property-Host),
[Port](URI-Property-Port),
[SubDomain](URI-Property-Subdomain),
[Domain](URI-Property-Domain),
[TLD](URI-Property-TLD),
[Resource](URI-Property-Resource),
[Path](URI-Property-Path),
[Query](URI-Property-Query),
[Fragment](URI-Property-Fragment),
[Segments](URI-Property-Segments),
[MatrixParameters](URI-Property-MatrixParameters),
[QueryParameters](URI-Property-QueryParameters)

## Methods

[ComposeURI](URI-Method-ComposeURI),
[NewURI](URI-Method)

## About

The URI object is used to parse and compose (HTTP) URIs as defined by RFC3968. It provides properties for all of the component parts of a URI.    The NewURI method takes a URI string and returns a URI object. The properties are percent-decoded where appropriate. The ComposeURI method composes the URI as defined by the object and returns a URI string,  percent-encoded where appropriate. 