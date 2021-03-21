## Handling Requests and Constructing Responses

> Note: In the code examples below, `R` is reference to the Rumba API, typically `#.Rumba.Core`.

The [NewServer](Server-Method-NewServer) function creates a new server:

~~~
      s←R.NewServer 'c:\MyWebSiteOrService'
~~~

The argument is the [Folder](Server-Property-Folder) property of the server. The [Start](Server-Method-Start) method starts the server:

~~~  
      s←s R.Start ''
~~~

At this point the server is listening for requests on the default [Port](Server-Property-Port) 80, and will serve up static files (including index.html) found in the site folder. 

If left argumnent to Start is elided, and the right argument specifies the folder, then a new server is created and started. Thus, to browse a static site locally all that is needed is:

~~~
      s←R.Start 'c:\MyWebSiteOrService'
~~~

and to point the browser to `localhost`.

Usually, however, there are various server properties that need to be specified, and the server should be created first using `NewServer`, allowing 
properties to specified before starting the server. For example, the LogHTTP property can turn logging on:

~~~
      s.LogHTTP←1
~~~

And the OnRequest property specifies a callback that handles dynamic requests:

~~~
      s.OnRequest←'OnRumbaRequest'
~~~

Implementing anything other than a static website in Rumba requires writing the OnRequest callback function. This
function must return a Rumba Response object. Rumba supplies the right argument which is the
request message. The simplest implementation of this function might be:

~~~
      OnRumbaRequest←{
          ⍝ ⍵ ←→ (Request) Message
          ⍝ ← ←→ Response
          r←R.NewResponse ⍵
          r.Content←'Hello World'
          r
     }
~~~

This returns 'Hello World' for any requests, regardless of the HTTP method or URL.

In general, the OnRequest callback function analyzes the request message and constructs an
appropriate response. Consider a simple web site which responds only to a GET on the URL /HelloWorld:

~~~
      OnRumbaRequest←{
          ⍝ ⍵ ←→ (Request) Message
          ⍝ ← ←→ Response
          ⍵.URL≢'/HelloWorld':⍵ R.Respond 404
          r←R.NewResponse ⍵
          d←R.HTML.NewHTMLDocument 0
          _←d.Add'h1' 'Hello world!'
          r.Content←d
          r
     }
~~~

Any non-trivial website or API will generally perform a detailed analysis of the request message,
and the OnRequest callback will need to delegate work to a hierarchy of sub-functions in order to
stay manageable and maintainable. It is useful to first break out requests by method type:

~~~
      OnRumbaRequest←{
          ⍝ ⍵ ←→ (Request) Message
          ⍝ ← ←→ Response
          m←⍵.Method
          m≡'GET':GET ⍵
          m≡'POST':POST ⍵
          m≡'PUT':PUT ⍵
          m≡'DELETE':DELETE ⍵
          ⍵ R.SendResponse 404
     }
~~~

Each of these subfunctions GET, POST, PUT and DELETE, will then analyze the remainder of the
request including the URL, headers, and content, to whatever degree neccessary, in order to
construct a response. This will usually require many more subfunctions to stay manageable.

The result of the `OnRequest` callback must be a
`Response` object, created with the NewResponse function. The NewResponse method takes
the Request message as its right argument. Creating a response appropriate for the request
requires setting Response properties. The `StatusCode` property is
the three-digit HTTP status code. This defaults to 200. The
`ReasonPhrase` property is the HTTP reason phrase. If this
property is not set, or is set to an empty vector, Rumba will supply the standard HTTP reason
phrase for the specified status code.

