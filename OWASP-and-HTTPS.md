![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 5/9/2018

## HTTPS
### What does it do
* protects us 
* 3 major reasons
  * privacy
    * message encryption in https makes sure that nothing external is looking at your work
  * integrity
    * prevent man-in-the-middle attacks. 
    * makes sure data sent is not tampered
  * identification
    * Makes sure the person that is sending the message is actually the sender

## OWASP

### top 10  ( as of oct 2017 ) security threats
* 1 - SQL injection
* 2 - Broken auth& session management
*3 - cross site scripting
* 4 - cross site scripting
* 5 - broken access control
* 6 - security misconfiguration
* 7 - sensitive data exposure
* 8 - corss site request forgery
* 9 - using components with known vulnerabilities
* 10 - underprotected APIs
  
  
Most of these things are not that hard to fall into, however there are a few things you can do: sanitize your data, your inputs your outputs, hash your passwords, and use salt. One of the big ones  you can do is not inject untrusted scripts, however you need to have people's ads on your website so you have revenue so use escape tags, escape url, escape css in order to store your things that you get before you verify them, and THEN allow them