

The `Get` function takes a URI and fetches the page or resource:

~~~
      r←Get 'https://www.googleapis.com/books/v1/volumes?q=isbn:9780226320540'
~~~

The result of Get is a [Response](Response-Object) object. We can examine some of its properties:

~~~
      r.(StatusCode  ReasonPhrase ContentLength)
200  OK  4516    
~~~ 

and look at the content type:

~~~
      r.ContentType.ContentType
application/json; charset=UTF-8
~~~

Since it is JSON, we can dig in and see title of the book:

~~~
      (⎕JSON r.Content).items.volumeInfo.title
 The Road to Serfdom 
~~~


