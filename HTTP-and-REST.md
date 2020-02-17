## HTTP

Stands for Hypertext Transfer Protocol. It is an agreed-upon ruleset that defines how we will talk over the web. An http **request** is a conversation initiation by a host.

## Clients and Servers

Clients and servers are both **hosts**. A server is named as such only because it is designed to provide a service and a client host is designed to consume that service.

## Request - Response

A request is a little piece of data sent over wires from one computer to another. When it gets to another host, that host can have software (perhaps JS running express in a NodeJS framework) that interprets the request. If the credentials of the requester check out, the request serves as a set of instructions. Headers can contain lots of things, for example, the cookie hash for a particular client. `cookie: 833nff%382sjm##jjl9826222`
### format
Requests are formatted:
```
METHOD URL HTTPversion
ONE: header
TWO: header
etc.
```

And example looks like: (Thank you tutorials point.com)
```
GET /hello.htm HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.tutorialspoint.com
Accept-Language: en-us
Accept-Encoding: gzip, deflate
Connection: Keep-Alive
```

Possible methods are used to differentiate requests that go to the same endpoint (url). The first 4 are the main ones, but the following are all possible methods.
```
GET
POST
PUT 
PATCH (rest)
DELETE
CONNECCT
OPTIONS 
TRACE
```

## Response
Responses look a tiny bit different from requests. The first line contains the HTTP version, the status code, and a status message. ->  `HTTP/1.1 200 OK` . [Status Codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes). 
#### Headers
Here is a complete list of headers and their definitions: [Headers](https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html)
```
HTTP/1.1 200 OK
Date: Tue, 22 Aug 2017 06:34:16 GMT
Content-Type: application/json; charset=UTF-8
Content-Encoding: UTF-8
...etc
```

## Rest
'Representational State Transfer' is a communication agreement that is very similar to HTTP. Servers that use this methodology are called RESTful servers. In a restful system, the only thing that a client and a server have to know about each other is that they adhere the contract by which they communicate. Full stop. In this way, servers and clients can evolve and get updated and developed, all without having any effect on the performance of their communication. 

Rest systems use 'verbs' instead of methods. They are pretty much the same as above. 

## Swagger
Swagger is a service that helps with documenting an API. After you build out an API, you can employ Swagger to programmatically generate docs for you... Pretty cool!