![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 4/11/2018

### Namespaces
If you don't specify a namespace, you'll quickly find out that everything will listen to whatever you put out there, but sometimes you want to be more choosey with who you broadcast to.  
  
Enter Namespaces:You can listen to events only on a namespace, and this will make it so you have less pollution of messages. An error from one thing might not matter to another. It's a great way to make your work modular.  
  
Similarly in namespaces you have rooms. THese rooms defined arbitrary channels that sockets can join and leave, or simply the default room they started in.

This modularization makes things a lot easier to keep contained so you can interact through a web without unintended results


