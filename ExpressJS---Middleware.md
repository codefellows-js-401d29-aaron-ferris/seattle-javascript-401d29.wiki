![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 3/26/2018

## What is Middleware?
* Functions
  * Have access to request and response objects and next middleware function in the cycle
  * usually used for CRUD
* receives from server and gives response to client
* executes operations for the route handler
## Using middleware
* app.use() is often a method used for the middleware.
  *a parameter of route can restrict its use
* order matters: they will execute in order of written. make sure one requiring another is used appropriately

## Useful midleware
* body-parser
* cookie-parser
* express session
* the whole express gang
