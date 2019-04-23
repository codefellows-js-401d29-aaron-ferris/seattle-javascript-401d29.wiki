![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 4/22/2019

TIPS ON RENDERING ELEMENTS
* Elements are the smallest building blocks of react apps.
* react elements are cheap to create (unlike browser DOM)
* Try to put everything in a root DOM node
  * if integrating react into existing app, you CAN have as many isolated DOM nodes as you want
* React elements are immutable.
* to create new elements you will have to use ReactDOM.render()
* react only updates when needed, and so is less expensive