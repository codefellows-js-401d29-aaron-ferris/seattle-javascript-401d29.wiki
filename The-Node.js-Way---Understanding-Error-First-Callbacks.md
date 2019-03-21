![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 3/20/2018

#### Callbacks allow a balanced, non-blocking flow of asynchronous control across modules and applications, but to work in large scale, you'll need a dependable protocall: enter **The “error-first” callback.**

## Why?
Node.js uses asynchronous code to operate quickly and absolutely needs to have a callback pattern that works, or developers would have to maintain different signatures and styles between each and every module.

## Inputs of an error first callback
* First argument: Error object
* Second arument: Successful Response data

## Resulting benefits:
* When a function passes its errors to a callback it no longer has to make assumptions on how that error should be handled. 
* No longer limited to using one callback at a time. 