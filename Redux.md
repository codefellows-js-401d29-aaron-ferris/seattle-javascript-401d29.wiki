## Basics of redux
  
* Don't just look at redux's documentation. It is good, but there are associated things to look at which will make your life amazing
* before redux make sure you know react
* Redux: "Redux is a predictable state container for JavaScript apps."
* It helps you write applications that behave consistently
* Keeps you from keeping all your data in top level state
* Good for keeping track of state in really bit applications
* good for handling stuff that would be simple to senior engineers ( good for newbs )
* Redux Store is like a bank holding your stuff
  * Holds application state;
  * Allows access to state via getState();
  * Allows state to be updated via dispatch(action);
  * Registers listeners via subscribe(listener);
It handles unregistering of listeners via the function returned by subscribe(listener)
* Use Actions to change state.
  * Actions describe the fact that something happened
* reducers specify how application's state changes in response
  * reducer don'ts
    * Mutate reducer’s arguments;
    * Perform side effects like database calls, API calls, and routing transitions;
    * Call non-pure functions, e.g., Date.now() or Math.random()
* Allows components to share data through a global state that is protected
*  two types of components in React and Redux.
  * Smart Component
    * directly interacts with state of application.
    * has access to the store
    * can dispatch the actions or get the current state of our application.
  * Dumb Component
    * Does not interact with store

 but don’t specify how the application’s state changes in response. That is the job of reducers.

Redux principles:
* Single source of truth.
* The state is read-only.
* Changes are made with pure functions.


