![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 4/4/2018  

BEFORE WE START Hooks are backwards-compatable, and will work in older browsers. Hooks let you 'hook into' the state of react and the 'lifecycle features' that have been discontinued. Its not reccommended for rewriting, but its easy to add into features

## Types of hooks
### State hook
* imports feature from react called useState
* when setting a point in state, the first variable refers to the current state value, and the second refers to the function to update it.
* you can create as many useState variable as you want, just don't overlap them
### Effect hook
* for data fecthing, subscriptions or manually changing react components
* Effects is short for side effects
* useEffect allows the ability to preform side effects like componenetDidMount, componentDidUpdate, or componentWillUnmount.
* runs the effect after creating the changes to DOM
* runs after every render
* can help clean up, like unsubscribing to an event 

### Rules to be aware of
* CALL HOOKS AT TOP LEVEL, not inside loops conditions or nested functions
* call from components
* have fun with custom hooks
