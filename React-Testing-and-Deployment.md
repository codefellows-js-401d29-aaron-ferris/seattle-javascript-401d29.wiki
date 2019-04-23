![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 4/22/2019

# TESTING
## Snapshot Testing
* good for making sure UI doesn't change unexpectedly
* renders UI component
* takes a snapshot
* compares it to reference file alongside test
* if they don't match it fails
  * this means the snapshot needs to be updated, or the change is unexpected
## In Jest
* First time its run exports html part made from React.
  * uses .create to make some html
* second time compares html rendered in both
*update by running `jest --updateSnapshot`
* cool things can be done in interactive snapshot mode with options
### Best Practices:
* Treat snapshots as code
  * need to be readable to people
* Test should be deterministic. 
  * Tests should be looking to be exactly the same every time. No random or constantly changing on render
* Snapshot names should be readable
  * pointer to first point
  * we need to know why a snapshot is made