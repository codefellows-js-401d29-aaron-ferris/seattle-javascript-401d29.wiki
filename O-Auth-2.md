![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 4/2/2018

### Roles To Know
* 'Client'
  * 3rd party app
  * attempting to access user's account
  * must have permission from user
* 'Resource Server'
  * the API
  * Server used to access the information
* 'Authorization Server
  * Interface where user approves or denies request
* 'Resource Owner'
  * Commonly known as the user
  * The party giving access to the portion of their account
### Terms for App Makers Requesting auth
* Redirect URI
  * where you will redirect user after the request
  * Must be specified in order to prevent interception of confidential tokens
* Client ID
  * public information
  * used to build login URLs
* Client Secret
  * MUST be kept confidential
  * helps keep access codes from hackers
### Types of Authorization
* Authorization code
  * If given this way, you will not haveto ask again.
  * usually used for web servers, browser based apps, and mobile apps
* Password
  * Client can log into it manually every time
* Client credentials
  * If given client credentials, you can sign in for the session for them. This is not as secure
* Implicit
  * NOT STANDARD
  * not considered secure
  * replaced by authorization with no secret
### FOR WEB SERVER APPS
* authorization
  * consists of a login link
  * contains: response_type=code, client_id, redirect_uri, scope, state
* user is then given authorization prompt
  * link from this brings the user back to the redirect with an auth code for the site to use
  * contains: code, state
* token exchange
  * typically a post request
  * contains: grant_type=authorization_code, code(auth code), redirect_uri, client_id, client_secret
  * response will give an access token and when it expires if successful
  * response will give an error message if unsucessful