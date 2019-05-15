![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 5/14/2019

## React Native  Deployments  
  
### Parts
* Native code
  * Writing in Objective-C or Java and if it is you'll do minor work in it.
  * Equally important.
* Javascript Code
  * While using react native, almost everything you do there is here.
  * Uses react native in order to interact with the native code.
### Updating
#### How
* Over the Air Update (OTA) - the user downloads it when you update it. Normal for javascript.
* App store updates - use iTunes Connect or Google Play Developer Console
#### When
* (OTA)
  * only if modifying Javascript or image assets.
  * when making light changes
  * not  when changing functionality (will create problems with apple or google)
  * Not with version changes
* App store
  * when you make a significant change in your app. 
  * Whenever you upgrade React Native
  * Whenever you add a third party package
  * when in doubt
### Tools
* Codepush for OTA updates
* Fastlane for Native UPdates
* Bitrise or CircleCI for continuous integration
