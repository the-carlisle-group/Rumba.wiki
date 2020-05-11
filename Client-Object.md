## Client Object

## Properties
[Buffer](Client-Property-Buffer),
[Host](Client-Property-Host),
[LogCongaEvent](Client-Property-LogCongaEvent),
[LogMessages](Client-Property-LogMessages),
[Port](Client-Property-Port),
[Version](Client-Property-Version) 

## Methods
[Close](Client-Method-Close),
[Connect](Client-Method-Connect),
[NewClient](Client-Method-NewClient),
[Receive](Client-Method-Receive),
[Send](Client-Method-Send),
[SendAndReceive](Client-Method-SendAndReceive),
[SendExpect100](Client-Method-SendExpect100)


## About
The Client object is a client-side object that represents a client connection to a server.

A new client is created using the static [NewClient](Client-Method-NewClient) method. Properties relating to the
connection, like Host and Port, may then be specified. The [Connect](Client-Method-Connect) method then
establishes a connection to the server. The client is then in a listening state, waiting for
messages from the server.

The [Send](Client-Method-Send) method sends requests to the server, and the [Receive](Client-Method-Receive) method waits
for responses. Multiple requests may be sent to the server before waiting for responses with
Receive. This is called "pipelining". The Receive method waits for one message at a time, and
returns this message. Thus if Send is called 5 times to send 5 messages, Receive should be called
5 times to  receive the 5 messages. Messages are received in the order they are sent.

The [Close](Client-Method-Close) method closes the connection.

The [SendAndReceive](Client-Method-SendAndReceive) method connects, sends, receives and closes the connection all in one
go. It may take one or more requests as its argument, and will correspondingly return one or more
messages as its result.

The [SendExpect100](Client-Method-SendExpect100) method sends a message with the "Expect: 100-continue" header.
