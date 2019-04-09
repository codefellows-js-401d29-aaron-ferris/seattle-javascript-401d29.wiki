![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 4/9/2018  
  
## TCP or Transmission Control Protocol  
  
TCP in general terms is the tool that makes sure that you receive your information reliably.

* TCP delivers packets
  * these packets are numbered
  * they have a deadline to reach
  * every packet recieved sends back to TCP a confirmation
* ensures
  * packets reach the destination
  * No quality effecting delay
  * Everything reaches in order
* if something isn't received correctly due to ... it will send the packet again
  * time out
  * out of order packets
* Messages using ports