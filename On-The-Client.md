

The `Get` function takes a URI and fetches the page or resource:

~~~
      m←Get 'https://www.googleapis.com/books/v1/volumes?q=isbn:9780226320540'
~~~

The result of Get is a [Message](Message-Object) object. We can examine some of its properties:

~~~
      m.(StatusCode  ReasonPhrase ContentLength)
200  OK  4516    
~~~ 

and look at the content type:

~~~
      m.ContentType.ContentType
application/json; charset=UTF-8
~~~

Since it is JSON, we can dig in and see the title of the book:

~~~
      (⎕JSON m.Content).items.volumeInfo.title
 The Road to Serfdom 
~~~


