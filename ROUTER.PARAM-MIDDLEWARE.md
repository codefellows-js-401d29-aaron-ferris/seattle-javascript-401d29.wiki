![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 3/28/2019

### router.param(name,callback);

##### This middleware adds callback triggers to route parameters. 
* Name is the name of the parameter, optional but use without it is depreciated
* callback is the callback function
###### Other parameters
* request
* response
* next
  * indicates the next middleware function.
  * used to move from middleware to middleware seamlessly when checking for a particular call
* Value of name
* name of parameter
  * this name will give the url parameter that should be captured to set this off
* DOES NOT ACCEPT ARRAYS OF PARAMETERS
* example: router.param('user', function(req, res, next, id) {...}
* callback function should be an object that  decides what happens.

