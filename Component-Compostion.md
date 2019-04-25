![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 4/25/2018

### Props.Children
* "it is used to display whatever you include between the opening and closing tags when invoking a component." Jason Arnold
* It's magic and I will wait for others to explain it better.
### Non-Basic concepts to know in React.js
* Component lifecycle
  * Mount => Updates => Unmount 
  * Can only be in one phase at a time
  * Mount: Initial run in constructor => gets its derived state from props => render mounts it into dom => checks if mounted
  * Update: get derived state from props (no constructor) => should component update (if false update ends otherwise) => react rerenders and runs get snapshot before update => component did update
  * Unmounting: when you remove component from dom runs Coment will unmount
  
* Higher order components:
  * abstract shared logic between components into a single overarching component.
  * allow our regular coponents to be dumb


