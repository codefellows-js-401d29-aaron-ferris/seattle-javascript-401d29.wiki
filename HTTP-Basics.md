![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 3/25/2018

### Statements about HTTP to remember

* HTTP is a stateless protocall
* Host client communication is done as a request/response pair
  * GET fetches existing info
  * POST creates new info
  * PUT updates info
  * DELETE removes info
* Current Version HTTP/1.1
  * Persistent connections
  * Chunked transfer-coding
  * Fine-grained caching headers
Request Formats
* 4 types of headers may exist, multiple may exist in message
  * General
  * Request specific
  * Response specific
  * Entity
* Request uses one of the methods
* Response will give a message code back.
  *1xx: Informational Message
  *2xx: Success
  *3xx redirection
  *4xx: Client Error
  *5xx Server Error
