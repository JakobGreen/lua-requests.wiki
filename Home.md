#lua-requests documentation

Requests is all about making HTTP easy.

##Contents

[Quickstart](#quickstart)
+ [Simple requests](#simple-requests)
+ [Basic Response](#basic-response)
+ [Custom headers](#custom-headers)
+ [Basic response](#basic-response)

##Quickstart

###Simple requests
Importing the lua-requests is quite simple.

    > local requests = require('requests')

Making a GET request is not much more difficult.

    > local response = requests.get('http://httpbin.org/get')

Other methods like POST, HEAD, OPTIONS, TRACE, PATCH, PUT, and DELETE are just as simple.

    > response = requests.post('http://httpbin.org/post')
    > response = requests.put('http://httpbin.org/put')
    etc...

###Basic Response

The http response contains all of the response data in different fields.

The response body is contained in `response.text`

    > response = response.get('http://httpbin.org/robots.txt')
    > print(response.text)
    User-agent: *
    Disallow: /deny

The response headers are contained in `response.headers`

    > local response = requests.get('http://httpbin.org/robots.txt')
    > print(inspect(response.headers))
    {
      ["access-control-allow-credentials"] = "true",
      ["access-control-allow-origin"] = "*",
      connection = "close",
      ["content-length"] = "30",
      ["content-type"] = "text/plain",
      date = "Tue, 07 Apr 2015 01:43:26 GMT",
      server = "nginx"
    }

###Custom headers

###Basic Response



