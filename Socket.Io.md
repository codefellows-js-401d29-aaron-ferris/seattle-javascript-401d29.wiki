![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 4/10/2018

Socket.io is a javascript library, but now is a usable library in many languages.  
  
### Uses:  
* Instant Messengers  
* Push Notifications  
* Collaboration Applications  
* Online Gaming

### Applications that use Socket.IO
* Trello
* Maker Square
* Clay.io
* Flight Car
* Patreaon
* Turntable.fm
* Microsoft Office
* Zynga Poker
  
  
Socket.IO is very similar to many other ways of event based programming, but it simplifies the usage of websockets, and provides a log of fail-overs to protocols.  
It also:  
* automatically selects long polling if browser doesn't support/firewall blocks websockets
* automatically reconnects client if connection goes down
* automaticlaly detects dead connections
* has a message passing scheme with automatic conversion of JSON
* adds features of 'rooms' for chatting
* connects to a namespace on server rather than connecting to server
* auto- keeps track of connected clients
* middleware architecture is built in
*  auto-storage of cookies and headers on first connection
* can brodcast capabilities to all connected clients or clients in a room
* tags every message with a name and  routes message names

ref:  
https://stackoverflow.com/questions/38546496/moving-from-socket-io-to-raw-websockets/38546537#38546537  
https://www.tutorialspoint.com/socket.io/  
