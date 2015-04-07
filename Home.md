#lua-requests documentation

Requests is all about making HTTP easy.

##Contents

[Quickstart](#quickstart)
+ [Simple requests](#simple-requests)
+ [Basic Response](#basic-response)
+ [URL parameters](#url-parameters)
+ [Sending Data](#sending-data)
+ [Custom headers](#custom-headers)
+ [Basic Authentication](#basic-authentication)
+ [Digest Authentication](#digeset-authentication)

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

The second argument of a request is a table that can be used to make more advanced requests. 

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

The response status code is contained in `response.status_code`

    > local response = requests.get('http://httpbin.org/robot.txt')
    > print(response.status_code)
    200

###URL Parameters

It is common for URL's that need to have some sort of query string. 
For example, `http://httpbin.org/response-headers?key1=val1&key2=val2`. 
Adding parameters to a URL query is as simple as passing a table into the params field of the second argument.

	> local query_parameters = { key1 = 'val1', key2 = 'val2' }
	> local response = requests.get('http://httpbin.org/response-headers', {params = query_parameters})
	> print(response.url)
	http://httpbin.org/response-headers?key1=val1&key2=val2

For keys that contain a list of values just make the value into a table.

	> local query_parameters = { key1 = 'val2', key2 = {'val2', 'val3'}}
	> local response = requests.get('http://httpbin.org/response-headers', {params = query_parameters})
	> print(response.url)
	http://httpbin.org/response-headers?key1=val1&key2=val2,val3

###Custom headers

Custom headers can be added to any request method. Just pass a table into the headers field of the second argument.

	> local headers = { Content-Type = 'application/json' }
	> local response = requests.get('http://httpbin.org/headers', { headers = headers})

###Basic Authentication

Basic authentication can be added to any request.

	> local auth = requests.HTTPBasicAuth('user', 'passwd')
	> local response = requests.get('http://httpbin.org/basic-auth/user/passwd', {auth = auth})
	> print(response.status_code)
	200 

###Digest Authentication

Digest authentication can be added to any request.

	> local auth = requests.HTTPDigestAuth('user', 'passwd')
	> local response = requests.get('http://httpbin.org/digest-auth/auth/user/passwd', {auth = auth})
	> print(response.status_code)
	200 

To continue using the same digest authentication just pass `response.auth` into the next request.

	> response = requests.get('http://httpbin.org/digest-auth/auth/user/passwd', {auth = response.auth} )
	> print(response.status_code)
	200 

By reusing the `response.auth` you can save time by not needing to reauthenticate again.
