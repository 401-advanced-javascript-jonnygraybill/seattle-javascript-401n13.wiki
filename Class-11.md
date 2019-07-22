# Basic Access Authentication

* In the context of an HTTP transaction, basic access authentication is a method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request.

* In basic HTTP authentication, a request contains a header field of the form Authorization: Basic <credentials>, where credentials is the base64 encoding of id and password joined by a single colon (:).

### Server-Side

* When the server wants the user agent to authenticate itself towards the server, the server must respond appropriately to unauthenticated requests.

* To unauthenticated requests, the server should return a response whose header contains a HTTP 401 Unauthorized status[4] and a WWW-Authenticate field.

### Client-Side

* When the user agent wants to send authentication credentials to the server, it may use the Authorization field. The Authorization field is constructed as follows:

  * The username and password are combined with a single colon (:). This means that the username itself cannot contain a colon.
  * The resulting string is encoded into an octet sequence. The character set to use for this encoding is by default unspecified, as long as it is compatible with US-ASCII, but the server may suggest use of UTF-8 by sending the charset parameter.
  * The resulting string is encoded using a variant of Base64.
  * The authorization method and a space (e.g. "Basic ") is then prepended to the encoded string.
  * For example, if the browser uses Aladdin as the username and OpenSesame as the password, then the field's value is the base64-encoding of Aladdin:OpenSesame, or QWxhZGRpbjpPcGVuU2VzYW1l. Then the Authorization header will appear as:

Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l