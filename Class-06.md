# HTTP and Rest

## HTTP

* HTTP allows for communication between a variety of hosts and clients, and supports a mixture of network configurations.

  * To make this possible, it assumes very little about a particular system, and does not keep state between different message exchanges.

  * This makes HTTP a stateless protocol. The communication usually takes place over TCP/IP, but any reliable transport can be used. The default port for TCP/IP is 80, but other ports can also be used.

* The HTTP specification states that a request or response message has the following generic structure:

```JavaScript
message = <start-line>
          *(<message-header>)
          CRLF
          [<message-body>]

<start-line> = Request-Line | Status-Line 
<message-header> = Field-Name ':' Field-Value
```

### Request Format

* The request message has the same generic structure as above, except for the request line which looks like:

```JavaScript
Request-Line = Method SP URI SP HTTP-Version CRLF
Method = "OPTIONS"
       | "HEAD"  
       | "GET"  
       | "POST"  
       | "PUT"  
       | "DELETE"  
       | "TRACE"
```

### ExpressJS

* Because we are dealing with a server-side framework, there are two primary tasks when dealing with HTTP messages:

  * Read URL fragments and request headers.
  * Write response headers and body
  * Understanding HTTP is crucial for having a clean, simple and RESTful interface between two endpoints.

* ExpressJS provides a simple API for doing just that. We won't cover the details of the API. Instead, we will provide links to the detailed documentation on ExpressJS guides. The methods in the API are self-explanatory in most cases. A sampling of the request-related API is below:

req.body: get the request body.
req.query: get the query fragment of the URL.
req.originalUrl
req.host: reads the Host header field.
req.accepts: reads the acceptable MIME-types on the client side.
req.get OR req.header: read any header field passed as argument.
On the way out to the client, ExpressJS provides the following response API:

res.status: set an explicit status code.
res.set: set a specific response header.
res.send: send HTML, JSON or an octet-stream.
res.sendFile: transfer a file to the client.
res.render: render an express view template.
res.redirect: redirect to a different route. Express automatically adds the default redirection code of 302.