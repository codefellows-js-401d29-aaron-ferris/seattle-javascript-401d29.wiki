![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 5/2/2018

Source: Redux example of Reddit api

## Entry point: 
### index.js
* renders a root in index.html root
  
## Action creators and constants

### actions.js
* has the actions in them
* the action types have a second value that refer to the page
* deals with what all the actions specifically do to create the appropriate payload
* the cache invalidation is done here

## Reducers
### reducers.js
* Imports actions from action
  * UNNECESSARY AND I DON'T LIKE IT
  * Extra work for a string that is exactly the same as the variable
* MULTIPLE REDUCERS
  * Selected Subreddit
  * one specifically to deal with posts
  * one for posts by subreddit
* each separate one deals with its own bit of state or shape of state that it cares about.
* brings in the action cases
## Store
* store name is configureStore.js instead of second index
  * Feels better to me than two index.js files
## Containter componenets
### Root.js
* Separate from index file which is different than what we practice
* wrap provider in this
* called app asyncapp instead (feels too wordy and descriptive)
### AsyncApp.js
* Binds all of its functions in its props
* Created their propertyTypes in their app file.
  * Feel like its too much noise in this place
  * don't use a schema json file nor import it. Feels dirty. Repeated in EVERY file  
  
nothing special in other files  
  
## Takeaways
* Really easy to make something that feels dirty
* you can brute force it if you really want to
* multiple reducers
* do work in the actions on the payload, it gets messy in the reducers