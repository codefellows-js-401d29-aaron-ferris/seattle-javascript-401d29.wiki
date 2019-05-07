![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 5/6/2018  
  
## Intro
Normally in REACT, we do stuff through props. While it is great for making sure data flows, one of the issues is the piping. As we get larger and larger, it becomes harder to manage state and get what we need where we need it.  
  
There are a number of ways to remedy this, and one of such is Context. As with anything else in coding, each tool has its particular strengths and best places to use it.  
  
## When Do I Use Context
Context is one of these things. Context is good for sharing 'global' data in the tree. While some may look upon the concept and cringe, it is what it is. Good places this might be useful could be the authenticated user, the theme that is universally used for a page, or even the current language that is being used. In this spirit. Context us stops us from having to pass props down the line, and simply get it where we need it, rather than having to pass it down as a property through every part of the application.  
  
## Be Careful my Coder
Food for thought: context is good for data to be accessed by MANY component. If you simply want to skip some levels to push down some properties, component composition may be a better choice, and less painful.  
  
## A Few Peices of Context to be aware of
* React.createContext
  * Creates context object
* Context.Provider
  * tag you'll pass down with a value prop so you can pass stuff down to all of its descendants. Often used as state.
* Context.Consumer 
  * This detonates that the component is looking at that context
  
## Go Forth and Read!
There is plenty more documentation to discover. This is just a little bit. Visit and research at https://reactjs.org/docs/context.html#when-to-use-context.

