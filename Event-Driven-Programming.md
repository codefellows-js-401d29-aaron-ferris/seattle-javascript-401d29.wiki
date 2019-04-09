![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 4/8/2018

### Events?
Every time you do something it's an event. You scroll, you click, and functions are triggered that do things. A lot of them are built in, but as developers this sort of interactive building makes the internet the place it is.  

### Events Tools  
* Handlers  
  * Callback Function
  * Called when an event is trigggered
* Main Loop
  * Listens for event triggers
  * Calls associated event handler
* Event Emitter
  * Provided by node.js and built in
  * Helps incoporate event driven programming
  * bring it in by requiring _events_ module
  * use _on_ method to set listener
  * use _emit_ method to trigger the event
  * listeners can be removed
